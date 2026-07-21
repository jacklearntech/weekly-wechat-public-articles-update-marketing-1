# 架构文档 (Architecture)

> 本文档描述项目的整体技术架构与核心设计原则。
> **更新优先级**: 任何架构级变更必须先更新此文档，再修改代码。

## 1. 项目概述

- **项目名称**: 公众号热点报告静态站 (Weekly Report Hub)
- **性质**: 基于 `docmd` 构建的纯静态 HTML 站点
- **用途**: 展示由 WorkBuddy 生成的 AI 热点分析报告
- **部署方式**: GitHub Actions CI/CD → GitHub Pages

## 2. 技术栈

| 层级 | 技术 | 说明 |
|------|------|------|
| 内容源 | Markdown | 所有报告以 `.md` 格式存储于 `docs/` |
| 构建工具 | docmd | 将 Markdown 转换为静态 HTML |
| 包管理 | npm | 依赖管理与脚本运行 |
| CI/CD | GitHub Actions | 自动构建并部署至 GitHub Pages |
| 托管 | GitHub Pages | 纯静态站点托管 |

## 3. 目录结构

```text
.ai/                        # AI 辅助开发知识库（本目录）
├── architecture.md         # 架构文档（本文件）
├── project_map.md          # 项目地图 / 模块索引
├── modules/                # 各模块详细说明
└── decisions/              # 架构决策记录 (ADR)

docs/                       # 【核心内容区】所有源 Markdown 文件
├── index.md                # 网站首页 / 导航总入口
├── reports/                # 报告分类存放
│   ├── weekly/             # 周报 (YYYY-WW.md)
│   ├── monthly/            # 月报 (YYYY-MM.md) — 未来扩展
│   ├── quarterly/          # 季报 (YYYY-Qx.md) — 未来扩展
│   └── annual/             # 年报 (YYYY.md) — 未来扩展
└── assets/                 # 静态资源 (图片/CSS)

archive/                    # 原始报告归档（不参与站点构建）

.github/workflows/          # CI/CD 部署脚本
site/                       # 构建输出 (自动生成，勿手动修改)
docmd.config.json           # 站点配置 (JSON 格式)
package.json                # 依赖管理
CLAUDE.md                   # Claude Code 指令集
```

## 4. 核心约束

- **纯静态**: 不使用服务端渲染或数据库，所有内容在构建时生成
- **人工审核**: 报告内容由 AI 生成但需人工审核后入库
- **配置保护**: `.github/`、`docmd.config.json`、`package.json` 未经明确许可不得修改
- **双端同步**: 新增报告必须同步更新 `docs/index.md` 导航链接

## 5. 数据流

```
WorkBuddy (AI生成) → 人工审核 → docs/reports/*.md → docmd build → site/ → GitHub Pages
```
