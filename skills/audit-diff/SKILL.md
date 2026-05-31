---
name: audit-diff
description: Use when the user invokes /audit-diff, or says "analyze changes", "incremental audit", "what's the impact of this PR", "review diff security", "变更分析", "增量审计", "代码变更影响", "PR 安全审查", "diff audit". Triggered when code changes (new commit/PR) need to be analyzed for security impact and incrementally re-audited.
---

# /audit-diff — 增量变更分析+审计

## Overview

当项目代码发生变更时（新 commit / PR / 分支切换），自动检测变更文件 → 同步图谱 → 追踪影响范围 → 增量审计受影响接口 → 产出变更影响报告和增量审计结果。

## When to Use

**命令触发：**
- `/audit-diff` — 对比 HEAD 与 HEAD~1（上次提交）
- `/audit-diff --base HEAD~3` — 对比最近 3 次提交
- `/audit-diff --base main --head feature/new-api` — 对比分支
- `/audit-diff --mode impact-only` — 仅看影响范围不审计
- `/audit-diff --depth 3` — 影响追踪深度

**自然语言触发：**
- "分析这次变更的影响" / "PR 安全审查" / "增量审计"
- "代码改了什么，影响哪些接口" / "最近提交有什么安全风险"
- "analyze changes" / "incremental audit" / "review diff security"
- "这次改动会不会引入漏洞" / "检查变更的安全性"

**前置条件：** `.claude/audit/graph.json` 必须存在，项目必须是 Git 仓库。

**When NOT to use:**
- 首次审计 → `/audit-init` + `/audit-discover` + `/audit-scan`
- 仅查看覆盖率 → `/audit-coverage`

## Execution Flow

```
/audit-diff [--base <ref>] [--head <ref>] [--mode <full|impact-only|audit-only>] [--depth <N>]
    │
    ▼
┌─ Phase 0: 信息收集 ───────────────────────┐
│  • 检查 graph.json + Git repo            │
│  • 解析 --base/--head/--mode/--depth     │
│  • 缺口 → AskUserQuestion                │
└────────────┬─────────────────────────────┘
             ▼
┌─ Step 1: 变更检测 (0 Token) ──────────────┐
│  • git diff --name-only + --stat         │
│  • GitNexus detect_changes               │
│  → 变更文件清单 + 变更符号清单             │
└────────────┬─────────────────────────────┘
             ▼
┌─ Step 2: 图谱+资产增量合并 (写回) ─────────┐
│  • GitNexus reindex + tree-sitter 重解析   │
│  • graph.json: 新增/修改/删除节点合并        │
│  • routes.json: 接口增量合并 (含 params)     │
│  • permissions.json: 权限矩阵重算           │
│  • db-mapping.json: DB映射增量更新          │
│  • findings/*.json: 标记 obsolete/needs_reverify│
│  • coverage.json: 变更路由重置为 "pending"   │
│  → 所有 .claude/audit/ 数据文件更新为最新版本 │
└────────────┬─────────────────────────────┘
             ▼
┌─ Step 3: 影响传播 (0 Token) ──────────────┐
│  • GitNexus impact 追踪                  │
│  • 变更符号 → L1直接/L2间接/L3潜在        │
│  → 受影响接口+功能页面+功能点              │
└────────────┬─────────────────────────────┘
             ▼
┌─ Step 4: 影响报告 (低Token) ──────────────┐
│  • Agent 聚合影响范围                     │
│  → impact.json + 差异摘要                 │
└────────────┬─────────────────────────────┘
             ▼
┌─ Step 5: 增量审计 (中Token) ──────────────┐
│  • L1 直接影响 → 全量6类审计              │
│  • L2 间接影响 → SQL注入+越权审计         │
│  → delta/sca|sqli|xss|authz.json          │
└────────────┬─────────────────────────────┘
             ▼
┌─ Step 6: 输出 ───────────────────────────┐
│  • 更新 findings/ + coverage.json        │
│  • 生成 delta/delta-report.md            │
└──────────────────────────────────────────┘
```

