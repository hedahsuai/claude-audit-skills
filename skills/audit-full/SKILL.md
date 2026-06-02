---
name: audit-full
description: Use when the user invokes /audit-full, or says "知识治理", "全量审计", "完整安全审计", "一键审计", "full pipeline", "end-to-end audit", "run all audit steps", "complete security assessment", "自动化审计流程". Dynamic orchestrator that detects current project state and intelligently determines which steps to execute.
---

# /audit-full — 动态全量审计工作流

## Overview

**不是固定流水线，而是动态编排器。** 执行前先扫描项目当前状态，智能判断哪些步骤需要执行、哪些已过期、哪些可跳过，然后按需调度各 Skill。

## When to Use

**命令触发：**
- `/audit-full` — 自动检测状态并执行
- `/audit-full --force` — 跳过检测，全量重跑

**自然语言触发：**
- "知识治理" / "全量审计" / "一键审计" / "完整安全审计"

**When NOT to use:**
- 仅需单步操作 → 直接调用对应 Skill（各 Skill 保持独立可调用）

## Execution Flow

```
/audit-full
    │
    ▼
┌─ Phase 0: 项目体检 (状态感知) ────────────┐
│  • 检测项目结构 (单/多项目)               │
│  • python script/audit_state.py           │
│  • 扫描已有产出 → 构建状态快照             │
│  • 检查源码变更                            │
│  • 展示状态面板 + 推荐操作                 │
│  • AskUserQuestion 确认执行方案            │
└────────────┬─────────────────────────────┘
             ▼
┌─ Phase 1-N: 按需执行 ─────────────────────┐
│  仅执行状态面板确认的步骤                   │
│  每步完成 → 运行该 Skill 质量检查           │
│  全部 PASS → 下一步                        │
│  有 WARN → 展示警告，询问是否继续           │
│  有 ERROR → 暂停，展示修复方案              │
└────────────┬─────────────────────────────┘
             ▼
┌─ 完成输出 ────────────────────────────────┐
│  汇总报告 + 未修复项清单                    │
│  写入 .audit_state.json                   │
└──────────────────────────────────────────┘
```

---

## Phase 0: 项目体检

### 0.1 状态扫描

执行状态检测脚本：

```bash
python script/audit_state.py
```

该脚本自动检测：

| 检测项 | 方法 |
|--------|------|
| **项目结构** | 扫描子目录中的 pom.xml / package.json |
| **Step 1-4 产出** | 检查每个预期文件是否存在 + 大小是否正常 |
| **源码变更** | git log 检查是否有新提交 |
| **产出时间** | 读取文件修改时间 |

### 0.2 状态判定

每个步骤标记为以下状态之一：

| 状态 | 含义 | 图标 |
|------|------|:---:|
| **done** | 所有预期文件存在且大小正常 | ✅ |
| **stale** | 文件存在但源码有更新（产出时间 < 最新 commit 时间） | ⚠️ |
| **partial** | 部分文件存在，部分缺失 | ⚡ |
| **damaged** | 文件存在但大小异常（可能生成失败） | ❌ |
| **missing** | 无任何产出文件 | ⬜ |

### 0.3 决策矩阵

根据状态自动推荐操作：

| 检测结果 | 推荐 | 说明 |
|----------|------|------|
| 全部 done + 无变更 | `skip_all` | 仅查看覆盖率，询问是否强制重跑 |
| 全部 done + 有变更 | `incremental` | 保留图谱，重跑 scan + export |
| init done, 其余 partial | `complete_partial` | 补执行缺失步骤 |
| 某步 damaged | `fix_damaged` | 定位损坏步骤，修复后重跑 |
| 全部 missing | `full` | 全量执行所有步骤 |

### 0.4 状态面板

展示检测结果并请求用户确认：

