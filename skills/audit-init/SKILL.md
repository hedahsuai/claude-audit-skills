---
name: audit-init
description: Use when the user invokes /audit-init, or uses natural language like "analyze this project", "parse the codebase", "build a knowledge graph", "initialize security audit", "extract API routes", "map the code structure", "set up code graph", "index my project for audit". Also trigger when user says they want to "start auditing" a project for the first time or "set up" security analysis. Covers first-time project setup, graph rebuilding, and switching between GitNexus-indexed and unindexed projects.
---

# /audit-init — 安全审计知识图谱初始化

## Overview

为指定项目构建安全审计知识图谱（`知识图谱.json`），作为后续资产发现、安全审计、增量分析的统一数据基础。优先利用 GitNexus MCP 已索引的图谱数据，未索引时回退到 tree-sitter + semgrep 本地解析。

## When to Use

**命令触发：**
- `/audit-init` — 默认触发
- `/audit-init --repo <path>` — 指定项目路径

**自然语言触发（用户说以下任意时自动匹配）：**
- "分析这个项目" / "解析项目代码" / "建一个知识图谱"
- "initialize security audit" / "analyze this project"
- "提取 API 路由" / "map the code structure"
- "开始审计" / "set up code graph" / "index my project"
- "构建项目图谱" / "init audit"

**适用场景：**
- 用户首次对某项目启动安全审计
- 项目代码有大规模变更后需要重建图谱
- 用户明确要求重建或覆盖已有图谱

**When NOT to use:**
- 增量变更分析 → 使用 `/audit-diff`
- 已有图谱仅需资产提取 → 使用 `/audit-discover`
- 仅查看覆盖率 → 使用 `/audit-coverage`

## Pre-flight: 工具可用性检查（Phase 0 之前）

> **在执行任何实际工作之前，必须先检查所需工具是否就绪。缺失则阻止执行并引导用户安装。**

### 必检工具清单

| 工具 | 检查命令 | 必需/可选 | 用途 |
|------|----------|:---------:|------|
| GitNexus MCP | `mcp__gitnexus__list_repos` 是否返回正常 | 可选(有则优先) | 知识图谱提取 |
| GitNexus CLI | `npx gitnexus --version` | 可选(未索引时必需) | 将项目索引到知识图谱 |
| Python 3 | `python --version` 或 `python3 --version` | 必需 | tree-sitter 脚本运行 |
| tree-sitter | `pip show tree-sitter` | 可选(有则更准) | AST 级代码解析 |
| semgrep | `semgrep --version` | 可选(有则更准) | 安全模式匹配 |
| Git | `git --version` | 必需 | 仓库信息获取 |

### 检查流程

```
检查 GitNexus MCP
  ├─ 可用 → 记录，Phase 1 检测后可能走 Phase 2A
  └─ 不可用 → 不影响，全部走 Phase 2B (tree-sitter)
               输出提示: "ℹ️ GitNexus MCP 不可用，将使用本地 tree-sitter 解析"

检查 GitNexus CLI
  ├─ 已安装 → 记录，未索引项目可先索引再提取
  └─ 未安装 → 记录，若项目未索引则无法自动索引
               输出提示: "💡 GitNexus CLI 未安装 (可选)。若项目未索引可安装:
                     npm install -g gitnexus"

检查 Python
  ├─ 可用 → 继续
  └─ 不可用 → 🛑 阻止执行
              输出: "❌ 需要 Python 3.8+。请安装后重试:
                     Windows: winget install Python.Python.3.12
                     macOS:   brew install python@3.12
                     Linux:   sudo apt install python3"

检查 Git
  ├─ 可用 → 继续
  └─ 不可用 → 🛑 阻止执行
              输出: "❌ 需要 Git。请安装后重试: https://git-scm.com/downloads"

检查 tree-sitter (可选)
  ├─ 已安装 → 记录，Phase 2B/3 脚本可做 AST 解析
  └─ 未安装 → 记录，降级为 regex+grep 方案
              输出: "💡 tree-sitter 未安装 (可选)。安装可提升解析精度:
                    pip install tree-sitter"

检查 semgrep (可选)
  ├─ 已安装 → 记录，Phase 2B/3 脚本可做安全模式匹配
  └─ 未安装 → 记录，降级为 grep 方案
              输出: "💡 semgrep 未安装 (可选)。安装可提升漏洞模式匹配:
                    pip install semgrep"
```

