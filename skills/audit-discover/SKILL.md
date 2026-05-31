---
name: audit-discover
description: Use when the user invokes /audit-discover, or says "extract API list", "find all routes", "map permissions", "discover assets", "API inventory", "资产发现", "提取接口清单", "梳理权限", "数据库映射", "参数提取". Triggered after /audit-init when the knowledge graph is ready and user wants to enumerate all security-relevant assets.
---

# /audit-discover — 资产发现

## Overview

从知识图谱（`graph.json`）中提取四大类安全资产：API 接口清单、权限角色矩阵、API↔DB 表映射、请求参数值。通过 4 个并行子 Agent 各司其职，结果写入 `.claude/audit/assets/`，供后续审计使用。

## When to Use

**命令触发：**
- `/audit-discover`
- `/audit-discover --scope routes`（仅提取接口）

**自然语言触发：**
- "提取所有 API 接口" / "梳理权限关系" / "API 和数据库怎么对应的"
- "discover assets" / "extract API list" / "map permissions"
- "资产发现" / "接口清单" / "数据库映射"

**前置条件：** `.claude/audit/graph.json` 必须存在。若不存在，提示用户先执行 `/audit-init`。

**When NOT to use:**
- 图谱还不存在 → `/audit-init`
- 已有资产清单只需审计 → `/audit-scan`

## Execution Flow

```
/audit-discover [--scope <all|routes|permissions|db|params>]
    │
    ▼
┌─ Phase 0: 信息收集 ───────────────────────┐
│  • 检查 graph.json 是否存在               │
│  • 解析 --scope / --db-* 参数             │
│  • 缺口 → AskUserQuestion 批量提问        │
└────────────┬─────────────────────────────┘
             ▼
┌─ Phase 1: 读取图谱 + 裁剪上下文 ───────────┐
│  • Read graph.json                        │
│  • 按 4 个 Agent 职责裁剪子图              │
│  • 用 tree-sitter 按行号提取代码片段       │
└────────────┬─────────────────────────────┘
             ▼
┌─ Phase 2: 4 Agent 并行提取 ────────────────┐
│  Agent-1: 接口清单 (含服务前缀检测)          │
│           → routes.json                     │
│  Agent-2: 权限矩阵 → permissions.json       │
│  Agent-3: DB 映射  → db-mapping.json        │
│  Agent-4: 参数填充 → params.json             │
└────────────┬─────────────────────────────┘
             ▼
┌─ Phase 3: 聚合 + 输出 ─────────────────────┐
│  • 汇总 4 个 Agent 结果                    │
│  • 写入 assets/ 目录                       │
│  • 终端输出统计摘要                        │
└──────────────────────────────────────────┘
```

## Phase 0: 信息收集

### 0.1 前置检查

```
Read .claude/audit/graph.json
```

若不存在：

```
❌ 未找到 graph.json，请先执行:

   /audit-init --repo <项目路径>

   graph.json 是资产发现的数据基础。
```

### 0.2 解析已知信息

从用户命令中提取：
- `--scope <all|routes|permissions|db-mapping|params>`：资产提取范围

### 0.3 缺口提问

| 缺口 | 问题 | 选项 |
|------|------|------|
| 未指定 `--scope` | 资产提取范围？ | ① 全量提取 all (Recommended) ② 仅接口 routes ③ 仅权限 permissions ④ 仅 DB 映射 db-mapping ⑤ 仅参数填充 params |

**可选：数据库连接（用于参数值填充）**：

```
┌─────────────────────────────────────────┐
│ 数据库连接 (可选)                        │
│                                          │
│ 提供后可查询真实数据填充参数值。           │
│ 不提供则跳过 DB 查询，仅用静态+AI 生成。  │
│                                          │
│ Host: [____________] Port: [3306]        │
│ Name: [____________]                     │
│ User: [____________] Pass: [________]    │
│                                          │
│ ○ 跳过数据库查询 (静态+AI生成参数值)      │
└─────────────────────────────────────────┘
```

### 0.4 回显确认

```
✅ 配置确认:
   • 提取范围: 全量 (all)
   • 输出目录: .claude/audit/assets/
   • DB 查询: 跳过 (将使用静态+AI 生成参数值)
→ 确认执行?
```

## Phase 1: 读取图谱 + 裁剪上下文

### 1.1 读取 graph.json

```json
Read .claude/audit/graph.json
```

从中提取以下节点子集，按 Agent 职责裁剪：

