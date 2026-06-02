---
name: audit-discover
description: Use when the user invokes /audit-discover, or says "extract API list", "find all routes", "map permissions", "discover assets", "API inventory", "资产发现", "提取接口清单", "梳理权限", "数据库映射", "参数提取". Triggered after /audit-init when the knowledge graph is ready and user wants to enumerate all security-relevant assets.
---

# /audit-discover — 资产发现

## Overview

从知识图谱（`知识图谱.json`）中提取四大类安全资产：API 接口清单、权限角色矩阵、API↔DB 表映射、请求参数值。通过 4 个并行子 Agent 各司其职，结果写入 `安全知识库/`，供后续审计使用。

## When to Use

**命令触发：**
- `/audit-discover`
- `/audit-discover --scope routes`（仅提取接口）

**自然语言触发：**
- "提取所有 API 接口" / "梳理权限关系" / "API 和数据库怎么对应的"
- "discover assets" / "extract API list" / "map permissions"
- "资产发现" / "接口清单" / "数据库映射"

**前置条件：** `知识图谱.json` 必须存在。若不存在，提示用户先执行 `/audit-init`。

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
┌─ Phase 2: 3 Agent 并行提取 ────────────────┐
│  Agent-1: 接口清单 + 服务前缀               │
│           → routes.json                     │
│  Agent-2: 权限矩阵 → permissions.json       │
│  Agent-3: DB 映射  → db-mapping.json        │
└────────────┬─────────────────────────────┘
             ▼
┌─ Phase 3: 聚合 assets/ ───────────────────┐
│  • 汇总 3 个 Agent 结果                    │
│  • 写入 assets/ 目录                       │
│  • 终端输出统计摘要                        │
└────────────┬─────────────────────────────┘
             ▼
┌─ Phase 4: 生成全量 API 接口清单 (.md) ────┐
│  • AskUserQuestion: 是否有DB连接信息?       │
│  • 有DB → 连接查询真实样例值                │
│  • 无DB/不可达 → 字段类型+命名智能造数       │
│  • 检测 basePath, 拼完整路径               │
│  • 按服务分组，生成 Burp HTTP 请求报文      │
│  → 写入 安全知识库/全量API接口清单.md            │
└────────────┬─────────────────────────────┘
             ▼
┌─ Phase 5: 提取数据库连接信息 ──────────────┐
│  • 扫描 application-*.yml / properties     │
│  • 提取 JDBC URL / 用户名 / 密码           │
│  • 提取 Redis / Mail / OSS / SMS 配置      │
│  • 标注 Jasypt 加密主密钥                  │
│  → 写入 安全知识库/数据库连接信息.md            │
└────────────┬─────────────────────────────┘
             ▼
┌─ Phase 6: 生成权限矩阵 (.html) ───────────┐
│  • 读取 permissions.json + routes.json    │
│  • 构建 角色 × 接口 访问控制矩阵           │
│  • 标注越权漏洞 (来自 Phase 2 安全分析)    │
│  • 交互式 HTML (按角色/模块筛选)           │
│  → 写入 安全知识库/权限访问矩阵.html                │
└────────────┬─────────────────────────────┘
             ▼
┌─ Phase 7: SCA 组件扫描 + 组件清单 ────────┐
│  • 解析 pom.xml / package.json 提取依赖    │
│  • 列出所有第三方组件: groupId:artifactId  │
│  • 标注版本号 / 作用域                     │
│  • 按组件类型分组 (framework/middleware)   │
│  → 写入 安全知识库/SCA组件清单.md          │
└──────────────────────────────────────────┘
```

## Phase 0: 信息收集

### 0.1 前置检查

```
Read 知识图谱.json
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
| 未指定 `--scope` | 资产提取范围？ | ① 全量提取 all (Recommended) ② 仅接口 routes ③ 仅权限 permissions ④ 仅 DB 映射 db-mapping |

