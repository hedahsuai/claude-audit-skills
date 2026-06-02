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
| 1 | audit-init | `/audit-init` | 0 | ~200 | 构建项目知识图谱 (知识图谱.json)，支持多项目 GitNexus Group |
| 2 | audit-coverage | `/audit-coverage` | 0 | ~500 | 查看审计覆盖率，自动检测不足并提示补审 |
| 3 | audit-discover | `/audit-discover` | 3 并行 | ~5-8万 | 资产发现 (接口清单/权限矩阵/DB配置/SCA组件) |
| 4 | audit-scan | `/audit-scan` | 6 并行 | ~10-18万 | 6类安全漏洞并行审计，输出 Markdown 报告 |
| 5 | audit-export | `/audit-export` | 按需 | ~1.4万 | 导出 (综合报告/受影响接口JSON/漏洞请求报文) |
| 6 | audit-diff | `/audit-diff` | 2-8 按需 | ~1-5万 | 增量变更分析+审计 |
| 7 | audit-full | `/audit-full` | 动态编排 | ~15-25万 | 智能状态检测，按需调度各 Skill |

## 数据流

```
/audit-full 或增量调用:

  audit-init      → 知识图谱.json           (知识图谱)
  audit-discover  → 安全知识库/              (API清单/权限矩阵/DB配置/SCA组件)
  audit-scan      → 安全审计文件/            (6类漏洞Markdown报告 + 覆盖率矩阵)
  audit-export    → 审计测试导出文件/         (综合报告/受影响接口/请求报文)
  audit-coverage  → 终端报告 + 自动补审提示   (覆盖率查看)
  audit-diff      → delta/*                (增量变更, 触发时)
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
/audit-export                # 导出综合报告+受影响接口+请求报文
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

## 更新日志

详见 [CHANGELOG.md](CHANGELOG.md) — 记录每次 skill 修改的问题、修复方案和达成效果。

## License

MIT