### 检查结果汇总

工具检查完成后，输出汇总状态并决定是否继续：

```
🔧 工具可用性:
   ✅ GitNexus MCP   — 3 个仓库已索引
   ✅ GitNexus CLI    — v1.2.3 就绪
   ✅ Python 3.12     — 就绪
   ✅ Git 2.45        — 就绪
   💡 tree-sitter     — 未安装 (降级: regex 方案)
   💡 semgrep         — 未安装 (降级: grep 方案)

→ 必需工具就绪，可选工具缺失不影响执行，将继续。
```

> **只有必需工具（Python + Git）缺失时才阻止执行。可选工具缺失只记录降级策略，不阻塞。**

## Execution Flow

```
User invokes /audit-init [--repo <path>]
  或 自然语言: "分析这个项目" / "建图谱" / "init audit"
              │
              ▼
     ┌─ Pre-flight: 工具可用性检查 ──────────┐
     │  • GitNexus MCP / Python / Git       │
     │  • tree-sitter / semgrep (可选)      │
     │  • 必需工具缺失 → 🛑 阻止并引导安装   │
     │  • 可选工具缺失 → 记录降级策略继续    │
     └────────────┬─────────────────────────┘
                  ▼
     ┌─ Phase 0: 信息收集 ─────────────────┐
     │  • 解析命令中的 --repo 参数          │
     │  • 检查 知识图谱.json     │
     │  • 缺口 → AskUserQuestion 批量提问   │
     │  • 回显确认所有配置                   │
     └────────────┬─────────────────────────┘
                  ▼
     ┌─ Phase 1: 确保 GitNexus 已索引 ───────┐
     │  GitNexus list_repos 检查是否已索引   │
     │  • 已索引 → Phase 1.5 (多项目检测)    │
     │  • 未索引 → GitNexus CLI 索引项目     │
     │    • 索引成功 → Phase 1.5             │
     │    • 索引失败 → Phase 2B (tree-sitter)│
     └────────────┬─────────────────────────┘
                  ▼
     ┌─ Phase 1.5: 多项目检测 + Group 链接 ──┐
     │  • 检测目标目录是否包含多个子项目     │
     │  • 是 → 创建 GitNexus group.yaml      │
     │  • 运行 group_sync 建立跨项目契约     │
     │  • 否 → 跳过，直接进入 Phase 2A       │
     └────────────┬─────────────────────────┘
                  ▼
     ┌─ Phase 2: 图谱提取 ──────────────────┐
     │  按节点类型逐类提取并合并             │
     └────────────┬─────────────────────────┘
                  ▼
     ┌─ Phase 3: 补充细节 + 输出 ────────────┐
     │  tree-sitter 补充参数/约束/依赖版本   │
     │  写入 知识图谱.json        │
     │  终端输出统计摘要                     │
     └──────────────────────────────────────┘
```

## Phase 0: 信息收集（必须先完成）

> **注意**：以下步骤由主 Claude 实例（有 `AskUserQuestion` 工具）直接执行，**不通过子 Agent**。子 Agent 仅用于 Phase 2 的并行提取任务。

### 0.1 解析已知信息

从用户命令中提取已知参数：
- `--repo <path>`：项目源码路径
- `--force`：是否强制覆盖已有图谱

从状态文件推断：
- `知识图谱.json` 是否已存在 → 若存在，提示是否覆盖

**额外检测：扫描 `--repo` 的一级子目录，识别是否多项目结构。** 若发现多个包含 `pom.xml`/`package.json` 的子目录，记录以备 Phase 0.2 提问和 Phase 1.5 Group 链接。

### 0.2 缺口提问

对于以下缺口，使用 `AskUserQuestion` **一次性批量提问**：

**必问项（🔴）：**

| 缺口 | 问题 | 选项 |
|------|------|------|
| 未指定 `--repo` | 项目源码路径？ | ① 当前工作目录 (Recommended) ② 其他路径 |

**可选项（🟡）：**

| 缺口 | 问题 | 选项 |
|------|------|------|
| 图谱已存在 | 是否覆盖？ | ① 否，保留现有图谱 (Recommended) ② 是，重新构建 |
| 项目语言未检测 | 项目主要语言？ | ① 自动检测 (Recommended) ② Java ③ TypeScript/JavaScript ④ Python ⑤ 混合 |
| 未指定索引方式 | GitNexus 还是 tree-sitter？ | ① 自动检测 (Recommended) ② 强制 GitNexus ③ 强制 tree-sitter |
| **检测到多项目结构** | 对哪些子项目构建图谱？ | ① **全部子项目** (Recommended) ② 仅后端 ③ 仅前端 ④ 手动指定 |