| Agent | 需要的节点类型 | 需要的边类型 | 额外需要的文件 |
|-------|---------------|-------------|---------------|
| Agent-接口 | Route, Controller, Param, ResponseField | HANDLED_BY, CALLS (Route→Controller) | application.yml/properties, @RequestMapping 注解 |
| Agent-权限 | Route, Middleware, Permission, Role | GUARDED_BY, ASSIGNED_TO, CALLS | Shiro/Spring Security 配置 |
| Agent-DB映射 | DAO, DBTable, DBColumn, Service | ACCESSES, CALLS, HAS_COLUMN | MyBatis/JPA XML/注解 |
| Agent-参数值 | Route(含params), Param, Controller | HANDLED_BY | application.yml, DB 连接信息 |

### 1.2 提取代码片段

对每个 Agent 所需的节点，用 `scripts/code_trimmer.py` 按 `filePath` + 行号提取相关代码片段，注入到子 Agent 的 prompt 中：

```bash
python scripts/code_trimmer.py \
  --graph .claude/audit/graph.json \
  --nodes "Route,Controller" \
  --repo <project_path> \
  --output .claude/audit/assets/_context_routes.json
```

> 每个子 Agent 收到的上下文控制在 2-3 万字符以内，超出部分截断并标注。

## Phase 2: 4 Agent 并行提取

使用 `Agent` 工具同时启动 4 个子 Agent。每个 Agent 的职责、输入、产出如下：

### Agent-1: 接口清单提取

```
Agent 名称: audit-discover-routes

输入:
  • graph.json 中所有 Route 节点及其关联的 Controller/Param/ResponseField
  • 项目配置文件 (application.yml/properties, package.json, nginx.conf 等)
  • tree-sitter 提取的 Controller 类和方法签名代码片段

任务:
  0. ⭐ 提取服务前缀 (context-path / basePath) — 必须先完成:
     来源优先级:
     a. application.yml/properties:
        server.servlet.context-path: /myapp
        server.contextPath: /api/v1
     b. Controller 类级别 @RequestMapping:
        @RestController
        @RequestMapping("/admin")       ← 类级前缀
        public class UserController {   ← 方法级路径拼接
            @GetMapping("/list")        → 完整: /admin/list
        }
     c. Express/Node.js:
        app.use('/api/v2', userRouter)
        router.use('/admin', adminRouter)
     d. API 网关配置 (nginx/Spring Cloud Gateway):
        location /api/device { proxy_pass ... }
     e. application.yml 多服务配置:
        spring.cloud.gateway.routes[0].predicates=Path=/myapp/**
     f. package.json proxy 字段 (前端开发代理)

     若存在多个子项目 (monorepo)，每个子项目独立提取前缀。

  1. 整理每条路由的完整信息:
     • basePath (服务前缀，如 /myapp)
     • relPath (相对路径，Controller 方法上的路径，如 /user/{id})
     • fullPath (完整路径 = basePath + relPath，如 /myapp/user/{id})
     • method (GET/POST/PUT/DELETE/PATCH)
     • handler (Controller 类名 + 方法名)
     • auth (认证方式: JWT/Session/Shiro/None，从 Middleware 边推断)
     • params (请求参数: 名称/类型/位置/是否必填/约束/示例值)
     • response (响应字段: 名称/类型)
     • middlewares (中间件链)
     • createdAt (首次提取时间，ISO 8601)
     • lastModified (最后修改时间，首次提取时 = createdAt)

  2. 参数示例值先留空或填静态默认值，由 Phase 3 合并 Agent-4 结果回填

  3. 按服务前缀分组输出，标注前缀来源

产出文件: .claude/audit/assets/routes.json

格式:
{
  "services": [
    {
      "name": "myapp-api",
      "basePath": "/myapp",
      "source": "application.yml: server.servlet.context-path",
      "port": 8080,
      "routes": [
        {
          "fullPath": "/myapp/api/user/{id}",
          "relPath": "/api/user/{id}",
          "method": "GET",
          "handler": "UserController.getById",
          "classMapping": "/api/user",
          "methodMapping": "/{id}",
          "auth": "ShiroAuth",
          "middlewares": ["AuthInterceptor", "LogInterceptor"],
          "params": [
            { "name": "id", "type": "Long", "in": "path", "required": true, "constraints": ["@NotNull"], "sampleValue": null }
          ],
          "response": [
            { "name": "code", "type": "Integer" },
            { "name": "data", "type": "UserVO", "children": [...] }
          ],
          "module": "user",
          "createdAt": "2026-05-31T10:30:00Z",
          "lastModified": "2026-05-31T10:30:00Z"
        }
      ]
    },
    {
      "name": "myapp-admin",
      "basePath": "/admin",
      "source": "AdminController @RequestMapping(\"/admin\")",
      "port": 8080,
      "routes": [...]
    }
  ],
  "totalRoutes": 156,
  "totalServices": 3,
  "authRate": 0.82,
  "prefixDetection": {
    "detected": true,
    "sources": ["application.yml", "AdminController class-level annotation"],
    "warnings": ["⚠️ 未检测到 application.yml，请确认服务前缀是否正确"]
  }
}
```

