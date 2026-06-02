---
name: audit-export
description: Use when the user invokes /audit-export, or says "export audit results", "generate report", "导出审计结果", "生成报告", "导出漏洞接口", "vulnerability report". Triggered after /audit-scan to export consolidated vulnerability report + affected routes JSON + vulnerable request messages.
---

# /audit-export — 结果导出

## Overview

读取审计产出（findings/ + api-inventory.md），导出三份文件：
1. **漏洞整合报告** (综合审计报告.md) — 综合审计报告，含漏洞详情、受影响接口、修复优先级
2. **受影响接口清单** (受影响接口清单.json) — JSON 格式，漏洞报告中所有受影响接口的结构化数据
3. **漏洞接口请求报文** (漏洞接口请求报文.md) — 仅导出有漏洞的接口的 Burp HTTP 请求报文

## When to Use

**命令触发：**
- `/audit-export`

**自然语言触发：**
- "导出审计结果" / "生成报告" / "导出漏洞接口"
- "export audit results" / "generate vulnerability report"

**前置条件：** `安全审计文件/` 目录必须存在 + `安全知识库/全量API接口清单.md` 必须存在。

**When NOT to use:**
- 审计尚未执行 → `/audit-scan`
- 图谱未初始化 → `/audit-init`
- 资产未发现 → `/audit-discover`

## Execution Flow

```
/audit-export
    │
    ▼
┌─ Phase 0: 前置检查 ───────────────────────┐
│  • 检查 findings/ 是否存在                 │
│  • 检查 审计测试导出文件/api-inventory.md 是否存在   │
│  • 缺失 → 提示先执行对应 Skill             │
└────────────┬─────────────────────────────┘
             ▼
┌─ Phase 1: 读取输入 ───────────────────────┐
│  • 读取所有 安全审计文件/*.md                │
│  • 读取 coverage.json                      │
│  • 读取 审计测试导出文件/api-inventory.md (仅用于    │
│    查找受影响接口的请求报文)                │
└────────────┬─────────────────────────────┘
             ▼
┌─ Phase 2: 生成三份产出 ───────────────────┐
│  ① 综合审计报告.md          综合审计报告       │
│  ② 受影响接口清单.json       受影响接口(JSON)   │
│  ③ 漏洞接口请求报文.md       漏洞接口请求报文   │
└────────────┬─────────────────────────────┘
             ▼
┌─ Phase 3: 输出 ───────────────────────────┐
│  写入 审计测试导出文件/ 目录                        │
│  终端输出文件清单                          │
└──────────────────────────────────────────┘
```

## Phase 0: 前置检查

### 0.1 检查 findings

```
Read 安全审计文件/  → 为空或不存在 → 提示先执行 /audit-scan
```

### 0.2 检查 api-inventory.md

```
Read 安全知识库/全量API接口清单.md  → 不存在 → 提示先执行 /audit-discover
```

## Phase 1: 读取输入

```bash
# 读取所有 findings
cat 安全审计文件/SCA组件漏洞报告.md
cat 安全审计文件/SQL注入审计报告.md
cat 安全审计文件/XSS审计报告.md
cat 安全审计文件/反序列化加密审计报告.md
cat 安全审计文件/SSRF命令注入审计报告.md
cat 安全审计文件/越权审计报告.md

# 读取覆盖率
cat 安全审计文件/审计覆盖率.json
```

## Phase 2: 生成三份产出

### 产出 ①: 漏洞整合报告 (综合审计报告.md)

**生成方式**: Python 脚本 (结构部分) + Agent (文字描述部分)

**报告结构**:

```markdown
# 安全审计报告

## 1. 概述
- 审计时间 / 项目 / 范围

## 2. 漏洞统计
按类别×严重度的统计表

## 3. CRITICAL 漏洞详情
每个 CRITICAL 的: 描述 / 漏洞原因 / 受影响接口 / 复现步骤 / 修复建议

## 4. HIGH 漏洞详情
(同上格式)

## 5. MEDIUM / LOW 摘要
(简要列表)

## 6. 修复优先级
P0-P3 优先级排序

## 7. 附录
审计方法 / 限制 / 产出文件索引
```

**每个漏洞必须包含**:
- 受影响接口表格 (方法 + 完整路径 + Handler + 影响类型)
- 漏洞原因 (代码层面解释)
- 修复建议 (含代码示例)

---

### 产出 ②: 受影响接口清单 (受影响接口清单.json)

**生成方式**: Python 脚本 — 从 findings 中提取所有 affectedRoutes，去重合并。

**格式**:

```json
{
  "affectedRoutes": [
    {
      "route": "POST /api/admin/{groupId}/user/{groupUserId}/delete",
      "method": "POST",
      "fullPath": "/api/admin/{groupId}/user/{groupUserId}/delete",
      "handler": "GroupController.delete()",
      "module": "admin",
      "findings": [
        {"id": "AUTHZ-001", "severity": "CRITICAL", "category": "authz", "impact": "direct"},
        {"id": "DESER-001", "severity": "CRITICAL", "category": "deser", "impact": "direct"}
      ]
    },
    {
      "route": "GET /api/admin/info",
      "method": "GET",
      "fullPath": "/api/admin/info",
      "handler": "AuthController.info()",
      "module": "admin",
      "findings": [
        {"id": "DESER-002", "severity": "HIGH", "category": "deser", "impact": "direct"}
      ]
    }
  ],
  "summary": {
    "totalAffectedRoutes": 25,
    "bySeverity": {"CRITICAL": 8, "HIGH": 12, "MEDIUM": 5},
    "byCategory": {"authz": 10, "deser": 6, "ssrf": 4, "sca": 3, "xss": 2}
  }
}
```