> 项目语言用于：① tree-sitter 语法选择 ② semgrep 规则集选择 ③ Cypher 社区标签语言适配

### 0.3 回显确认

```
✅ 配置确认:
   • 项目路径: /path/to/project
   • 索引方式: 自动检测 (GitNexus 优先)
   • 图谱文件: 知识图谱.json
   • 覆盖策略: 检测到已有图谱，将保留
→ 确认执行?
```

用户确认后方可进入 Phase 1。

## Phase 1: 确保 GitNexus 已索引

> **目标**：让项目进入 GitNexus 知识图谱，以便后续 MCP 工具直接提取。优先索引而非回退 tree-sitter。

### 1.1 调用 GitNexus 检查

```
mcp__gitnexus__list_repos
```

从返回结果中匹配用户指定的项目。**后续 GitNexus 调用统一使用 list_repos 返回的 `name` 字段作为 `repo` 参数。**

匹配策略（按优先级）：

1. **目录名匹配**：提取 `--repo` 路径的最后一级目录名，与返回的 `name` 字段对比
2. **Git remote 匹配**：在项目目录执行 `git remote get-url origin`，与返回的 `remoteUrl` 对比
3. **本地路径匹配**：将 `--repo` 解析为绝对路径，与返回的 `path` 字段对比
4. **子项目检测**：若 `--repo` 是包含多个子项目的目录（如 monorepo），对每个子目录执行 1-3

### 1.2 决定路径

- **已索引** → Phase 2A（GitNexus 提取），`repo` 参数使用 `list_repos` 返回的 `name` 值
- **未索引** → **先尝试 GitNexus CLI 索引**（Phase 1.3），不要直接回退 tree-sitter

### 1.3 GitNexus CLI 索引（未索引时）

> 若用户 Phase 0 选的是"强制 tree-sitter"，跳过此步直接进入 Phase 2B。

当项目未被 GitNexus 索引时，使用 **gitnexus-cli skill** 或直接 Bash 执行 GitNexus CLI 命令，将项目纳入索引：

#### Step 1: 确认 GitNexus CLI 可用

```bash
npx gitnexus --version
```

若不可用 → 输出安装指引：

```
💡 GitNexus CLI 未安装。安装可将项目纳入知识图谱，获得更完整的分析:

   npm install -g gitnexus

   或直接运行 (无需全局安装):

   npx gitnexus analyze
```

#### Step 2: 分析并索引项目

```bash
cd <project_path>
npx gitnexus analyze
```

或使用 gitnexus-cli skill 等效操作。

**索引过程**：
- GitNexus CLI 扫描项目源码，构建代码知识图谱
- 包含：文件 → AST → 符号 → 调用关系 → 社区发现 → 执行流程
- 索引完成后，项目自动注册到 GitNexus MCP（通过共享索引数据库）
- 耗时取决于项目规模，大型项目（5000+ 文件）可能需要 3-10 分钟

#### Step 3: 验证索引结果

重新调用 `mcp__gitnexus__list_repos`，确认项目已出现在列表中。

```
mcp__gitnexus__list_repos
→ 确认 <project_name> 已出现
```

#### Step 4: 决定最终路径

- **索引成功** → Phase 2A（GitNexus 提取），使用新分配的 `name` 作为 `repo` 参数
- **索引失败**（CLI 不可用/项目结构不支持/超时）→ Phase 2B（tree-sitter 兜底），并告知用户：

```
⚠️ GitNexus 索引失败 (原因: <具体原因>)
→ 回退到 tree-sitter 本地解析方案
→ 图谱将缺少执行流程和调用链信息，建议后续手动执行 npx gitnexus analyze 补全
```

## Phase 1.5: 多项目检测与 GitNexus Group 链接

> **目标**：当项目包含多个子项目（如 monorepo、前后端分离项目）时，创建 GitNexus Group 建立跨项目契约关联，使后续 `/audit-discover` 和 `/audit-scan` 能自动追踪前端调用链到后端代码。

### 1.5.1 检测是否多项目

索引全部完成后，检查目标目录的第一级子目录结构：

**判定为「多项目」的条件（满足任一）：**

