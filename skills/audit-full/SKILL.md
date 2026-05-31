---
name: audit-full
description: Use when the user invokes /audit-full, or says "知识治理", "全量审计", "完整安全审计", "一键审计", "full pipeline", "end-to-end audit", "run all audit steps", "complete security assessment", "自动化审计流程". This is the orchestrator that chains audit-init → discover → scan → export → coverage sequentially. Each individual skill can also be called independently.
---

# /audit-full — 一键全量审计工作流

## Overview

将前 5 个 Skill 串联为完整审计流水线，用户一次交互即可走完「图谱初始化 → 资产发现 → 安全审计 → 结果导出 → 覆盖率查看」。同时每个 Skill 保持独立可调用。

```
/audit-full --repo <path>
    │
    ├─ Step 1: audit-init        → graph.json
    ├─ Step 2: audit-discover     → assets/*.json
    ├─ Step 3: audit-scan         → findings/*.json + coverage.json
    ├─ Step 4: audit-export       → output/* (6种格式)
    └─ Step 5: audit-coverage     → 终端覆盖率报告
```

## When to Use

**命令触发：**
- `/audit-full` — 完整流程
- `/audit-full --repo <path>` — 指定项目
- `/audit-full --skip-init` — 已有图谱，跳过初始化
- `/audit-full --stop-at scan` — 只到审计，不导出

**自然语言触发：**
- "知识治理" / "全量审计" / "一键审计" / "完整安全审计"
- "跑一遍完整审计流程" / "自动化审计" / "端到端安全评估"
- "full pipeline" / "end-to-end audit" / "complete security assessment"
- "帮我审计整个项目" / "完整安全扫描"

**When NOT to use:**
- 已有图谱仅需增量分析 → `/audit-diff`
- 单步操作 → 直接调用对应 Skill

## 前置信息一次性收集

> **核心设计**：在流程开始前，一次性收集所有 Skill 需要的参数，后续步骤全部静默执行。

### 提问模板

```
┌──────────────────────────────────────────────────┐
│ /audit-full 全量审计流程                           │
│                                                   │
│ 将依次执行:                                        │
│   Step 1: 图谱初始化 (audit-init)                  │
│   Step 2: 资产发现   (audit-discover, 4 Agent 并行) │
│   Step 3: 安全审计   (audit-scan, 6 Agent 并行)     │
│   Step 4: 结果导出   (audit-export, 6 种格式)       │
│   Step 5: 覆盖率查看 (audit-coverage)              │
│                                                   │
│ 预计 Token: 15-25万 | 预计耗时: 15-30分钟           │
└──────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────┐
│ 问题 1/4: 项目源码路径 (--repo)                    │
│                                                   │
│ ○ 当前工作目录: /path/to/project (Recommended)     │
│ ○ 其他路径: ________________                      │
└──────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────┐
│ 问题 2/4: 审计深度 (--risk-level)                  │
│                                                   │
│ ○ HIGH + CRITICAL (Recommended, Token 约15万)     │
│ ○ CRITICAL only (快速, Token 约8万)               │
│ ○ MEDIUM + (深度, Token 约25万)                   │
│ ○ ALL (全量, Token 约35万)                        │
└──────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────┐
│ 问题 3/4: AI 模型 (--model)                       │
│                                                   │
│ ○ 统一 Sonnet (Recommended, 均衡)                 │
│ ○ 混合 (审计自动分配 Opus/Sonnet/Haiku)            │
│ ○ 统一 Haiku (快速, 成本最低)                      │
└──────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────┐
│ 问题 4/4: 导出格式 (--format)                      │
│                                                   │
│ ○ 全部 6 种 (Recommended)                         │
│ ○ 仅 Burp Suite + 综合报告                        │
│ ○ 仅综合报告                                      │
│ ○ 跳过导出 (仅到 Step 3)                          │
└──────────────────────────────────────────────────┘
```

### 回显确认

```
✅ 全量审计配置确认:

   📋 流程:
      Step 1: 图谱初始化    → .claude/audit/graph.json
      Step 2: 资产发现      → .claude/audit/assets/
      Step 3: 安全审计      → .claude/audit/findings/
      Step 4: 结果导出      → .claude/audit/output/
      Step 5: 覆盖率查看    → 终端报告

   ⚙️ 参数:
      项目路径: /path/to/project
      审计深度: HIGH + CRITICAL
      AI 模型:  混合 (Opus×3 + Sonnet×2 + Haiku×1)
      导出格式:  全部 6 种

   💰 预计: Token 15-25万 | 耗时 15-30分钟

→ 确认执行? (输入 yes 开始)
```

---

## 流水线执行

### 总体规则

| 规则 | 说明 |
|------|------|
| **顺序执行** | Step 1→2→3→4→5，每步完成后检查产出再进下一步 |
| **可跳过** | 若产出文件已存在且用户未指定 `--force`，询问是否跳过 |
| **可中断恢复** | 某步失败不丢弃已完成步骤的产出，修复后可 `--resume-from <step>` |
| **进度可见** | 每步开始/完成时输出进度条和耗时 |
| **预算感知** | 每步完成后报告累计 Token，超出预算时询问是否继续 |