### 0.4 回显确认

## Phase 1: 读取图谱 + 裁剪上下文

### 1.1 读取 graph.json

```json
Read 知识图谱.json
```

从中提取以下节点子集，按 Agent 职责裁剪：

| Agent | 需要的节点类型 | 需要的边类型 | 额外需要的文件 |
|-------|---------------|-------------|---------------|
| Agent-接口 | Route, Controller, Param, ResponseField | HANDLED_BY, CALLS (Route→Controller) | application.yml/properties, @RequestMapping 注解 |
| Agent-权限 | Route, Middleware, Permission, Role | GUARDED_BY, ASSIGNED_TO, CALLS | Shiro/Spring Security 配置 |
| Agent-DB映射 | DAO, DBTable, DBColumn, Service | ACCESSES, CALLS, HAS_COLUMN | MyBatis/JPA XML/注解 |

### 1.2 提取代码片段

对每个 Agent 所需的节点，用 `scripts/code_trimmer.py` 按 `filePath` + 行号提取相关代码片段，注入到子 Agent 的 prompt 中：

```bash
python scripts/code_trimmer.py \
  --graph 知识图谱.json \
  --nodes "Route,Controller" \
  --repo <project_path> \
  --output 安全知识库/_context_routes.json
```

> 每个子 Agent 收到的上下文控制在 2-3 万字符以内，超出部分截断并标注。

## Phase 2: 3 Agent 并行提取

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

  2. 参数示例值在 Phase 4 中通过 DB 查询或智能造数直接填入请求体

  3. 按服务前缀分组输出，标注前缀来源

产出文件: 安全知识库/接口清单.json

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

产出文件: 安全知识库/权限矩阵.json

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

产出文件: 安全知识库/数据库映射.json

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

## Phase 3: 聚合 + 输出

### 3.1 等待 3 个 Agent 完成

收集所有 Agent 的产出文件，检查是否有失败：
- 某 Agent 失败 → 记录原因，其他 Agent 结果仍写入
- 全部成功 → 完整聚合

### 3.2 写入 assets/ 目录

终产物：

```
安全知识库/
├── routes.json          # 接口清单 (含服务前缀 basePath + 完整 fullPath)
├── permissions.json     # 权限角色矩阵
└── db-mapping.json      # API↔DB 表映射 (按服务分组的调用链)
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
  安全知识库/接口清单.json        (~450 KB)
  安全知识库/权限矩阵.json   (~120 KB)
  安全知识库/数据库映射.json    (~280 KB)
  安全知识库/全量API接口清单.md     (~680 KB)
  安全知识库/数据库连接信息.md     (~6 KB)
  安全知识库/权限访问矩阵.html          (~8 KB)
  安全知识库/SCA组件清单.md   (~22 KB)

  → 下一步: /audit-scan 执行安全审计
```

## Phase 4: 生成全量 API 接口清单

> **目标**: 生成可直接复制到 Burp Repeater 使用的 HTTP 请求报文合集，按服务模块分组，含完整路径和请求体样例。

### 4.1 读取输入

```bash
python scripts/gen_api_inventory.py
```

或等效 Bash 命令直接处理 `routes.json` + `知识图谱.json`。

### 4.2 参数样例值获取

**开始生成前，必须先询问用户数据库连接信息**:

```
AskUserQuestion:
  是否有数据库连接信息，用于提取真实样例值?
  ○ 是，提供连接信息 (Host/Port/DB/User/Pass)
  ○ 否，使用智能造数 (根据字段类型和命名规则生成)
```

**两级策略**:

| 优先级 | 来源 | 触发条件 | 说明 |
|:---:|------|----------|------|
| 1 | **DB 查询** | 用户提供连接信息且数据库可达 | `SELECT * FROM <table> LIMIT 3` 提取真实值 |
| 2 | **智能造数** | 无 DB 或不可达 | 根据字段名+类型生成: `enterpriseId`→1001, `phone`→13800138001, `date`→2026-06-01 |