| 条件 | 检测方式 | 示例 |
|------|----------|------|
| 多个独立子目录各有 `pom.xml`/`package.json` | `ls <repo>/<subdirs>/pom.xml` | monorepo，如 `TBEH-release/backend/` + 多个前端 |
| `list_repos` 返回 ≥2 个名称匹配 `--repo` 目录名的仓库 | 对比 `list_repos` 返回的 `name`/`path` 与目标路径 | 对各子目录分别 `git init` + `gitnexus analyze` 后 |
| 目录同时含 `*.java` + `*.vue`/`*.tsx`/`*.jsx` 在不同子目录 | `find <repo> -name "*.java"` + `find <repo> -name "*.vue"` | 典型前后端分离架构 |
| 用户 Phase 0 手动确认「全部项目」 | `AskUserQuestion` 回答为「全部」 | 如本次执行的用户选择 |
| `--repo` 下有多级子目录各自有独立 Git 仓库 | `find <repo> -maxdepth 3 -name ".git"` | 每个子项目独立 git init 后 |

**判定为「单项目」时**：跳过 Phase 1.5，直接进入 Phase 2A。

### 1.5.2 角色识别

对每个检测到的子项目，根据技术栈分配合约角色：

| 特征 | 角色 key | role |
|------|----------|------|
| 含 `pom.xml` / `build.gradle` / `*.java` 目录 | `backend` (或首字母序第一个后端) | provider |
| 含 `package.json` + `vue`/`react`/`angular` 依赖 | `frontend` / `mobile` / `portal` / `pc-staff` 等 | consumer |
| 含 `miniprogram.config.js` / `project.config.json` | `visitor-mp` / `mp-*` | consumer |
| 含 `docker-compose.yml` / 数据库配置 | `infra` | provider |

角色 key 命名规则：
- 使用小写字母 + 连字符 (`kebab-case`)
- 最多 3 个词，如 `pc-staff`、`visitor-mp`、`mobile`
- 每个 key 在整个 group 内唯一

### 1.5.3 创建 group.yaml

在 `~/.gitnexus/groups/<group-name>/` 下创建 `group.yaml`。**group-name** 格式：取 `--repo` 的最深目录名，如 `EH-src` → `eh-audit`。

```yaml
version: 1
name: <group-name>
description: '<一句话描述项目整体>'
repos:
  <role-key-1>: <GitNexus-repo-name-1>
  <role-key-2>: <GitNexus-repo-name-2>
  ...
links:
  # 手动指定已知的 HTTP 契约（group_sync 将自动补全）
  - from: <consumer-key>
    to: <provider-key>
    type: http
    role: consumer
    contract: "<METHOD>::<path>"
packages: {}
detect:
  http: true
  grpc: false
  thrift: false
  topics: false
  shared_libs: false
  embedding_fallback: true
  includes: false
  workspace_deps: false
matching:
  bm25_threshold: 0.4
  embedding_threshold: 0.4
  max_candidates_per_step: 10
  exclude_links_paths: []
  exclude_links_param_only_paths: false
```

**links 最小预设**：对每个 consumer 角色，至少预设认证端点（`GET::/auth/authenticated`、`GET::/auth/info`），因为几乎所有前后端分离项目都有这些端点。

> **GitNexus repo name** 使用 `list_repos` 返回的 `name` 字段值，而非本地路径。

### 1.5.4 运行 group_sync

```bash
mkdir -p ~/.gitnexus/groups/<group-name>
# 写入 group.yaml 后:
```

```
mcp__gitnexus__group_sync(name: "<group-name>")
```

**预期输出**：

```
contracts: N      — 检测到的 HTTP 契约总数
crossLinks: M     — 自动匹配的跨项目链接数
unmatched: K      — 未匹配的契约（通常为外部 API 调用）
missingRepos: []  — 必须为空，否则有仓库未被 GitNexus 识别
```

> **若 `missingRepos` 非空**：说明 group.yaml 中的某些 repo name 与 `list_repos` 返回的 `name` 不匹配。修正 group.yaml 中的 repo name 后重新 `group_sync`。

### 1.5.5 终端输出

```
🔗 多项目检测: 发现 5 个子项目
   → 已创建 GitNexus Group "eh-audit"
   → repos: backend=TBEH-release, mobile=cpic-mobile, pc-staff=cpic-pc-staff,
            portal=cpic-portal, visitor-mp=cpic-visiter-mp
   → group_sync 完成: 1,154 contracts | 13 cross-links | 0 missing repos

   ✅ 跨项目契约关联已建立，后续 /audit-discover 和 /audit-scan 可追踪前端→后端调用链
```