## Phase 0: 信息收集

### 0.1 前置检查

```
Read .claude/audit/graph.json  → 不存在 → 提示 /audit-init
Bash: git status               → 不是 Git 仓库 → 提示当前仅支持 Git 项目
```

### 0.2 解析已知信息

- `--base <ref>`：对比基线（commit hash / branch / HEAD~N），默认 HEAD~1
- `--head <ref>`：目标版本，默认 HEAD
- `--mode <full|impact-only|audit-only>`：分析模式，默认 full
  - `full`：影响分析 + 安全审计
  - `impact-only`：仅输出影响范围
  - `audit-only`：仅增量审计（已知影响范围）
- `--depth <1|2|3>`：影响追踪深度，默认 2

### 0.3 缺口提问

| 缺口 | 问题 | 选项 |
|------|------|------|
| 未指定 --base | 对比基线？ | ① HEAD~1 (上次提交) (Recommended) ② HEAD~3 (最近3次) ③ 指定 commit ④ 指定 branch |
| 未指定 --mode | 分析模式？ | ① full: 影响+审计 (Recommended) ② impact-only: 仅影响范围 ③ audit-only: 仅增量审计 |
| 未指定 --depth | 影响深度？ | ① L1+L2 (Recommended, 直接+间接影响) ② L1 only ③ L1+L2+L3 (潜在影响) |

### 0.4 回显确认

```
✅ 增量分析配置确认:
   • 对比: HEAD~1 .. HEAD
   • 模式: full (影响分析 + 增量审计)
   • 深度: L1+L2 (直接+间接影响)
   • 上次图谱: .claude/audit/graph.json (2026-05-31)
→ 确认执行?
```

---

## Step 1: 变更检测（0 Token）

### 1.1 Git 变更统计

```bash
git diff --name-only <base>..<head>          # 变更文件清单
git diff --stat <base>..<head>               # 变更统计
git diff --name-status <base>..<head>        # 变更类型 (A/M/D/R)
git log --oneline <base>..<head>             # 提交记录
```

### 1.2 GitNexus 变更分析

```
mcp__gitnexus__detect_changes(scope: "compare", base_ref: "<base>", repo: "<repo_name>")
```

返回：变更符号清单（新增/修改/删除的函数、类、方法）、受影响进程/执行流

### 1.3 变更摘要（终端输出）

```
📝 变更检测

  提交: 3 commits (HEAD~3..HEAD)
  ┌─────────────────────────────────────────┐
  │ abc1234 fix: 用户查询SQL注入修复         │
  │ def5678 feat: 设备导入接口新增           │
  │ ghi9012 refactor: DAO层重构              │
  └─────────────────────────────────────────┘

  变更文件: 15
  ├─ 新增: 3
  ├─ 修改: 10
  └─ 删除: 2

  变更符号: 47
  ├─ 新增: DeviceImportController, ...
  ├─ 修改: UserDAO.selectById, ...
  └─ 删除: OldExportUtil
```

---

## Step 2: 图谱+资产增量合并（0 Token）

> ⚠️ **必须在 Step 3 之前完成**。图谱不更新，影响分析不准确。
> 
> ⚠️ **增量合并 = 旧数据 + 变更部分 → 写回原文件**。不是只生成 diff 摘要，而是真正更新 `.claude/audit/` 下的所有数据文件。

### 2.1 GitNexus 重新索引变更文件

```bash
cd <project_path>
npx gitnexus reindex --files <changed_files>
```

> 只重索引变更文件，不改动未变更部分。索引结果自动更新到 GitNexus 共享数据库。

### 2.2 tree-sitter 补充解析

```bash
python scripts/code_trimmer.py \
  --graph .claude/audit/graph.json \
  --files <changed_files_list> \
  --repo <project_path> \
  --update          # ← 关键: 原地更新 graph.json
```

