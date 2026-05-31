---
name: audit-export
description: Use when the user invokes /audit-export, or says "export audit results", "generate report", "导出审计结果", "生成报告", "export to Burp", "export Postman collection", "generate OpenAPI spec", "导出 Burp", "导出 Postman", "生成 Swagger", "权限矩阵报告", "SCA 报告", "综合审计报告". Triggered after /audit-scan to convert findings into various deliverable formats.
---

# /audit-export — 结果导出

## Overview

读取审计全流程产出（graph.json + assets/ + findings/ + coverage.json），按用户选择的格式导出：Burp Suite 可导入包、Postman Collection、OpenAPI 3.0 规范、权限矩阵 HTML、SCA 报告、综合审计报告。

## When to Use

**命令触发：**
- `/audit-export` — 导出全部 6 种格式
- `/audit-export --format burp,postman` — 仅指定格式
- `/audit-export --format report --output ./reports/` — 自定义输出目录

**自然语言触发：**
- "导出审计结果" / "生成报告" / "导出 Burp Suite"
- "export audit results" / "generate report" / "export to Postman"
- "生成 Swagger 文档" / "SCA 报告" / "综合审计报告" / "权限矩阵"
- "导出渗透测试包" / "generate Burp issues"

**前置条件：** `.claude/audit/findings/` 目录必须存在（至少有一个 findings 文件）。

**When NOT to use:**
- 审计尚未执行 → `/audit-scan`
- 图谱未初始化 → `/audit-init`

## Execution Flow

```
/audit-export [--format <formats>] [--output <dir>]
    │
    ▼
┌─ Phase 0: 信息收集 ───────────────────────┐
│  • 检查 findings/ 是否存在                │
│  • 解析 --format / --output               │
│  • 缺口 → AskUserQuestion                │
└────────────┬─────────────────────────────┘
             ▼
┌─ Phase 1: 读取全部输入 ───────────────────┐
│  • graph.json + assets/ + findings/       │
│  • coverage.json                          │
└────────────┬─────────────────────────────┘
             ▼
┌─ Phase 2: 并行格式转换 ────────────────────┐
│  按 --format 启动对应 Agent/脚本           │
│  Burp / Postman / Swagger / Matrix /       │
│  SCA Report / Audit Report                │
└────────────┬─────────────────────────────┘
             ▼
┌─ Phase 3: 输出 ────────────────────────────┐
│  写入 output/ 目录                        │
│  终端输出文件清单                          │
└──────────────────────────────────────────┘
```

## Phase 0: 信息收集

### 0.1 前置检查

```
Read .claude/audit/findings/  → 目录为空或不存在 → 提示先执行 /audit-scan
```

### 0.2 解析已知信息

- `--format <burp|postman|swagger|matrix|sca-report|audit-report>`：导出格式，默认 all
- `--output <dir>`：输出目录，默认 `.claude/audit/output/`

### 0.3 缺口提问

| 缺口 | 问题 | 选项 |
|------|------|------|
| 未指定 --format | 导出格式？ | ① 全部6种 all (Recommended) ② Burp Suite ③ Postman ④ Swagger/OpenAPI ⑤ 权限矩阵HTML ⑥ SCA报告 ⑦ 综合审计报告 **(多选)** |
| 未指定 --output | 输出目录？ | ① .claude/audit/output/ (Recommended) ② 自定义路径 |

### 0.4 回显确认

```
✅ 导出配置确认:
   • 导出格式: Burp Suite + Postman + Swagger + 权限矩阵 + SCA报告 + 综合报告
   • 输出目录: .claude/audit/output/
   • 数据来源: 156 条路由, 45 个漏洞, 6 类审计
→ 确认执行?
```

## Phase 1: 读取全部输入

```bash
# 读取所有审计数据
Read .claude/audit/graph.json
Read .claude/audit/assets/routes.json
Read .claude/audit/assets/permissions.json
Read .claude/audit/assets/db-mapping.json
Read .claude/audit/assets/params.json
Read .claude/audit/findings/sca.json
Read .claude/audit/findings/sqli.json
Read .claude/audit/findings/xss.json
Read .claude/audit/findings/deser.json
Read .claude/audit/findings/ssrf.json
Read .claude/audit/findings/authz.json
Read .claude/audit/coverage.json
```

## Phase 2: 并行格式转换

按用户选择的格式，**并行启动对应的 Agent 或 Bash 脚本**。