> **若为单项目**：输出 `ℹ️ 单项目模式，跳过 Group 链接`，直接进入 Phase 2A。

## Phase 2A: GitNexus 图谱提取

按以下顺序调用 GitNexus MCP，逐步构建 graph.json：

### Step 1: 获取 API 路由映射

```
mcp__gitnexus__route_map(repo: "<matched_name>")
```

提取节点类型：`Route`, `Handler`, `Middleware`
记录边类型：`HANDLES_ROUTE`, 中间件包装链

### Step 2: 获取关键符号上下文（分批次）

**关键符号定义**（满足任一即为关键）：
- 在 route_map 结果中作为 handler/middleware 出现的类
- 名称匹配 `*Controller`、`*Service`、`*ServiceImpl`、`*DAO`、`*Mapper`、`*Repository`、`*Auth*`、`*Permission*`、`*Interceptor`、`*Filter`
- 在 GitNexus 中被 ≥3 个其他符号调用的类

对关键符号分批调用 context（**每个符号一次调用，每批 ≤20 个并行**）：

```
mcp__gitnexus__context(name: "<SymbolName>", repo: "<matched_name>")
```

提取节点类型：`Class`, `Method`, `Interface`, `Function`, `Property`
记录边类型：`CALLS`, `IMPLEMENTS`, `EXTENDS`, `HAS_METHOD`, `IMPORTS`, `ACCESSES`, `METHOD_OVERRIDES`

### Step 3: 查询执行流程

```
mcp__gitnexus__query(query: "authentication authorization permission role database access", repo: "<matched_name>")
```

提取节点类型：`Process`（执行流程）
记录边类型：`STEP_IN_PROCESS`

### Step 4: Cypher 补充查询

**查询词必须根据项目语言适配。** 以下为 Java/Spring Boot 项目的默认模板，若项目语言为 TypeScript/Python，需对应调整类名模式和社区标签。

```cypher
-- 权限相关（根据项目语言调整 CONTAINS 关键词）
-- Java: 'auth', 'permission', 'security', 'shiro', 'role'
-- Node.js: 'auth', 'passport', 'jwt', 'guard', 'middleware'
-- Python: 'auth', 'permission', 'django', 'flask-login', 'rbac'
MATCH (f)-[:CodeRelation {type: 'MEMBER_OF'}]->(c:Community)
WHERE c.heuristicLabel CONTAINS 'auth'
   OR c.heuristicLabel CONTAINS 'permission'
   OR c.heuristicLabel CONTAINS 'security'
   OR c.heuristicLabel CONTAINS 'role'
RETURN f.name, f.filePath, f.kind, c.heuristicLabel

-- 类继承链（反序列化入口 — Java 重点关注）
MATCH (c:Class)-[:CodeRelation {type: 'EXTENDS'}]->(p:Class)
RETURN c.name, p.name, c.filePath

-- DAO ↔ DBTable 映射（提取表名）
MATCH (f:Function)-[:CodeRelation {type: 'ACCESSES'}]->(p)
WHERE f.name CONTAINS 'Dao' OR f.name CONTAINS 'Mapper' OR f.name CONTAINS 'Repository'
RETURN f.name, p.name, f.filePath
```

### Step 5: 组装 graph.json 基础结构

从 Step 1-4 的结果中提取节点和边，按类型分组：

```json
{
  "nodes": {
    "Route": [{"id": "route_1", "path": "/api/users", "method": "GET", "handler": "UserController.getUsers", ...}],
    "Controller": [{"id": "ctrl_1", "name": "UserController", "filePath": "...", ...}],
    "Service": [...],
    "DAO": [...],
    "Middleware": [...],
    "Class": [...],
    "Interface": [...],
    "DBTable": [...],
    "DBColumn": [...],
    "Dependency": [...],
    "Permission": [...],
    "Role": [...]
  },
  "edges": [
    {"from": "route_1", "to": "ctrl_1", "type": "HANDLED_BY"},
    {"from": "ctrl_1", "to": "svc_1", "type": "CALLS"},
    ...
  ]
}
```

## Phase 2B: tree-sitter 兜底解析

当项目未被 GitNexus 索引时，通过 Bash 执行本地解析脚本。