### Agent-2: 权限角色矩阵

```
Agent 名称: audit-discover-permissions

输入:
  • graph.json 中所有 Permission/Role/Middleware 节点
  • Route 节点及其 GUARDED_BY 边
  • 权限注解代码片段

任务:
  1. 建立 Permission → Role 的绑定关系
  2. 建立 Role → Route 的访问控制矩阵
  3. 标注权限类型: 注解式(@RequiresPermissions) / 过滤器式(ShiroFilter) / 硬编码

产出文件: .claude/audit/assets/permissions.json

格式:
{
  "permissions": [
    {
      "id": "perm_1",
      "name": "user:read",
      "annotation": "@RequiresPermissions(\"user:read\")",
      "type": "annotation",
      "filePath": "com/xxx/controller/UserController.java"
    }
  ],
  "roles": [
    {
      "id": "role_1",
      "name": "admin",
      "permissions": ["user:read", "user:write", "device:upload"],
      "routeAccess": ["GET /api/user/*", "POST /api/device/*"]
    }
  ],
  "matrix": {
    "GET /api/user/list": ["user:read"],
    "POST /api/device/upload": ["device:upload"],
    "GET /api/health": []
  },
  "unprotectedRoutes": ["GET /api/health", "GET /api/public/news"]
}
```

### Agent-3: API↔DB 表映射

```
Agent 名称: audit-discover-db-mapping

输入:
  • graph.json 中所有 DAO/DBTable/DBColumn 节点
  • CALLS 边 (Controller→Service→DAO) 和 ACCESSES 边 (DAO→DBTable)
  • DAO 方法中的 SQL 代码片段

任务:
  1. 追踪每个 API → Controller → Service → DAO → DBTable 的调用链
  2. 标注每条链上的数据库操作类型 (SELECT/INSERT/UPDATE/DELETE)
  3. 列出每张表的字段及敏感标记 (PII/密码/Token)

产出文件: .claude/audit/assets/db-mapping.json

格式:
{
  "mappings": [
    {
      "route": "GET /api/user/{id}",
      "chain": ["UserController.getById", "UserService.getUser", "UserDAO.selectById"],
      "operations": ["SELECT"],
      "tables": [
        {
          "name": "user_table",
          "columns": ["id", "name", "email", "phone", "password_hash"],
          "sensitiveColumns": ["phone", "password_hash"]
        }
      ]
    }
  ],
  "tables": [
    {
      "name": "user_table",
      "columns": [
        { "name": "id", "type": "BIGINT", "nullable": false, "sensitive": false },
        { "name": "phone", "type": "VARCHAR(20)", "nullable": true, "sensitive": true, "reason": "PII" },
        { "name": "password_hash", "type": "VARCHAR(128)", "nullable": false, "sensitive": true, "reason": "credential" }
      ]
    }
  ],
  "totalTables": 42,
  "totalSensitiveColumns": 15
}
```

### Agent-4: 参数值填充