### 格式 → 转换方式映射

| 格式 | 转换方式 | 说明 |
|------|:--------:|------|
| Burp Suite | Python 脚本 + Agent | 站点地图+请求报文由脚本生成，Issues 描述由 Agent 编写 |
| Postman | Python 脚本 | Collection JSON 纯结构转换，脚本直接生成 |
| Swagger | Python 脚本 | OpenAPI 3.0 纯结构转换，脚本直接生成 |
| 权限矩阵 | Agent | HTML 表格 + 交互式筛选，Agent 编写 |
| SCA 报告 | Agent | Markdown 报告，Agent 编写 |
| 综合报告 | Agent | Markdown 报告，Agent 编写 |

> Python 脚本直接通过 Bash 执行，不消耗 Token。Agent 仅用于需要文字描述的报告生成。

---

### 格式 1: Burp Suite 可导入包

```
生成方式: Python 脚本 (站点地图+请求) + Agent (Issues 描述)

产出目录: .claude/audit/output/burp/
  ├── sitemap.json             # 站点地图 (可直接 Import)
  ├── requests/                 # 每个接口一个 .req 文件
  │   ├── GET_myapp_api_user_list.req
  │   ├── POST_myapp_api_device_import.req
  │   └── ...
  ├── payloads/                 # Payload 字典 (按漏洞类型)
  │   ├── sqli_payloads.txt     # SQL 注入 Payload 列表
  │   ├── xss_payloads.txt      # XSS Payload 列表
  │   └── ssrf_payloads.txt     # SSRF Payload 列表
  └── issues.xml               # Burp Issues (可导入 Scanner Results)
```

**issues.xml 内容**（Agent 生成）：

每个 finding 映射为一个 Burp Issue：
```xml
<issue>
  <type>SQL Injection</type>
  <name>ORDER BY 注入 - GET /myapp/api/user/list</name>
  <severity>High</severity>
  <confidence>Certain</confidence>
  <host>http://<host></host>
  <path>/myapp/api/user/list</path>
  <request><![CDATA[GET /myapp/api/user/list?sortColumn=id HTTP/1.1...]]></request>
  <remediation>将 sortColumn 改为白名单校验...</remediation>
</issue>
```

**Bash 命令**（站点地图 + 请求报文生成）：
```bash
python scripts/export_burp.py \
  --routes .claude/audit/assets/routes.json \
  --params .claude/audit/assets/params.json \
  --findings .claude/audit/findings/ \
  --output .claude/audit/output/burp/
```

---

### 格式 2: Postman Collection

```
生成方式: Python 脚本 (纯结构转换，Token=0)

产出文件: .claude/audit/output/postman.json
```

**Collection 结构**：

```json
{
  "info": {
    "name": "myapp API Security Audit",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "variable": [
    { "key": "baseUrl", "value": "http://<host>" },
    { "key": "token", "value": "<your_token>" }
  ],
  "item": [
    {
      "name": "user",
      "item": [
        {
          "name": "GET 用户列表 (SQL注入风险: ORDER BY)",
          "request": {
            "method": "GET",
            "url": { "raw": "{{baseUrl}}/myapp/api/user/list?sortColumn=id&page=1", ... },
            "header": [{ "key": "Authorization", "value": "Bearer {{token}}" }]
          }
        },
        ...
      ]
    }
  ],
  "event": [
    {
      "listen": "prerequest",
      "script": {
        "exec": [
          "// 自动设置认证 Token",
          "pm.request.headers.add({ key: 'Authorization', value: 'Bearer ' + pm.variables.get('token') })"
        ]
      }
    }
  ]
}
```

**按服务分组**，**漏洞标记**（高风险接口用 🚨 标注），**参数已预填 sampleValue**。

**Bash 命令**：
```bash
python scripts/export_postman.py \
  --routes .claude/audit/assets/routes.json \
  --params .claude/audit/assets/params.json \
  --findings .claude/audit/findings/ \
  --output .claude/audit/output/postman.json
```

---

### 格式 3: Swagger / OpenAPI 3.0

```
生成方式: Python 脚本 (纯结构转换，Token=0)

产出文件: .claude/audit/output/openapi.yaml
```

**OpenAPI 3.0 结构**：

