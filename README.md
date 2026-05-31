# Claude Code Security Audit Skills

一组用于 AI 辅助代码安全审计的 Claude Code Skills，覆盖从知识图谱构建到漏洞扫描、结果导出的完整流程。

## 安装

将 `skills/` 目录复制到你的项目 `.claude/skills/` 下：

```bash
cp -r skills/* /your-project/.claude/skills/
```

启动新的 Claude Code 会话后，所有 Skill 自动生效。

## Skill 清单

| # | Skill | 命令 | Agent 数 | Token | 功能 |
|:-:|--------|------|:---:|:---:|------|
| 1 | audit-init | `/audit-init` | 0 | ~200 | 构建项目知识图谱 (graph.json) |
| 2 | audit-coverage | `/audit-coverage` | 0 | ~500 | 查看审计覆盖率 |
| 3 | audit-discover | `/audit-discover` | 4 并行 | ~5-8万 | 资产发现 (接口/权限/DB映射/参数值) |
| 4 | audit-scan | `/audit-scan` | 6 并行 | ~10-18万 | 6类安全漏洞并行审计 |
| 5 | audit-export | `/audit-export` | 3 并行 | ~1.4万 | 多格式导出 (Burp/Postman/Swagger/报告) |
| 6 | audit-diff | `/audit-diff` | 2-8 按需 | ~1-5万 | 增量变更分析+审计 |
| 7 | audit-full | `/audit-full` | 编排器 | ~15-25万 | 一键串联前5个Skill |

## 数据流

```
/audit-full 或增量调用:

  audit-init      → graph.json           (知识图谱)
  audit-discover  → assets/*.json         (资产清单)
  audit-scan      → findings/*.json       (审计结果)
                  → coverage.json         (覆盖率矩阵)
  audit-export    → output/*              (6种导出格式)
  audit-coverage  → 终端报告               (覆盖率查看)
  audit-diff      → delta/*               (增量变更, 触发时)
```

## 快速开始

### 一键全量审计

```
/audit-full --repo /path/to/project
```

或自然语言：
- "知识治理" / "全量审计" / "帮我审计整个项目"
- "full pipeline" / "end-to-end audit"

### 日常增量审计

```
/audit-diff --base HEAD~3
```

或自然语言：
- "分析这次变更" / "PR 安全审查"

### 单步调用

```
/audit-init                  # 只建图谱
/audit-discover              # 只提资产
/audit-scan --type sqli      # 只审计SQL注入
/audit-export --format burp  # 只导出Burp
/audit-coverage              # 只看覆盖率
```

## 前置依赖

| 工具 | 必需/可选 | 说明 |
|------|:---:|------|
| GitNexus MCP | 可选 | 已索引项目优先使用，未索引自动回退 |
| GitNexus CLI | 可选 | 未索引时自动 `npx gitnexus analyze` |
| Python 3.8+ | 必需 | tree-sitter 脚本和导出脚本 |
| Git | 必需 | 仓库信息获取 |
| tree-sitter | 可选 | AST 级解析，未安装降级 regex |
| semgrep | 可选 | 安全模式匹配，未安装降级 grep |

## 触发方式

每个 Skill 支持两种触发方式：

1. **命令触发**：`/audit-<name> [--options]`
2. **自然语言触发**：支持中英文，如"分析项目""安全审计""export to Burp"

## License

MIT