```
Agent 名称: audit-discover-params

输入:
  • graph.json 中所有 Route 节点的 params 属性 (参数名称/类型/位置/约束)
  • tree-sitter 提取的 Controller 方法签名和 DefaultValue 注解
  • DB 连接信息 (如有，Phase 0 交互获取)
  • 项目配置文件 (application.yml/properties)

四级取值策略 (按优先级):
  1. 静态提取: 从代码中直接提取 @DefaultValue、常量赋值
  2. 配置提取: 从 application.yml/properties 提取配置默认值
  3. DB 查询:  若有 DB 连接，SELECT 真实数据的前 3 行作为示例
  4. AI 生成:  根据参数名+类型推断合理示例值

任务:
  遍历 graph.json 中所有 Route 节点，为每个参数填充 sampleValue

  例: GET /api/user/{id} 的 @PathVariable Long id
    → 静态: 无默认值
    → 配置: 无
    → DB: SELECT id FROM user_table LIMIT 3 → [1001, 1002, 1003]
    → 填入: "1001" (取第一个)

产出: .claude/audit/assets/params.json (参数值索引)
      可独立运行，不依赖 Agent-1 的输出

params.json 格式:
{
  "params": [
    {
      "route": "GET /api/user/{id}",
      "param": "id",
      "type": "Long",
      "in": "path",
      "sampleValues": ["1001", "1002", "1003"],
      "source": "db_query",
      "nullable": false
    }
  ],
  "fillRate": 0.87,
  "fillBreakdown": {
    "static": 0.30,
    "config": 0.15,
    "db_query": 0.22,
    "ai_generated": 0.20,
    "unfilled": 0.13
  }
}
```

## Phase 3: 聚合 + 输出

### 3.1 等待 4 个 Agent 完成

收集所有 Agent 的产出文件，检查是否有失败：
- 某 Agent 失败 → 记录原因，其他 Agent 结果仍写入
- 全部成功 → 完整聚合

### 3.2 合并参数值

Agent-1 的 `routes.json` 和 Agent-4 的 `params.json` 均独立产出。聚合时用 `params.json` 中的 `sampleValues` 回填 `routes.json` 中各参数的 `sampleValue` 字段：

```
routes.json:  param.sampleValue = params.json[route][param].sampleValues[0]
```

合并后的 `routes.json` 同时包含接口骨架和参数真实值。

### 3.3 写入 assets/ 目录

终产物：

```
.claude/audit/assets/
├── routes.json          # 接口清单 (含服务前缀 basePath + 完整 fullPath + 参数值)
├── permissions.json     # 权限角色矩阵
├── db-mapping.json      # API↔DB 表映射 (按服务分组的调用链)
└── params.json          # 参数值索引
```

### 3.3 终端输出统计

```
✅ 资产发现完成

────────────────────────────────────────────
  📡 接口
────────────────────────────────────────────
  服务数:       3
  ├─ myapp-api     (basePath: /myapp,  source: application.yml)
  ├─ myapp-admin   (basePath: /admin, source: @RequestMapping)
  └─ myapp-public  (basePath: /,      source: none)
  总接口数:     156
  需认证:       128 (82%)
  公开:         28 (18%)
  参数填充率:   87% (静态30% + 配置15% + DB22% + AI20%)

────────────────────────────────────────────
  🔐 权限
────────────────────────────────────────────
  权限定义:     38
  角色:         6
  未保护接口:    2 (GET /api/health, GET /api/public/news)

────────────────────────────────────────────
  🗄️ 数据库
────────────────────────────────────────────
  数据库表:     42
  敏感字段:     15 (PII 8 + 凭证 7)
  API↔DB 映射:  156 条调用链

────────────────────────────────────────────
  📁 产出文件
────────────────────────────────────────────
  .claude/audit/assets/routes.json        (~450 KB)
  .claude/audit/assets/permissions.json   (~120 KB)
  .claude/audit/assets/db-mapping.json    (~280 KB)
  .claude/audit/assets/params.json        (~180 KB)

  → 下一步: /audit-scan 执行安全审计
```

## Common Mistakes

| 错误 | 正确做法 |
|------|----------|
| graph.json 不存在时强行启动 | 必须提示先执行 /audit-init |
| 子 Agent prompt 中包含整个 graph.json | 必须按 Agent 职责裁剪上下文，每个 Agent 只收相关节点子集 |
| 4 个 Agent 串行执行 | 4 个 Agent 均从 graph.json 独立读取，完全并行启动 |
| DB 连接信息硬编码 | 必须通过 Phase 0 交互获取，不假设 |
| Agent-4 等待 Agent-1 完成 | Agent-4 直接从 graph.json 提取参数，不需要 routes.json，可并行 |
| 参数填充 100% 依赖 AI 生成 | 严格按四级策略：静态→配置→DB→AI，标注每类占比 |
| 忽略子 Agent 失败 | 某 Agent 失败不应阻止其他 Agent 结果写入 |
| Phase 3 忘记合并 Agent-1 和 Agent-4 | routes.json 的 param.sampleValue 需用 params.json 的结果回填 |
