---
name: audit-coverage
description: Use when the user invokes /audit-coverage, or asks "what's the audit coverage", "how much of the code has been audited", "what's left to audit", "show audit progress", "coverage report", "审计覆盖率", "还有哪些没审计". Also use when the user wants to see which API routes or vulnerability types have been audited vs. pending.
---

# /audit-coverage — 审计覆盖率查看

## Overview

读取 `.claude/audit/coverage.json`，计算并展示当前项目的安全审计覆盖率：哪些接口已审计、哪些漏洞类型已覆盖、哪些待完成。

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
│  Read .claude/audit/coverage.json        │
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
└──────────────────────────────────────────┘
```

## Step 1: 读取 coverage.json

```
Read .claude/audit/coverage.json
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

## Common Mistakes

| 错误 | 正确做法 |
|------|----------|
| coverage.json 不存在时自行估算覆盖率 | 必须告知用户先运行 /audit-scan |
| n/a 项计入覆盖率分母 | n/a 表示该接口不适用此漏洞类型，排除在计算外 |
| 只输出数字不给出建议 | 必须按严重度排序未覆盖项并给出操作建议 |
| 忽略 findings_count | 同时展示已发现漏洞数量，让用户了解审计深度 |