**每条接口记录包含**:
- `route`: 方法 + 完整路径
- `fullPath`: 完整路径 (basePath + relPath)
- `method`: HTTP 方法
- `handler`: Controller 类名
- `module`: 所属服务模块
- `findings`: 关联的漏洞列表 (ID + 严重度 + 类别 + 影响类型)

---

### 产出 ③: 漏洞接口请求报文 (漏洞接口请求报文.md)

**生成方式**: Python 脚本 `script/gen_vuln_requests.py`

```bash
python script/gen_vuln_requests.py
```

**查找逻辑**:
读取 `审计测试导出文件/受影响接口清单.json` → 在 `安全知识库/全量API接口清单.md` 中正则匹配对应接口 → 提取 ```http 代码块 → 按严重度分组输出

**格式** — 按漏洞严重度分组:

```markdown
# 漏洞接口请求报文

> 来源: 安全知识库/全量API接口清单.md
> 仅包含审计发现的漏洞接口

## 🔴 CRITICAL (8条)

### AUTHZ-001: roleId=1 硬编码绕过 — POST /api/admin/{groupId}/user/{groupUserId}/delete

```http
POST /api/admin/{groupId}/user/{groupUserId}/delete HTTP/1.1
Host: <host>:8091
Content-Type: application/json
Authorization: Bearer <token>
Content-Length: 16

{"id": 1001}
```

### DESER-001: AES密钥硬编码 — POST /api/admin/{groupId}/user/{groupUserId}/delete

(同上 — 同一接口受多个漏洞影响时列出漏洞ID但不重复报文)

---

## 🟠 HIGH (12条)
...
```

**去重规则**: 同一接口受多个漏洞影响时，报文只出现一次，标题列出所有关联漏洞 ID。

---

## Phase 3: 输出

### 最终目录

```
审计测试导出文件/
├── 综合审计报告.md           (综合审计报告)
├── 受影响接口清单.json        (受影响接口清单, JSON)
└── 漏洞接口请求报文.md        (漏洞接口请求报文, Burp HTTP 格式)
```

> 注意: 全量接口清单等由 `/audit-discover` 产出，位于 `安全知识库/`。各漏洞报告由 `/audit-scan` 产出，位于 `安全审计文件/`。

### 终端输出

```
✅ 导出完成

  综合审计报告:     审计测试导出文件/综合审计报告.md
  受影响接口清单:    审计测试导出文件/受影响接口清单.json
  漏洞接口请求报文:  审计测试导出文件/漏洞接口请求报文.md  (15条 Burp HTTP 请求)

  → 替换 <host> 和 <token> 后可复制到 Burp Repeater 使用
```

  → 替换 <host> 和 <token> 后可复制到 Burp Repeater 直接使用
```

## Phase 4: 产出质量检查

### 4.1 覆盖范围检查

| 检查项 | 方法 | 通过条件 |
|--------|------|----------|
| 受影响接口 | affected-routes.json 条目数 vs findings 总数 | > 0 |
| 报告完整性 | 综合审计报告是否包含所有 6 类漏洞 | 6/6 章节 |
| 请求报文 | vuln-requests.md 是否覆盖所有 affected routes | 100% |

### 4.2 完整性检查

| 检查项 | 方法 | 阈值 |
|--------|------|:---:|
| 漏报检查 | affected-routes.json 中的路由数 ≥ findings 中的受影响路由数 | ≥ 90% |
| 去重检查 | vuln-requests.md 中同一 fullPath+method 是否重复 | 0 重复 |

### 4.3 提取逻辑检查

| 检查项 | 异常信号 |
|--------|----------|
| **综合报告** | 修复优先级中缺失 P0/P1 项 |
| **接口 JSON** | 路由的 fullPath 不以 `/api/` 或服务前缀开头 |
| **请求报文** | `<host>` 或 `<token>` 未被替换说明/缺少 Content-Length |

### 4.4 用户确认

```
✅ 导出质量检查完成

   → 产出已写入 审计测试导出文件/
```

## Common Mistakes

| 错误 | 正确做法 |
|------|----------|
| findings/ 为空仍导出 | 先检查 findings 文件存在，空则提示 /audit-scan |
| api-inventory.md 不存在仍导出 | 提示先执行 /audit-discover 生成全量接口清单 |
| 导出全量接口 (非漏洞) | export 只导出有漏洞的接口，全量接口由 audit-discover 的 api-inventory.md 提供 |
| 受影响接口清单.json 不含漏洞关联 | 每条路由必须列出关联的 finding ID、严重度、影响类型 |
| 漏洞接口请求报文.md 重复输出同一接口 | 去重: 同一 fullPath+method 的报文只输出一次，标题合并所有关联漏洞 ID |
| 导出 Postman/Swagger/Burp包等格式 | 已废弃。仅导出上述三份文件 |
| 报告不按严重度分组 | 漏洞接口请求报文.md 必须按 CRITICAL → HIGH → MEDIUM 排序 |