```
┌──────────────────────────────────────────────┐
│  /audit-full — 项目体检结果                    │
│                                               │
│  项目结构: 多项目 (5 子项目)                    │
│  GitNexus: group eh-audit 已链接              │
│                                               │
│  Step 1 图谱     ✅ 知识图谱.json (1.6 MB)     │
│  Step 2 资产     ✅ 安全知识库/ (7/7 文件)     │
│  Step 3 审计     ⚠️ 源码有变更 (3 commits)     │
│  Step 4 导出     ✅ 审计测试导出文件/ (3/3)    │
│                                               │
│  📋 推荐: 源码有变更，建议重审 Step 3+4        │
│                                               │
│  ○ A. 增量更新 (重审 Step 3+4) Recommended    │
│  ○ B. 全量重跑 (所有步骤)                      │
│  ○ C. 仅补缺失 (跳过已完成的)                   │
│  ○ D. 仅查看报告 (不执行任何步骤)               │
└──────────────────────────────────────────────┘
```

### 0.5 用户确认

根据选项确定执行计划，记录到执行队列。后续 Phase 1-N 仅执行队列中的步骤。

---

## Phase 1-N: 按需执行

### 执行规则

| 规则 | 说明 |
|------|------|
| **仅执行队列中的步骤** | 跳过的步骤不消耗 Token |
| **每步后质量门控** | 调用该 Skill 的质量检查 Phase |
| **失败不丢弃** | 已完成步骤的产出保留 |
| **进度可感知** | 实时输出当前进度和累计消耗 |

### 质量门控

```
Step N 执行完毕
  → 运行: python script/quality_check.py --step <step>
       (step: init / discover / scan / export)
  → 全部 PASS → 自动进入 Step N+1
  → 有 WARN → 输出警告 + "是否继续?" 
  → 有 ERROR → 暂停 + 展示修复方案 + AskUserQuestion
```

### 进度输出

```
🔄 动态审计执行中...

  [✅] Step 1: 图谱初始化      — 跳过 (已完成)
  [✅] Step 2: 资产发现        — 跳过 (已完成)
  [▶] Step 3: 安全审计        — 执行中 (源码有变更)    [3m 20s]
  [ ] Step 4: 结果导出        — 等待
  [ ] Step 5: 覆盖率          — 等待

  累计 Token: 45,200
```

---

## 中断恢复

若某步执行失败或被中断，下次执行 `/audit-full` 时 Phase 0 会自动检测到 partial/damaged 状态，推荐修复方案。

```
.do_not_execute: 以下仅为示意，实际行为由 Phase 0 检测结果决定

上次执行 Step 3 时中断:

  ✅ Step 1: 已完成 — 知识图谱.json OK
  ✅ Step 2: 已完成 — 安全知识库/ OK
  ❌ Step 3: 中断   — 安全审计文件/ 部分文件损坏
  ⬜ Step 4: 未执行

  → Phase 0 检测: Step 3 status=partial
  → 推荐: 修复 Step 3 (仅重跑缺失的审计类型)
```

---

## 完成输出

```
✅ 动态审计完成

  执行计划: 增量更新 (Step 3+4)
  跳过: Step 1 (图谱) / Step 2 (资产)

  Step 3 (安全审计): ✅ 25 发现 (CRITICAL 3, HIGH 12)
  Step 4 (结果导出): ✅ 3 份文件
  Step 5 (覆盖率):   ✅ 100%

  📁 全部产出:
     知识图谱.json | 安全知识库/ | 安全审计文件/ | 审计测试导出文件/

  💰 本次消耗: Token 85,000 | 耗时 8m 30s
```

---

## 各 Skill 仍可独立调用

`/audit-full` 是编排器，不替代独立 Skill。任何时候都可以单独调用：

| 场景 | 命令 |
|------|------|
| 只想重建图谱 | `/audit-init` |
| 只想提取资产 | `/audit-discover` |
| 只想审计 | `/audit-scan` |
| 只想导出 | `/audit-export` |
| 增量分析 | `/audit-diff` |

## Common Mistakes

| 错误 | 正确做法 |
|------|----------|
| 不检测状态直接全量重跑 | Phase 0 必须先扫描已有产出 |
| 跳过检查导致后续步骤失败 | 每个 Step 完成后质量门控 |
| 中断后丢弃已有产出 | 已完成步骤的产出始终保留 |
| 状态面板只展示不交互 | 必须 AskUserQuestion 让用户选择执行方案 |
| 全量执行时每步都重新交互 | Phase 0 一次确认，后续自动执行 |