### 2.3 增量合并 graph.json — 三类变更操作

**A. 新增节点**（git diff 状态 = `A` 的 Controller/Service/DAO）：

从 GitNexus context 和 tree-sitter 提取新符号 → 追加到 graph.json 对应 `nodes` 数组 → 分配新 `id`

```
graph.json 变更前: nodes.Route = [route_1..route_156]
变更后:            nodes.Route = [route_1..route_157]   ← 追加 route_157
```

**B. 修改节点**（git diff 状态 = `M` 的文件中的符号）：

GitNexus context 重新提取最新代码 → **替换** graph.json 中同 `id` 的节点 → 更新 `edges` 中受影响的边

```
graph.json 变更前: nodes.Controller[5] = { id: "ctrl_5", name: "UserController", methods: ["list","getById"] }
变更后:            nodes.Controller[5] = { id: "ctrl_5", name: "UserController", methods: ["list","getById","export"] }
                                                                                         ← 新增方法
```

**C. 删除节点**（git diff 状态 = `D` 的文件）：

标记为 `status: "deleted"` + `deletedAt: "<timestamp>"` → **不物理删除**（保留历史追溯）→ 关联边标记 `status: "removed"`

```
graph.json 变更前: nodes.Route[100] = { id: "route_100", path: "GET /api/export/old", ... }
变更后:            nodes.Route[100] = { ..., status: "deleted", deletedAt: "2026-05-31T16:00:00Z" }
```

**graph.json 版本记录**：

```json
// 在 graph.json 顶层新增 _meta 字段
{
  "_meta": {
    "version": 3,
    "lastSync": "2026-05-31T16:00:00Z",
    "lastBase": "HEAD~3",
    "lastHead": "HEAD",
    "changes": { "nodesAdded": 12, "nodesModified": 35, "nodesDeleted": 2 }
  },
  "nodes": { ... },
  "edges": [ ... ]
}
```

### 2.4 增量合并 assets/ — 四个文件逐一合并

对 `routes.json`、`permissions.json`、`db-mapping.json`、`params.json` 各执行三类合并：

```
合并逻辑 (伪代码):

oldData = Read .claude/audit/assets/routes.json
diff = Step 1 返回的变更路由 (added/modified/deleted)

for route in diff.added:
    # 从更新后的 graph.json + 源码提取完整路由信息
    newRoute = extractRouteFromGraph(route)
    newRoute.createdAt = now              // ← 首次发现时间
    newRoute.lastModified = now           // ← 最后修改时间 (新建=首次)
    newRoute._changelog = [{ date: now, base: baseRef, head: headRef, change: "added" }]
    oldData.routes.push(newRoute)

for route in diff.modified:
    # 找到同 fullPath 的旧路由，替换为最新信息
    idx = oldData.routes.findIndex(r => r.fullPath == route.fullPath)
    updatedRoute = extractRouteFromGraph(route)
    oldData.routes[idx] = {
      ...oldData.routes[idx],
      ...updatedRoute,
      lastModified: now,              // ← 更新最后修改时间
      _changelog: [                   // ← 追加变更记录
        ...(oldData.routes[idx]._changelog || []),
        { date: now, base: baseRef, head: headRef, change: route.change }
      ]
    }

for route in diff.deleted:
    # 标记删除，保留历史
    idx = oldData.routes.findIndex(r => r.fullPath == route.fullPath)
    oldData.routes[idx].status = "deleted"
    oldData.routes[idx].deletedAt = now
    oldData.routes[idx].lastModified = now
    oldData.routes[idx]._changelog.push({ date: now, base: baseRef, head: headRef, change: "deleted" })

# 更新统计字段
oldData.totalRoutes = oldData.routes.filter(r => r.status != "deleted").length
oldData._meta = { lastSync: now, version: oldData._meta.version + 1 }

Write .claude/audit/assets/routes.json  ← 覆盖写入
```

