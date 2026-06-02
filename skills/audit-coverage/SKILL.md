---
name: audit-coverage
description: Use when the user invokes /audit-coverage, or asks "what's the audit coverage", "how much of the code has been audited", "what's left to audit", "show audit progress", "coverage report", "审计覆盖率", "还有哪些没审计". Also use when the user wants to see which API routes or vulnerability types have been audited vs. pending.
---

# /audit-coverage — 审计覆盖率查看

## Overview

读取 `安全审计文件/审计覆盖率.json`，计算并展示当前项目的安全审计覆盖率：哪些接口已审计、哪些漏洞类型已覆盖、哪些待完成。

## When to Use

**命令触发：**
- `/audit-coverage`

**自然语言触发：**
- "查看审计覆盖率" / "还有哪些没审计" / "审计进度"
- "what's the audit coverage" / "show audit progress"
- "what's left to audit" / "coverage report"

**When NOT to use:**
- 执行审计 → 使用 `/audit-scan`
- 导出报告 → 使用 `/audit-export`
- 增量分析 → 使用 `/audit-diff`

## Execution Flow

```
/audit-coverage (或自然语言)
    │
    ▼
┌─ Step 1: 读取 coverage.json ─────────────┐
│  Read 安全审计文件/审计覆盖率.json        │
│  ├─ 存在 → 解析 → Step 2                 │
│  └─ 不存在 → 提示先执行 /audit-scan       │
└────────────┬─────────────────────────────┘
             ▼
┌─ Step 2: 计算覆盖率 ─────────────────────┐
│  • 接口维度：每个 route 的完成/待审/不适用 │
│  • 漏洞维度：每种 type 的完成/待审/不适用  │
│  • 严重度分布：CRITICAL/HIGH/MEDIUM/LOW   │
└────────────┬─────────────────────────────┘
             ▼
┌─ Step 3: 终端输出 ───────────────────────┐
│  覆盖率矩阵 + 未覆盖清单 + 统计摘要       │
└────────────┬─────────────────────────────┘
             ▼
┌─ Step 4: 未覆盖检测 + 补充扫描提示 ───────┐
│  • 检测覆盖率 < 80% 的漏洞类型            │
│  • 自动 AskUserQuestion 提示是否补审     │
│  • 用户确认 → 调用 /audit-scan --type     │
│  • 用户跳过 → 记录建议供后续跟进          │
└──────────────────────────────────────────┘
```

## Step 1: 读取 coverage.json

```
Read 安全审计文件/审计覆盖率.json
```

若文件不存在：

```
❌ 未找到 coverage.json

   审计尚未执行或未完成。请先运行:

   /audit-scan           # 全量审计
   /audit-scan --type <type>  # 指定类型审计

   审计完成后 coverage.json 会自动生成。
```

## Step 2: 解析与计算

### coverage.json 格式

```json
{
  "matrix": {
    "GET /api/user/list|sqli": "done",
    "GET /api/user/list|xss": "done",
    "GET /api/user/list|authz": "pending",
    "POST /api/device/upload|sqli": "done",
    "POST /api/device/upload|deser": "done",
    "GET /api/health|sqli": "n/a",
    ...
  },
  "findings_count": {
    "sca": 12,
    "sqli": 8,
    "xss": 5,
    "deser": 3,
    "ssrf": 2,
    "authz": 15
  },
  "last_scan": "2026-05-31T10:30:00Z"
}
```

### 计算公式

```
接口覆盖率 = done_routes / (done_routes + pending_routes)
  (n/a 不计入分母)

漏洞覆盖率 = done_checks / (done_checks + pending_checks)
  (n/a 不计入分母)

按严重度:
  CRITICAL 覆盖率 / HIGH 覆盖率 / MEDIUM 覆盖率 / LOW 覆盖率

按漏洞类型:
  sca 覆盖率 / sqli 覆盖率 / xss 覆盖率 / deser 覆盖率 / ssrf 覆盖率 / authz 覆盖率
```

## Step 3: 终端输出

```
📊 审计覆盖率报告

────────────────────────────────────────────
  总体指标
────────────────────────────────────────────
  接口覆盖率:    ████████████░░░░  82% (128/156)
  漏洞覆盖率:    ██████████████░  93% (870/936)
  上次审计:      2026-05-31 10:30

────────────────────────────────────────────
  按漏洞类型
────────────────────────────────────────────
  SCA (组件漏洞)     ████████████████ 100% (156/156)
  SQL注入            ██████████████░░  89% (139/156)
  XSS                ███████████████░  94% (147/156)
  反序列化            ████████████████ 100% (156/156)
  SSRF               ████████████████ 100% (156/156)
  越权               ███████████░░░░░  74% (116/156)

────────────────────────────────────────────
  未覆盖项 (28 项待审计)
────────────────────────────────────────────
  🔴 CRITICAL (2):
     POST /api/device/import  | sqli
     POST /api/device/import  | authz

  🟠 HIGH (8):
     GET  /api/user/export    | sqli
     POST /api/order/create   | authz
     ...

  🟡 MEDIUM (12):
     ...

  ⚪ LOW (6):
     ...

────────────────────────────────────────────
  建议操作
────────────────────────────────────────────
  1. 🔴 优先处理 2 项 CRITICAL 未覆盖:
     /audit-scan --route "POST /api/device/import"

  2. 🟠 再处理 8 项 HIGH:
     /audit-scan --type sqli --type authz --risk-level HIGH

  3. 💡 MEDIUM/LOW 可延后或批量处理
```