### 进度输出模板

```
🔄 全量审计进行中...

  [█████░░░░░░░░░░░░░░░] Step 1/5: 图谱初始化          ⏳ 运行中...
  [██████████░░░░░░░░░░] Step 2/5: 资产发现            ⏳ 排队中
  [███████████████░░░░░] Step 3/5: 安全审计            ⏳ 排队中
  [████████████████████░] Step 4/5: 结果导出            ⏳ 排队中
  [█████████████████████] Step 5/5: 覆盖率查看          ⏳ 排队中

  累计 Token: 3,200 | 已用时: 2m 15s
```

### 可跳过判断

```
Step 1: .claude/audit/graph.json 存在?
  → YES: "graph.json 已存在 (2026-05-31 生成)，是否跳过初始化?"
         ○ 跳过 (Recommended) / ○ 重新生成

Step 2: .claude/audit/assets/routes.json 存在?
  → YES: "资产清单已存在 (156 条路由)，是否跳过发现?"
         ○ 跳过 (Recommended) / ○ 重新提取

Step 3: .claude/audit/findings/ 存在?
  → YES: "审计结果已存在 (45 个漏洞)，是否跳过审计?"
         ○ 跳过 (Recommended) / ○ 重新审计

Step 4: .claude/audit/output/ 存在?
  → YES: "导出文件已存在，是否跳过导出?"
         ○ 跳过 (Recommended) / ○ 重新导出

Step 5: .claude/audit/coverage.json 存在?
  → 始终执行 (纯读取操作，Token 极低)
```

### 中断恢复

```
若 Step 3 失败 (Token 超预算)：

  ✅ Step 1: 已完成 — graph.json OK
  ✅ Step 2: 已完成 — assets/ OK
  ❌ Step 3: 失败   — Token 超预算
  ⏭ Step 4-5: 未执行

  → 修复建议:
    1. 降低审计深度: /audit-full --resume-from 3 --risk-level CRITICAL
    2. 增加预算:     /audit-full --resume-from 3 --budget 300000
    3. 单步重试:     /audit-scan --risk-level CRITICAL
```

---

## 完成输出

```
✅ 全量审计完成!

────────────────────────────────────────────
  📊 总览
────────────────────────────────────────────
  Step 1 (图谱):     ✅ 175,302 节点, 421,070 边        [2m 15s]
  Step 2 (资产):     ✅ 156 路由, 42 表, 38 权限         [4m 30s]
  Step 3 (审计):     ✅ 45 漏洞 (CRITICAL 12, HIGH 24)  [8m 20s]
  Step 4 (导出):     ✅ 6 种格式导出完成                  [1m 10s]
  Step 5 (覆盖率):   ✅ 接口覆盖率 96%, 漏洞覆盖率 93%     [5s]

────────────────────────────────────────────
  🔴 需关注
────────────────────────────────────────────
  12 个 CRITICAL 漏洞需立即修复
  6 条接口未覆盖审计 (受预算限制)

────────────────────────────────────────────
  📁 完整产出
────────────────────────────────────────────
  .claude/audit/
  ├── graph.json              ← 知识图谱
  ├── assets/                  ← 资产清单
  ├── findings/                ← 审计结果
  ├── coverage.json            ← 覆盖率矩阵
  ├── output/                  ← 导出文件 (6 种格式)
  └── delta/                   ← (后续 /audit-diff 使用)

  💰 总 Token: 168,500 | 总耗时: 16m 20s
  ────────────────────────────────────────────
  后续操作:
    /audit-coverage     查看覆盖率详情
    /audit-diff         下次代码变更时增量分析
    /audit-export       重新导出指定格式
```

---

## 各 Skill 仍可独立调用

| 场景 | 命令 |
|------|------|
| 只想重建图谱 | `/audit-init` |
| 只想看覆盖率 | `/audit-coverage` |
| 已有图谱只想提资产 | `/audit-discover` |
| 只想审计指定类型 | `/audit-scan --type sqli` |
| 只想导出 Burp | `/audit-export --format burp` |
| 代码变更后增量分析 | `/audit-diff` |

> `/audit-full` 是快捷方式，不替代独立 Skill。每个 Skill 的功能和参数完全保留。

## Common Mistakes

| 错误 | 正确做法 |
|------|----------|
| 流程中每步都重新交互问参数 | 前置一次性收集所有参数，后续静默执行 |
| 某步失败丢弃前面所有产出 | 已完成步骤的产出保留，支持 `--resume-from` |
| 不管已有数据直接全量重跑 | 每步检查已有产出文件，询问是否跳过 |
| 流程中不报告进度 | 每步开始/完成输出进度条和耗时 |
| /audit-full 替代了独立 Skill | 始终保留独立调用能力，各自参数不变 |
| 跳过检查导致后续步骤失败 | 每步完成后验证产出文件存在且格式正确才进下一步 |