```yaml
openapi: 3.0.3
info:
  title: myapp API
  version: "1.0"
  description: "自动生成 (审计时间: 2026-05-31)"
servers:
  - url: http://<host>/myapp
paths:
  /api/user/list:
    get:
      summary: 用户列表
      operationId: UserController.list
      parameters:
        - name: sortColumn
          in: query
          schema: { type: string }
          example: "id"
        - name: page
          in: query
          schema: { type: integer }
          example: 1
      responses:
        '200':
          description: OK
          content: { application/json: { schema: { $ref: '#/components/schemas/UserListResponse' } } }
      security: [{ ShiroAuth: [] }]
components:
  schemas:
    UserListResponse:
      type: object
      properties:
        code: { type: integer }
        data: { $ref: '#/components/schemas/UserVO' }
  securitySchemes:
    ShiroAuth:
      type: apiKey
      in: header
      name: Authorization
```

**Bash 命令**：
```bash
python scripts/export_openapi.py \
  --routes .claude/audit/assets/routes.json \
  --output .claude/audit/output/openapi.yaml
```

---

### 格式 4: 权限矩阵 HTML

```
生成方式: Agent (HTML 模板渲染，Token ~3000)

产出文件: .claude/audit/output/matrix.html
```

**HTML 内容**（Agent 生成）：

- 横轴：角色 (admin / operator / user / anonymous)
- 纵轴：接口（按模块分组，带 fullPath）
- 单元格：权限标记（✅允许 / ❌禁止 / ⚠️缺失 / 🔴漏洞）
- 交互：按角色/模块筛选、点击接口展开详情（漏洞描述+复测命令）
- 颜色：绿色=安全 / 红色=越权漏洞 / 黄色=未审计 / 灰色=不适用

```
┌──────────────────────────────────────────────────────────────┐
│                         权限访问矩阵                           │
├────────────────────────┬─────────┬──────────┬───────┬─────────┤
│ 接口                    │ admin   │ operator │ user  │ anon    │
├────────────────────────┼─────────┼──────────┼───────┼─────────┤
│ GET  /myapp/api/user/*  │ ✅      │ ✅       │ ✅    │ ❌      │
│ POST /myapp/api/user/*  │ ✅      │ ❌       │ ❌    │ ❌      │
│ POST /myapp/admin/conf  │ ✅      │ 🔴越权   │ 🔴越权│ ❌      │
│ GET  /myapp/api/health  │ ✅      │ ✅       │ ✅    │ ✅      │
└────────────────────────┴─────────┴──────────┴───────┴─────────┘
```

---

### 格式 5: SCA 组件漏洞报告

```
生成方式: Agent (Markdown 报告，Token ~3000)

产出文件: .claude/audit/output/sca-report.md
```

**报告结构**（Agent 编写）：

```markdown
# SCA 组件漏洞分析报告

## 概览
- 扫描依赖: 87
- 漏洞依赖: 5
- CVE 总数: 12 (可达 8, 不可达 4)
- 按严重度: CRITICAL 3 / HIGH 5 / MEDIUM 4

## CRITICAL 漏洞

### CVE-2024-22262 (CVSS 8.1) — spring-web 5.3.30
- **受影响接口**: GET /myapp/api/redirect
- **调用链**: RedirectController.redirect() → UriComponentsBuilder.fromUriString()
- **可达性**: ✅ 可达 (用户输入 URL 参数传入受影响方法)
- **修复**: 升级 spring-web 至 5.3.32+
- **复测命令**: `curl -X GET 'http://<host>/myapp/api/redirect?url=...' -H 'Authorization: Bearer <token>'`

### CVE-2024-XXXXX (CVSS 9.8) — fastjson 1.2.68
- **受影响接口**: POST /myapp/api/device/import
- **调用链**: DeviceController.importData() → JSON.parseObject(..., Feature.SupportAutoType)
- **可达性**: ✅ 可达 (请求体直接传入 Fastjson)
- **修复**: 升级 Fastjson 至 1.2.83+ 或关闭 autoType
- **复测命令**: `curl -X POST 'http://<host>/myapp/api/device/import' -d '{"@type":"..."}'`

## MEDIUM 漏洞
...（不可达漏洞列表，建议持续监控）

## 修复优先级建议
1. [CRITICAL] Fastjson 反序列化 — 1 个接口受影响，直接 RCE
2. [CRITICAL] spring-web CVE-2024-22262 — 1 个接口受影响，SSRF
3. [HIGH] ...
```

---

### 格式 6: 综合审计报告