**permissions.json 合并特殊处理**：
- 新增/删除 Middleware → 重新计算 `unprotectedRoutes` 列表
- 新增/修改 Permission 注解 → 重新计算 `matrix`  
- Role 变更 → 重新计算 `roles[].routeAccess`

**db-mapping.json 合并特殊处理**：
- DAO 方法 SQL 变更 → 重新提取 `operations`、`tables`、`sensitiveColumns`
- 新增 DBTable → 追加 `tables` 数组

**params.json 合并特殊处理**：
- 接口参数变更 → 重新执行四级取值策略填充新参数的 `sampleValue`
- 接口删除 → 对应参数条目标记 `status: "deleted"`

### 2.5 增量更新 findings/ — 标记受影响的已有漏洞

```
对已有 findings 文件逐一检查:

for finding in allFindings:
    if finding.affectedRoutes 中有变更路由:
        if 变更类型 == "deleted":
            finding.status = "obsolete"        # 路由删除，漏洞不再存在
        elif 变更类型 == "modified":
            finding.status = "needs_reverify"  # 代码变了，需重新验证
        elif 变更类型 == "added":
            # 新路由不影响已有 finding

Write findings/*.json  ← 覆盖写入 (status 字段更新)
```

### 2.6 增量更新 coverage.json — 重置变更路由为待审

```
for route in diff.added + diff.modified:
    for type in [sca, sqli, xss, deser, ssrf, authz]:
        # 新增路由 → 新增条目
        # 修改路由 → 已有条目重置为 "pending"
        coverage.matrix[route.fullPath + "|" + type] = "pending"

Write .claude/audit/coverage.json  ← 覆盖写入
```

### 2.7 新旧 Diff 摘要

```
Read .claude/audit/delta/diff-summary.json (Step 2.3 生成的对比摘要)

此文件是 只读快照，记录"这次变更改了什么"，供 Step 4 影响报告引用。
与 2.3-2.6 的实际文件更新是互补关系：
  • diff-summary.json → 回答"这次改了啥"
  • 更新后的 graph.json + assets/ + findings/ + coverage.json → 回答"现在最新状态是啥"
```

---

## Step 3: 影响传播（0 Token）

### 3.1 GitNexus 影响追踪

对 Step 1 返回的变更符号，调用 GitNexus `impact` 追踪影响范围：

```
mcp__gitnexus__impact(
  target: "<changed_symbol>",
  direction: "upstream",
  maxDepth: <depth>,
  relationTypes: ["CALLS", "IMPORTS", "EXTENDS", "IMPLEMENTS"],
  repo: "<repo_name>"
)
```

对每个深度级别：

| 深度 | 含义 | 审计策略 |
|:----:|------|----------|
| L1 | 直接调用者 — 变更代码被直接调用 | 全量 6 类审计 |
| L2 | 间接调用者 — 调用者的调用者 | SQL注入+越权审计 |
| L3 | 潜在影响 — 同一模块/包的其他代码 | 仅标记，不审计 |

### 3.2 关联受影响接口

将影响追踪结果映射到 routes.json 中的具体接口（fullPath）：

```
变更符号: UserDAO.selectById()  (修改了SQL逻辑)
  → L1: UserService.getUser()  (直接调用)
  → L1: UserService.updateUser()  (直接调用)
  → L2: UserController.getById() → GET /myapp/api/user/{id}  (间接)
  → L2: UserController.update()  → PUT /myapp/api/user/{id}  (间接)
  → L2: AdminController.exportUsers() → GET /myapp/api/user/export  (间接)
```

---

## Step 4: 影响报告（低 Token）

Agent 聚合 Step 1-3 的结果，生成影响范围和变更摘要：

**产出文件：** `.claude/audit/delta/impact.json`