> 不再生成独立的 `params.json` 文件。参数样例值直接写入 `api-inventory.md` 的请求体 JSON 中。

### 4.1.5 业务名称推断

每条接口必须包含中文业务名称。按两级策略推断：

| 优先级 | 来源 | 方法 |
|:---:|------|------|
| 1 | **前端业务映射** | 扫描前端项目 `src/apis/` 和 `src/service/`，提取 API 调用路径与文件名的对应关系，生成 `前端业务映射.json`。例如 `activityController.js` 调用 `/api/admin/activity/*` → 业务名"活动管理" |
| 2 | **路径关键词推断** | 解析路径中的关键词（delete→删除, detail→详情, list→列表），结合领域词（enterprise→企业, conference→会议室），按 "动作+领域" 格式生成 |

**命名规则**：
- GET + 列表类路径 → `列表{领域}` 或 `查询{领域}列表`
- GET + 详情类路径 → `{领域}详情`
- POST + 删除路径 → `删除{领域}`
- POST + 新增路径 → `新增{领域}`
- 禁止出现"新增删除"、"查询列表查询"等冗余组合

### 4.1.6 前端映射完整性检查与自修复

> **核心原则**: 前端 URL 构造模式是多样的，一次提取很难覆盖全部。必须在提取后执行完整性检查，确保不遗漏。

#### 前端 URL 构造模式全集

| # | 模式 | 示例 | 提取难度 | 典型遗漏原因 |
|:---:|------|------|:---:|------|
| A | 模板字面量+BASE_API | `` `${BASE_API.ADMIN}/activity/add` `` | 低 | 需先找到 BASE_API 常量定义 |
| B | 字符串全路径 | `'/api/admin/user/list'` | 低 | 少数项目使用 |
| C | 短路径+命名实例 | `portalInstance().post("/app/activity/search")` | **高** | 实例函数 baseURL 在 instance.js 中，需两阶段解析 |
| D | 短路径+默认实例 | `instance().get("/user/info")` | **高** | 同上，需找到 `__default__` baseURL |
| E | request 短路径 | `request.post('/activity/add', params)` | 中 | baseURL 在 request.js 中配置（常被注释） |
| F | 常量文件引用 | `ACTIVITY_API.ADD_ACTIVITY` → `${BASE}/activity/add` | 高 | 需追踪常量定义链 |
| G | 路由参数拼接 | `` `/api/user/${userId}/detail` `` | 中 | 动态参数导致路径不完整 |

#### 两阶段提取法

**Phase 1: 构建函数→baseURL 映射表**

扫描所有前端的 `instance.js` / `instanceNew.js` / `request.js` / `basePath.js`，提取:

```
export function portalInstance() {
    instance.defaults.baseURL = basePath.BaseUrl_portal;  → portalInstance() → /api/portal
}
export function apiAdminInstance() {
    instance.defaults.baseURL = basePath.BaseUrl_api_admin; → apiAdminInstance() → /api/admin
}
```

同时提取 `basePath.js` 中的常量: `BaseUrl_portal = "/api/portal"`

**Phase 2: 用映射表解析短路径**

处理每个前端 Controller/Service 文件时:
```
portalInstance().post("/app/activity/search")  → /api/portal + /app/activity/search
apiAdminInstance().get("/enterprise/list")      → /api/admin + /enterprise/list
instance().get("/user/info")                    → __default__ + /user/info
```

#### 自检机制

提取完成后，自动执行以下检查:

| 检查项 | 方法 | 阈值 | 动作 |
|--------|------|:---:|------|
| **映射覆盖率** | `unique_mapped_paths / total_backend_routes` | < 20% | 警告: 可能遗漏了 URL 构造模式 |
| **前端项目覆盖** | 每个前端项目是否有映射产出 | 任一项目=0 | 错误: 该项目的模式未被识别 |
| **instance.js 扫描** | 是否找到 ≥1 个函数→baseURL 映射 | =0 | 警告: 可能未找到实例函数定义 |
| **cpic-/gateway前缀** | 是否有 `/cpic-*` / `/api-*` 等网关前缀映射 | =0 但前端存在 | 提示: 需检查 basePath.js 常量 |

#### 常见遗漏修复步骤

```
1. 检查: 映射数 < 50? → 大概率遗漏了短路径模式
   ↓
2. 搜索: grep 'Instance()' 'instance()' 每个前端项目
   ↓
3. 定位: 找到 instance.js → 提取 export function xxxInstance()
   ↓
4. 重建: 将函数→baseURL 映射表写入脚本 Phase 1
   ↓
5. 重跑: 映射数应显著增长 (>3x)
```

> **本项目实际案例**: 初版 63 条 → 补模板字面量 180 条 → 补 instance 函数映射 1,114 条。每次修复都是因为发现了新的 URL 构造模式。

### 4.3 按端分类与生成逻辑

**接口必须按照所属服务端（端）进行分类，而非按 Controller 文件名简单分组。**

#### Step 1: 检测项目包含哪些端

扫描 `backend/` 下所有子项目的 `application.yml`，提取 `server.servlet.context-path`：

| 子项目 | context-path | 端口 | 端名称 |
|--------|-------------|:---:|------|
| epark-app-admin | `/api/admin` | 8091 | **admin (管理后台)** |
| epark-app-portal | `/api/portal` | 8090 | **portal (门户服务)** |
| esafe-app-maintain | `/api/maintain` | — | **maintain (运维管理)** |
| epark-jt | `/api/jt` | — | **jt (交通服务)** |
| epark-common | — | — | common (公共模块, 无独立端口) |
| epark-web-maintain | — | — | (前端资源, 无 API) |

#### Step 2: 根据 filePath 将每条路由归属到对应端

```
if filePath 包含 'epark-app-admin'   →  归属 admin 端     (/api/admin)
if filePath 包含 'epark-app-portal'  →  归属 portal 端    (/api/portal)
if filePath 包含 'esafe-app-maintain' →  归属 maintain 端  (/api/maintain)
if filePath 包含 'epark-jt'          →  归属 jt 端        (/api/jt)
else → 归属 common (epark-common 中的共享 Controller)
```

#### Step 3: 端内按功能模块分组

每个端内，按照 Controller 所在包路径继续细分功能模块：

```
admin
├── AuthController           (认证模块)
├── EnterpriseController     (企业管理)
├── GroupController          (用户组管理)
├── activity/                (活动管理)
├── conference/              (会议管理)
├── api/                     (对外API)
├── iot/                     (物联网)
├── permission/              (权限管理)
├── ...
│
portal
├── AuthController           (认证模块)
├── appointment/             (预约服务)
├── barber/                  (理发服务)
├── charging/                (充电服务)
├── entryanddeparture/       (出入管理)
├── ...
│
maintain
├── DataManager              (数据管理)
├── PropertyManager          (配置管理)
├── ...
│
jt
├── (交通相关接口)
├── ...
│
common
├── (公共 Controller，可能被多端共享)
```

#### Step 4: 完整路径拼接

`fullPath = context-path + relPath`

- admin 端: `/api/admin` + `/user/list` → `/api/admin/user/list`
- portal 端: `/api/portal` + `/visitor/info` → `/api/portal/visitor/info`

#### Step 5: 认证判断

路径在 `ignore-authentication-paths` 中 → 公开 (无需Token)，否则 → JWT Token 必需
5. **参数推断**: 从路径提取 `{paramName}` → path 参数；按关键词推断 query/body 参数
6. **样例值填充**: 按 4.2 策略 (DB查询优先，否则智能造数) 填入请求体 JSON
7. **业务名称推断**: 优先使用 GitNexus 前端到后端映射（`前端业务映射.json`），无映射时用路径关键词推断