### 必备脚本

| 脚本 | 用途 | 缺失时 |
|------|------|--------|
| `scripts/graph_builder.py` | tree-sitter AST 解析 + semgrep 模式匹配 | 用 `Bash` 创建最小版本：tree-sitter 解析路由文件 + regex 提取类/方法/注解 |
| `scripts/dep_parser.py` | 解析依赖配置文件提取依赖项 | 用 `Bash` 创建最小版本：regex 解析 pom.xml/package.json |

> **脚本不存在时的策略**：用 `Bash` 即时创建最小可用版本（非完备但能跑），避免零产出。每个脚本初始版本控制在 50 行以内，后续按需增强。关键产出物（graph.json）的结构合规性优先于数据完整度。

### 执行顺序

```bash
# 1. 全量 AST 解析 + 模式匹配
python scripts/graph_builder.py --repo <project_path> --output 知识图谱.json --lang <detected_language>

# 2. 依赖文件解析
python scripts/dep_parser.py --repo <project_path> --output 知识图谱.json --append
```

脚本内部使用：
- `tree-sitter` 解析 AST（需先 `pip install tree-sitter` 确认可用）
- `semgrep` 规则匹配路由注册、权限注解、SQL 语句、HTTP 请求（需先 `semgrep --version` 确认可用）
- 若 tree-sitter/semgrep 不可用，降级为 `grep` + `regex` 方案

## Phase 3: 补充细节 + 输出

### 3.1 tree-sitter 补充细节（GitNexus 路径也需要）

**GitNexus 提供结构层，tree-sitter 提供词法层**。无论走哪个路径，最终都需要 tree-sitter 补充：

| 信息层 | GitNexus 提供 | tree-sitter 补充 |
|--------|:---:|:---:|
| 路由定义（路径/方法/handler） | ✅ route_map | — |
| 调用链（谁调谁） | ✅ context CALLS | — |
| 类继承/接口实现 | ✅ context EXTENDS/IMPLEMENTS | — |
| 权限注解/拦截器绑定 | ✅ context + cypher | ✅ 注解参数提取 |
| 方法参数类型/验证约束 | ❌ | ✅ `@Valid`/`@NotNull`/`@PathVariable` |
| SQL 语句内容/表字段映射 | ❌ | ✅ DAO 方法体内 SQL 字符串 |
| 依赖精确版本号 | ❌ | ✅ pom.xml / package.json 解析 |
| HTTP 请求参数/响应体结构 | 部分（route_map） | ✅ `@RequestBody`/`@RequestParam` 类型 |
| 反序列化入口（readObject/ObjectInputStream） | ❌ | ✅ semgrep 模式匹配 |

```bash
python scripts/code_trimmer.py --graph 知识图谱.json --repo <project_path> --lang <detected_language>
```

> **脚本缺失处理**：若 `scripts/code_trimmer.py` 不存在，先用 `Bash` 创建基础版本。脚本只需完成：① grep 提取注解和参数类型 ② regex 提取 DAO 中的 SQL 字符串 ③ 解析依赖文件中的版本号。不完备的提取优于跳过。

### 3.2 写入 graph.json

将最终合并的图谱写入 `知识图谱.json`。

### 3.3 终端输出统计

```
✅ 图谱初始化完成

  📊 统计:
     • 文件数:    2,847
     • 总节点数:  175,302
     • 总边数:    421,070

  🔗 API 路由:    156
  🗄️  数据库表:   42
  📦 依赖包:      87

  📁 输出: 知识图谱.json (~15.2 MB)
```

## graph.json 数据格式约定

所有节点必须包含 `id`（格式：`{type}_{序号}`）和 `createdAt`（ISO 8601）字段，所有边必须包含 `from`、`to`、`type` 字段。`lastModified` 初始等于 `createdAt`。

**节点类型 (nodes)**：

| Key | 来源 | 包含字段 |
|-----|------|----------|
| `Route` | route_map | id, path, method, handler, auth, params, response |
| `Controller` | context | id, name, filePath, package |
| `Service` | context | id, name, filePath, methods |
| `DAO` | context | id, name, filePath, dbTable |
| `Middleware` | route_map | id, name, type (auth/rate-limit/log) |
| `DBTable` | tree-sitter + cypher | id, name, columns, indexes |
| `DBColumn` | tree-sitter | id, name, type, nullable, constraints |
| `Dependency` | dep_parser | id, groupId, artifactId, version, scope |
| `Permission` | context | id, name, annotation, guardedRoutes |
| `Role` | context | id, name, permissions |