```
生成方式: Agent (Markdown 报告，Token ~8000)

产出文件: .claude/audit/output/audit-report.md
```

**报告结构**（Agent 编写）：

```markdown
# 安全审计报告

## 1. 概述
- 审计时间: 2026-05-31
- 项目: myapp + myapp-web
- 审计范围: 156 条路由, 42 张表, 87 个依赖

## 2. 漏洞统计
| 类型 | CRITICAL | HIGH | MEDIUM | LOW | 合计 |
|------|:---:|:---:|:---:|:---:|:---:|
| SCA | 3 | 5 | 4 | 0 | 12 |
| SQL注入 | 3 | 3 | 2 | 0 | 8 |
| XSS | 0 | 4 | 7 | 0 | 11 |
| 反序列化 | 2 | 1 | 0 | 0 | 3 |
| SSRF/命令注入 | 1 | 3 | 2 | 0 | 6 |
| 越权 | 3 | 8 | 4 | 0 | 15 |
| **合计** | **12** | **24** | **19** | **0** | **55** |

## 3. 资产概况
- 服务: 3 (myapp-api / myapp-admin / myapp-public)
- 认证覆盖率: 82%
- 未保护敏感接口: 2

## 4. CRITICAL 漏洞详情
[每个 CRITICAL finding 的完整描述 + affectedRoutes + retestCommand]

## 5. 越权风险
[权限矩阵摘要 + IDOR/垂直/未授权 分布]

## 6. 覆盖率
[coverage.json 可视化]

## 7. 修复优先级
[按风险排序的修复计划，含复测命令]

## 8. 附录
- 审计方法: GitNexus 图谱 + tree-sitter 词法补充
- 审计限制: Token 预算 20 万, 未覆盖 6 条 (受预算限制)
```

---

## Phase 3: 输出

### 3.1 写入文件

所有格式转换完成后，文件写入 `.claude/audit/output/`：

```
.claude/audit/output/
├── burp/
│   ├── sitemap.json
│   ├── requests/          # 每个接口一个 .req
│   ├── payloads/           # Payload 字典
│   └── issues.xml          # Burp Issues
├── postman.json            # Postman Collection
├── openapi.yaml            # Swagger/OpenAPI 3.0
├── matrix.html             # 权限矩阵 (交互式)
├── sca-report.md           # SCA 报告
└── audit-report.md         # 综合审计报告
```

### 3.2 终端输出

```
✅ 导出完成

────────────────────────────────────────────
  📁 产出文件
────────────────────────────────────────────
  .claude/audit/output/burp/           (~2.8 MB)
    ├── sitemap.json                   (156 条路由)
    ├── requests/156.req               
    ├── payloads/sqli|xss|ssrf.txt     
    └── issues.xml                     (45 个 Issue)

  .claude/audit/output/postman.json    (~350 KB)
    └── 3 个 Folder, 156 条 Request, 变量已配置

  .claude/audit/output/openapi.yaml    (~280 KB)
    └── 156 条 Path, schema 自动推导

  .claude/audit/output/matrix.html     (~120 KB)
    └── 4 角色 × 156 接口, 交互式筛选

  .claude/audit/output/sca-report.md   (~45 KB)
    └── 12 个 CVE, 8 个可达

  .claude/audit/output/audit-report.md (~180 KB)
    └── 7 章节, 55 个漏洞完整报告

────────────────────────────────────────────
  💰 Token 消耗: 14,200 / 200,000 (7%)
────────────────────────────────────────────
```

## Common Mistakes

| 错误 | 正确做法 |
|------|----------|
| findings/ 为空仍导出 | 先检查 findings 文件存在，空则提示 /audit-scan |
| 所有格式都用 Agent 生成 | Postman/Swagger/Burp 站点地图用 Python 脚本，零 Token |
| Postman 请求不带参数示例值 | 从 params.json 读取 sampleValue 预填到 Postman Request |
| Swagger 缺少 security 定义 | 从 routes.json 的 auth 字段生成 securitySchemes |
| Burp Issues 不含复测 Payload | 从 findings 的 affectedRoutes.params 提取 sampleValue 构造请求 |
| 综合报告只列漏洞不给修复优先级 | 必须按风险排序 + 标注 affectedRoutes 数量 + 复测命令 |
| 权限矩阵不标注越权漏洞 | 和 findings/authz.json 交叉对比，红色标注受影响的单元格 |