```json
{
  "scope": "HEAD~3..HEAD",
  "affectedRoutes": {
    "l1_direct": [
      { "fullPath": "GET /myapp/api/user/{id}", "change": "SQL query modified", "symbol": "UserDAO.selectById()" }
    ],
    "l2_indirect": [
      { "fullPath": "GET /myapp/api/user/export", "change": "uses modified DAO indirectly" }
    ],
    "l3_potential": [...],
    "total": { "l1": 3, "l2": 8, "l3": 12 }
  },
  "affectedFindings": {
    "invalidated": ["SQLI-001"],       // 已修复，需重新验证
    "potentiallyNew": 5                // 新代码可能引入新漏洞
  },
  "dependencyChanges": {
    "upgraded": [{ "name": "spring-web", "from": "5.3.30", "to": "5.3.32", "cvesFixed": ["CVE-2024-22262"] }],
    "added": [{ "name": "fastjson", "version": "1.2.83" }]
  }
}
```

---

## Step 5: 增量审计（中 Token）

> 若 Phase 0 选择 `--mode impact-only`，跳过此步。

### 5.1 审计范围

| 影响级别 | 接口数 | 审计类型 | Agent |
|----------|:-----:|----------|-------|
| L1 直接 | 3 | 全量 6 类 | 并行 6 Agent (复用 audit-scan 逻辑) |
| L2 间接 | 8 | SQL注入 + 越权 | 并行 2 Agent |

### 5.2 审计执行

L1 和 L2 可并行启动，每个接口的代码片段从更新后的 graph.json 裁剪：

```
L1 审计 (3 路由 × 6 类型 = 18 检查项):
  Agent-L1-sqli / Agent-L1-xss / Agent-L1-deser /
  Agent-L1-ssrf / Agent-L1-authz / Agent-L1-sca

L2 审计 (8 路由 × 2 类型 = 16 检查项):
  Agent-L2-sqli / Agent-L2-authz
```

### 5.3 审计结果

产出 delta 目录下的增量 findings：

```
.claude/audit/delta/
├── delta-sqli.json      # 增量 SQL 注入发现
├── delta-xss.json       # 增量 XSS 发现
├── delta-authz.json     # 增量越权发现
└── delta-sca.json       # 增量 SCA 发现 (依赖变更引入的新 CVE)
```

### 5.4 结果分类

每个增量 finding 标注 `status`：

- `new`：新引入的漏洞（变更前不存在）
- `fixed`：已修复的漏洞（和已有 findings 对比，确认修复）
- `regression`：回归漏洞（之前修了，这次变更又引入）
- `still_open`：原有漏洞，变更未修复（仍存在）

---

## Step 6: 输出

### 6.1 更新已有文件

```
# 将增量 findings 合并到已有 findings/
# 新漏洞追加，已修复打标记，去重合并

# 更新覆盖率矩阵
coverage.json 中标记变更接口为 "pending" 触发重审
```

### 6.2 生成增量报告

**产出文件：** `.claude/audit/delta/delta-report.md`

```markdown
# 增量变更分析报告

## 变更概要
- 对比: HEAD~3..HEAD (3 commits)
- 变更文件: 15 (新增3 / 修改10 / 删除2)
- 变更符号: 47

## 影响范围
| 级别 | 接口数 | 审计结果 |
|:----:|:-----:|----------|
| L1 直接 | 3 | 1 新增漏洞, 1 已修复 |
| L2 间接 | 8 | 0 新增漏洞 |
| **合计** | **11** | **1 新漏洞, 1 已修复** |

## 🔴 新增漏洞

### SQLI-009: ORDER BY 注入 — POST /myapp/api/device/import (NEW)
- **严重度**: HIGH
- **代码**: DeviceImportDAO.java:45
- **原因**: 新增接口未使用参数化查询
- **复测**: `curl -X POST 'http://<host>/myapp/api/device/import?...'`
- **修复建议**: 改用 MyBatis #{column} 预编译

## ✅ 已修复

### SQLI-001: ORDER BY 注入 — GET /myapp/api/user/list (FIXED)
- **修复 commit**: abc1234
- **修复方式**: 白名单校验 sortColumn

## 📦 依赖变更
- spring-web: 5.3.30 → 5.3.32 ✅ (修复 CVE-2024-22262)
- fastjson: 新增 1.2.83 ⚠️ (需审计反序列化风险)

## 未覆盖项
L3 潜在影响 12 个接口未审计 (当前深度 L1+L2)
```