**边类型 (edges)**：

| type | 含义 |
|------|------|
| `HANDLED_BY` | Route → Controller |
| `CALLS` | Method → Method, Controller → Service |
| `ACCESSES` | DAO → DBTable |
| `GUARDED_BY` | Route → Middleware |
| `ASSIGNED_TO` | Permission → Role |
| `DEPENDS_ON` | Project → Dependency |
| `EXTENDS` | Class → Class |
| `IMPLEMENTS` | Class → Interface |
| `HAS_COLUMN` | DBTable → DBColumn |
| `HAS_METHOD` | Class → Method |

## Phase 4: 产出质量检查

### 4.1 覆盖范围检查

| 检查项 | 方法 | 通过条件 |
|--------|------|----------|
| 项目索引 | `list_repos` 中是否有目标项目 | 所有子项目均出现 |
| Group 链接 | 多项目时是否创建了 group.yaml | `group_list` 含目标 group |
| 知识图谱 | graph.json 文件存在且 > 100KB | 非空文件 |

### 4.2 完整性检查

| 检查项 | 方法 | 阈值 | 动作 |
|--------|------|:---:|------|
| 路由提取 | graph.json Route 节点数 vs `grep @RequestMapping` 行数 | ≥ 80% | < 80% → 警告: 路由提取不完整 |
| 节点类型 | 是否包含 Controller/Service/DAO 节点 | 3/3 | 缺 → 警告 |
| Git 仓库 | 所有子项目是否已 `git init` | 100% | 缺 → 引导修复 |

### 4.3 提取逻辑检查

| 检查项 | 异常信号 |
|--------|----------|
| **graph.json** | 总节点 < 500 或 总边 < 1,000（小项目除外） |
| **路由路径** | 路径不含 `/` |
| **group.yaml** | `missingRepos` 非空 |

### 4.4 用户确认

```
✅ 初始化质量检查完成

   覆盖范围: ✅ 5/5 项目已索引 | group eh-audit 已创建
   完整性:   ✅ 4,392 节点 / 2,075 边 | Controller/Service/DAO 齐
   提取逻辑: ✅ 1,087 路由 | 路径格式正常

   → 产出: 知识图谱.json
```

## Common Mistakes

| 错误 | 正确做法 |
|------|----------|
| 跳过 Pre-flight 工具检查直接执行 | 必须先检查 Python/Git，缺失则引导安装 |
| 可选工具缺失时也阻止执行 | tree-sitter/semgrep/GitNexus CLI 缺失只记录降级策略，不阻塞 |
| 项目未索引就直接回退 tree-sitter | 先尝试 `npx gitnexus analyze` 索引，失败再回退 |
| GitNexus CLI 不可用时放弃索引 | 输出安装指引 `npm install -g gitnexus`，用户可后续补装 |
| 跳过 Phase 0 直接执行 | 必须先收集确认所有参数再执行 |
| `list_repos` 匹配失败时放弃 | 尝试多种匹配方式（name/path/remoteUrl），都失败走索引→回退流程 |
| 只看 GitNexus 不看本地实际情况 | GitNexus 索引路径可能与本地不同，需用 git remote 校验 |
| 只跑 GitNexus 不跑 tree-sitter 补充 | GitNexus 缺少参数级细节，必须用 tree-sitter 补充 |
| graph.json 节点无 `id` 字段 | 每个节点必须有 `{type}_{index}` 格式的唯一 id |
| 覆盖已有图谱不提示 | 检测到已有 graph.json 必须询问用户 |
| 一次 context 调用查询过多符号 | 分批调用，每批不超过 20 个符号 |
| 多项目检测到但不创建 Group | 必须执行 Phase 1.5，否则后续 /audit-scan 无法追踪前端→后端调用链 |
| group.yaml 中 repo name 写成本地路径 | 必须使用 `list_repos` 返回的 `name` 值 |
| group_sync 后不检查 `missingRepos` | 若非空则 group 配置有误，需修正后重试 |
| 仅索引部分子项目 | 所有子项目必须先 `git init` 再 `gitnexus analyze`，确保全部进入 GitNexus |
| Group links 为空不预设认证端点 | 至少为每个 consumer 预设 `GET::/auth/authenticated` 和 `GET::/auth/info` |
