# 项目地图 (Project Map)

> 模块索引与文件导航。新增模块时必须同步更新此文件。
> **更新优先级**: 先更新此文件，再创建/修改对应代码文件。

## 模块概览

| 模块 | 说明 | 详细文档 | 关键文件 |
|------|------|----------|----------|
| 内容管理 | 报告的创建、命名、分类与存储 | [modules/content-management.md](modules/content-management.md) | `docs/reports/**/*.md` |
| 站点构建 | docmd 构建流程与配置 | [modules/site-build.md](modules/site-build.md) | `docmd.config.json`, `package.json` |
| 部署流水线 | Vercel 静态站点部署 | [modules/deployment.md](modules/deployment.md) | `vercel.json` |

## 关键入口文件

| 文件 | 作用 |
|------|------|
| `docs/index.md` | 站点首页 & 导航总入口 |
| `CLAUDE.md` | Claude Code 开发指令集 |
| `.ai/architecture.md` | 项目架构文档 |
| `.ai/project_map.md` | 本文件 — 模块索引 |

## 报告命名规范

| 类型 | 路径模板 | 示例 |
|------|----------|------|
| 周报 | `docs/reports/weekly/YYYY-WW.md` | `2026-W30.md` |
| 月报 | `docs/reports/monthly/YYYY-MM.md` | `2026-07.md` |
| 季报 | `docs/reports/quarterly/YYYY-Qx.md` | `2026-Q3.md` |
| 年报 | `docs/reports/annual/YYYY.md` | `2026.md` |

## 状态图例

- ✅ 已实现
- 🚧 进行中
- 📋 计划中

| 功能 | 状态 |
|------|------|
| 周报体系 | ✅ |
| 月报体系 | 📋 |
| 季报体系 | 📋 |
| 年报体系 | 📋 |
| Vercel 部署 | ✅ |
| docmd 站点构建 | ✅ |

## 已有报告清单

| 文件名 | 原始来源 | 报告周期 | 生成日期 |
|--------|----------|----------|----------|
| `2026-W29.md` | 热点话题周报-2026-07-16.md | 2026-07-09 ~ 2026-07-15 | 2026-07-16 |
| `2026-W30.md` | 热点话题周报-2026-07-21.md | 2026-07-14 ~ 2026-07-20 | 2026-07-21 |
| `2026-W31.md` | 热点话题周报-2026-07-27.md | 2026-07-20 ~ 2026-07-27 | 2026-07-27 |

## 归档目录

原始报告文件存放于项目根目录 `archive/`（不在 `docs/` 内，不参与站点构建），已按规范重命名并入库的报告不再保留在根目录。

| 归档文件 | 对应站点文件 |
|----------|-------------|
| `archive/热点话题周报-2026-07-16.md` | `docs/reports/weekly/2026-W29.md` |
| `archive/热点话题周报-2026-07-21.md` | `docs/reports/weekly/2026-W30.md` |
| `archive/热点话题周报-2026-07-27.md` | `docs/reports/weekly/2026-W31.md` |