### 4.3 Burp HTTP 请求报文格式

```http
POST /api/admin/addActivityManangeCfg HTTP/1.1
Host: <host>:8091
Content-Type: application/json
Authorization: Bearer <token>
Content-Length: 176

{"activityName":"2026年度团建活动","startTime":"2026-06-15T09:00:00","endTime":"2026-06-15T18:00:00","enterpriseId":1001}
```

GET 端点无 body：

```http
GET /api/admin/authenticated HTTP/1.1
Host: <host>:8091
Content-Type: application/json
Authorization: Bearer <token>
```

### 4.4 输出格式

每条接口一个章节，包含属性表和请求报文：

```markdown
#### 2. POST `/api/admin/addActivityManangeCfg`

| 属性 | 值 |
|------|-----|
| **方法** | POST |
| **完整路径** | `/api/admin/addActivityManangeCfg` |
| **相对路径** | `/addActivityManangeCfg` |
| **Handler** | ActivitySignUpPcController |
| **认证** | JWT Token 必需 |

**请求报文**:

```http
POST /api/admin/addActivityManangeCfg HTTP/1.1
Host: <host>:8091
...
```
```

### 4.5 产出

```
安全知识库/全量API接口清单.md   (~680 KB)
  ├─ 1,087 条接口
  ├─ 按服务分组 (admin 542 + portal 517 + other 28)
  ├─ 每条含 Burp HTTP 请求报文
  └─ 替换 <host> <token> 后可直接使用
```

## Phase 5: 提取数据库连接信息

> **目标**: 从配置文件提取所有数据源连接信息和凭证，按环境分组，标注安全风险。

### 5.1 扫描来源

```bash
grep -rn 'datasource:|redis:|mail:|oss:|jasypt:' backend/ --include="*.yml"
```

扫描文件:
- `application-dev.yml` / `application-sit.yml` / `application-prod.yml`
- `application.properties`

### 5.2 提取内容

| 类别 | 提取字段 |
|------|----------|
| **OceanBase** | driver / JDBC URL / username / password (ENC) / 连接池配置 |
| **Redis** | host / port / database / password |
| **Mail SMTP** | host:port / username / password (明文) |
| **Aliyun OSS** | endpoint / accessKeyId (明文) / accessKeySecret (明文) / bucket |
| **SMS Gateway** | URL / appId / secretKey |
| **Jasypt** | 加密主密码 (明文硬编码) / 算法 |

### 5.3 安全标注

| 风险项 | 标注 |
|--------|------|
| Jasypt 主密钥明文 | CRITICAL — 可解密所有 ENC(...) 密码 |
| OSS AccessKey 明文 | HIGH — 可直接操作 OSS 存储桶 |
| Mail 密码明文 | HIGH |
| Redis 密码注释残留 | MEDIUM |

### 5.4 产出

```
安全知识库/数据库连接信息.md
  ├─ DEV / SIT / PROD 三环境
  ├─ OceanBase + Redis + Mail + OSS + SMS
  ├─ 明文/加密密码标注
  └─ 安全风险清单 + 连接架构图
```

## Phase 6: 生成权限矩阵

> **目标**: 生成交互式 HTML 权限访问矩阵，展示 角色 × 接口 的访问控制关系，标注越权漏洞。

### 6.1 输入

- `安全知识库/权限矩阵.json` (权限角色绑定关系)
- `安全知识库/接口清单.json` (接口清单)
- Phase 2 中 Agent-2 的安全分析结果

### 6.2 矩阵结构

| 横轴 | 纵轴 | 单元格 |
|------|------|--------|
| admin (roleId=1) / system / 普通用户 / 访客 / 匿名 | 接口 (按模块分组) | ✅允许 / ❌拒绝 / 🔴越权漏洞 / ⚪不适用 |