### 6.3 终端输出

```
✅ 增量分析完成

────────────────────────────────────────────
  📝 变更: HEAD~3..HEAD (3 commits, 15 files)
────────────────────────────────────────────
  🔗 影响范围 (L1+L2):
     L1 直接:  3 接口 (全量6类审计)
     L2 间接:  8 接口 (SQL注入+越权审计)
     L3 潜在:  12 接口 (未审计, 仅标记)

────────────────────────────────────────────
  🔍 审计结果:
     🔴 新增: 1 (SQL注入)
     ✅ 已修复: 1 (SQL注入)
     ⚪ 无变化: 9

────────────────────────────────────────────
  📦 依赖变更:
     ✅ spring-web 5.3.30→5.3.32 (修复1个CVE)
     ⚠️ 新增 fastjson 1.2.83 (需关注)

────────────────────────────────────────────
  📊 数据文件增量合并 (2026-05-31 16:00):
     graph.json:         +12 节点 / 修改35 / 删除2 → v3
     routes.json:        +1 新增 / 修改2 / 删除1 → 157 total
       • POST /myapp/api/device/import    🆕 新建 (2026-05-31 16:00)
       • GET  /myapp/api/user/list        ✏️ 修改 (2026-05-23 → 2026-05-31)
       • GET  /myapp/api/export/old       🗑 删除 (2026-05-31)
     permissions.json:   +1 权限 / 无明显变化
     db-mapping.json:    新增1条调用链
     params.json:        新增3个参数 (填充率 100%)
     coverage.json:      3 条路由重置为 "pending"
     findings/sca.json:  标记 1 个 obsolete, 2 个 needs_reverify
     findings/sqli.json: 标记 1 个 fixed (SQLI-001), 1 个 needs_reverify

────────────────────────────────────────────
  📁 产出文件:
     .claude/audit/delta/impact.json
     .claude/audit/delta/diff-summary.json
     .claude/audit/delta/delta-sqli.json
     .claude/audit/delta/delta-report.md

     已更新 (写回):
     .claude/audit/graph.json            ← v3
     .claude/audit/assets/routes.json    ← 157 routes
     .claude/audit/assets/permissions.json
     .claude/audit/assets/db-mapping.json
     .claude/audit/assets/params.json
     .claude/audit/coverage.json         ← 3 pending
     .claude/audit/findings/sqli.json    ← status updated

  💰 Token: 18,500
```

## Common Mistakes

| 错误 | 正确做法 |
|------|----------|
| Step 2 (图谱同步) 在 Step 3 (影响分析) 之后 | 必须严格按 Step 1→2→3→4→5→6 顺序 |
| 图谱未更新就追踪影响 | 变更符号的新调用关系在图谱同步后才可见 |
| L1/L2/L3 全部全量审计 | L1 全量6类, L2 仅SQL+越权, L3 仅标记 |
| 增量 findings 直接覆盖已有 findings | 合并去重: 新漏洞追加, 已修复标记, 不删历史 |
| 依赖版本变更不审计 | 依赖升级/新增可能引入新 CVE 或修复旧 CVE，必须记录 |
| impact-only 模式仍启动审计 Agent | 检查 --mode 参数，impact-only 跳过 Step 5 |
| 只输出影响不输出修复建议 | 每个新漏洞必须带 affectedRoutes + retestCommand |
| 变更 < 5 文件仍启动全部子 Agent | 小变更主流程直接更新 assets/，节省 Token |