## 交互选项

若 coverage.json 中有大量未覆盖项（>50），提供筛选选项：

```
┌─────────────────────────────────────────┐
│ 未覆盖项较多 (58 项)，是否筛选查看?       │
│                                          │
│ ○ 只看 CRITICAL+HIGH (Recommended)      │
│ ○ 按漏洞类型筛选                         │
│ ○ 按接口路径筛选                         │
│ ○ 显示全部                              │
└─────────────────────────────────────────┘
```

## Step 4: 未覆盖自动检测 + 补充扫描提示

> **这是自动执行的步骤**：覆盖率报告展示完毕后，必须自动检测覆盖率 < 80% 的漏洞类型，并主动询问用户是否补充扫描。

### 4.1 覆盖率阈值

| 阈值 | 状态 | 动作 |
|------|:---:|------|
| ≥ 80% | ✅ 充分覆盖 | 无需操作 |
| 40% – 79% | ⚠️ 部分覆盖 | 提示用户补审 |
| < 40% | 🔴 严重不足 | 强烈建议立即补审 |

### 4.2 自动检测逻辑

展示覆盖率报告后，立即执行以下检测：

```
对每种漏洞类型:
  if coverage_pct < 80%:
    uncovered_types.append({
      type: "<类型>",
      pct: <覆盖率>,
      pending: <待审数量>,
      severity: <pct < 40% ? 'critical' : 'warning'>
    })

if uncovered_types 非空:
  调用 AskUserQuestion 提示用户
```

### 4.3 提示模板

```
┌─────────────────────────────────────────┐
│ 检测到未充分覆盖的漏洞类型                │
│                                          │
│ ⚠️ XSS: 46% (587项待审)                  │
│ 🔴 SSRF/命令注入: 27% (269项待审)         │
│                                          │
│ 是否需要补充扫描?                         │
│                                          │
│ ○ 是，扫描所有未覆盖类型 (Recommended)    │
│ ○ 仅扫描覆盖率 < 40% 的类型 (SSRF)        │
│ ○ 手动指定扫描类型                        │
│ ○ 暂不补充，记录待后续跟进                │
└─────────────────────────────────────────┘
```

### 4.4 用户确认后执行

根据用户选择，自动调用 audit-scan：

| 用户选择 | 执行动作 |
|----------|----------|
| 扫描所有未覆盖 | `Skill("audit-scan", "--type xss --type ssrf")` |
| 仅 < 40% 的类型 | `Skill("audit-scan", "--type ssrf")` |
| 手动指定 | 弹出二级选项让用户勾选具体类型 |
| 暂不补充 | 记录到 `coverage.json` 的 `skipped` 字段，输出建议: "可稍后执行 /audit-scan --type xss --type ssrf 补审" |

### 4.5 skipped 记录

若用户选择暂不补充，写入 `coverage.json`：

```json
{
  "skipped": {
    "xss": {"pct": 46, "pending": 587, "reason": "user_deferred", "timestamp": "..."},
    "ssrf": {"pct": 27, "pending": 269, "reason": "user_deferred", "timestamp": "..."}
  },
  "suggested_commands": [
    "/audit-scan --type xss",
    "/audit-scan --type ssrf"
  ]
}
```

> 下次执行 `/audit-coverage` 时，若 `skipped` 中有记录，优先提示用户之前跳过的类型。

## Common Mistakes

| 错误 | 正确做法 |
|------|----------|
| coverage.json 不存在时自行估算覆盖率 | 必须告知用户先运行 /audit-scan |
| n/a 项计入覆盖率分母 | n/a 表示该接口不适用此漏洞类型，排除在计算外 |
| 只输出数字不给出建议 | 必须按严重度排序未覆盖项并给出操作建议 |
| 忽略 findings_count | 同时展示已发现漏洞数量，让用户了解审计深度 |
| **展示覆盖率后不检测未覆盖类型** | **必须自动检测 < 80% 的类型并 AskUserQuestion 提示补充扫描** |
| **用户跳过补审不记录** | **必须在 coverage.json skipped 字段记录跳过原因和时间** |
| **下次 coverage 检查忽略之前的 skipped** | **skipped 中有记录时优先提示用户** |
| **补审提示不提供差异化选项** | **按覆盖率严重度 (🔴<40% / ⚠️40-79%) 提供分级推荐** |