### 6.3 交互功能

- 按角色筛选 (点击角色名)
- 按模块筛选 (点击模块名)
- 仅显示越权漏洞
- 漏洞详情 title tooltip

### 6.4 产出

```
安全知识库/权限访问矩阵.html
  ├─ 5 角色 × 核心接口
  ├─ 硬编码绕过标注 (AUTHZ-001/002/003/004)
  ├─ 交互式筛选 JS
  └─ 角色权限说明 + 修复建议
```

## Phase 7: SCA 组件扫描 + 组件清单

> **目标**: 扫描项目依赖配置文件，提取全部第三方组件清单，列出版本号，为后续 `/audit-scan` 的 SCA 漏洞审计提供输入。

### 7.1 扫描来源

| 项目类型 | 扫描文件 |
|----------|----------|
| Java/Maven | 所有 `pom.xml` (含子模块) |
| Node.js | 所有 `package.json` |

### 7.2 提取内容

对每个依赖提取: `groupId` / `artifactId` / `version` / `scope`

### 7.3 组件清单格式 (dependency-list.md)

```markdown
# SCA 组件清单

> 扫描时间: 2026-06-01 | 来源: 所有 pom.xml
> 总组件数: 334

## Spring Framework 生态

| groupId | artifactId | version | scope |
|----------|-----------|---------|-------|
| org.springframework.boot | spring-boot-starter-web | 2.7.x | compile |

## 数据库 / ORM

| groupId | artifactId | version | scope |
|----------|-----------|---------|-------|
| com.alipay.oceanbase | oceanbase-jdbc | x.x.x | compile |
```

### 7.4 产出

```
安全知识库/SCA组件清单.md
  ├─ 334 个组件, 按类型分组
  ├─ 含完整版本号
  └─ 标注已知风险组件 (Fastjson, SnakeYAML 等)
```

> 此文件作为 audit-scan 中 SCA 漏洞审计的输入。audit-scan 在此清单基础上进行 CVE 匹配和可达性分析，产出 `安全审计文件/SCA组件漏洞报告.md`。

## Phase 8: 产出质量检查

> **在所有产出文件生成完毕后，必须执行以下三阶段质量检查。发现问题时先制定修复方案供用户选择，再执行修复。**

### 8.1 覆盖范围检查

| 检查项 | 方法 | 通过条件 |
|--------|------|----------|
| 服务/端覆盖 | 统计每个端（admin/portal/maintain/jt）的路由数 | 所有识别的端均有路由 |
| 前端项目覆盖 | 统计每个前端项目的映射数 | 4 个项目均有 >0 映射 |
| 模块覆盖 | 检查每个端内的功能模块数 | 无空模块 |

**检查脚本**:
```bash
python script/check_frontend_coverage.py
```

**不通过时**:

```
⚠️ 覆盖范围检查未通过:

   cpic-visiter-mp: 仅有 5 条映射 (其他项目 100+)
   → 可能原因: 该项目的 URL 构造模式未被识别

   修复方案:
   ○ A. 自动补扫 (Recommended) — 检查 instance.js/request.js 的函数→baseURL 映射
   ○ B. 手动检查 — 打开该项目 instance.js 确认 URL 构造方式
   ○ C. 跳过 — 该项目为纯小程序前端,API 调用较少属正常
```

### 8.2 完整性检查

| 检查项 | 方法 | 阈值 | 动作 |
|--------|------|:---:|------|
| **API 清单路由数** | 与 graph.json 路由数对比 | < 90% | 警告: 路由提取不完整 |
| **DB 连接信息** | 检查是否至少找到 DEV 环境 | 0 环境 | 错误: 需确认配置文件路径 |
| **权限矩阵** | 检查是否至少列出 3 个角色 | < 3 | 警告: 权限分析不充分 |
| **SCA 组件** | 对比 pom.xml 依赖数与提取数 | < 80% | 警告: 部分 pom.xml 未被扫描 |
| **前端映射** | 对比映射路径数与接口清单路由数 | < 15% | 警告: 见 4.1.6 自检机制 |

**不通过时**:

```
⚠️ 完整性检查未通过:

   SCA 组件: pom.xml 含 420 依赖, 仅提取 334 (80%)
   → 可能原因: 子模块 pom.xml 未被递归扫描

   修复方案:
   ○ A. 递归扫描所有子模块 pom.xml (Recommended)
   ○ B. 仅保留当前结果
```

### 8.3 提取逻辑检查

| 检查项 | 方法 | 异常信号 |
|--------|------|----------|
| **路径拼接** | 随机抽查 10 条 fullPath 是否可访问 | fullPath 以 `//` 开头或 basePath 为空 |
| **参数样例** | 检查 POST 接口是否有请求体 | 所有 POST 均为空 body |
| **业务名称** | 检查中文名称是否有冗余词 | 出现"查询查询"、"新增删除" |
| **认证标注** | 公开路径是否与 ignore-paths 一致 | 公开路径不在白名单中 |

**不通过时**:

```
⚠️ 提取逻辑检查未通过:

   检测到 23 条接口业务名称含冗余 (如"查询查询列表")
   → 原因: 关键词匹配优先级错误

   修复方案:
   ○ A. 自动修复 — 运行 script/fix_biz_names.py 清理冗余词 (Recommended)
   ○ B. 手动修复 — 打开 gen_api_inventory.py 调整 _biz_name_kw 函数
   ○ C. 跳过 — 冗余名称不影响使用,后续手动调整
```

### 8.4 用户确认

所有检查通过（或用户选择跳过）后，输出最终确认:

```
✅ 质量检查完成

   覆盖范围: ✅ admin(542) portal(517) maintain(24) — 4/4 前端项目已映射
   完整性:   ✅ API清单1087/1087 | DB 3环境 | 权限7组件 | SCA 334/420 (80%⚠️)
   提取逻辑: ✅ 路径拼接正常 | 参数样例覆盖82% | 业务名称2.1%冗余

   → 未修复项: SCA 缺 86 依赖 (用户选择跳过)
   → 产出已写入 安全知识库/
```

## Common Mistakes

| 错误 | 正确做法 |
|------|----------|
| graph.json 不存在时强行启动 | 必须提示先执行 /audit-init |
| 子 Agent prompt 中包含整个 graph.json | 必须按 Agent 职责裁剪上下文，每个 Agent 只收相关节点子集 |
| 4 个 Agent 串行执行 | 4 个 Agent 均从 graph.json 独立读取，完全并行启动 |
| DB 连接信息硬编码 | 必须通过 Phase 0 交互获取，不假设 |
| 忽略子 Agent 失败 | 某 Agent 失败不应阻止其他 Agent 结果写入 |
| 参数样例值不询问 DB 连接 | Phase 4 必须先 AskUserQuestion 是否有 DB 连接信息 |
| **API 清单不拼接完整路径** | **必须从 application.yml 提取 context-path 拼 basePath + relPath** |
| **API 清单不生成请求报文格式** | **每条接口必须输出 Burp HTTP 请求格式 (可直接复制使用)** |
| **不扫描数据库配置** | **Phase 5 必须扫描所有环境配置文件提取连接信息** |
| **Jasypt 主密钥不标注风险** | **必须标注为 CRITICAL — 明文主密钥可解密所有 ENC 密码** |
| **不生成权限矩阵** | **Phase 6 必须输出 matrix.html (交互式角色×接口矩阵)** |
| **不扫描组件依赖** | **Phase 7 必须解析 pom.xml/package.json 输出 dependency-list.md** |
| **组件清单不列版本号** | **必须包含 groupId:artifactId:version，供 SCA 漏洞匹配** |
