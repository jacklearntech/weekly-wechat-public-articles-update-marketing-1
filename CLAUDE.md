# CLAUDE.md — Claude Code 指令集

> 本文件是 Claude Code 在本项目中工作的核心指令。严格遵守以下规则。

---

## 🔑 最高优先级规则

### 文档先行原则 (Documentation-First)

**所有变更必须先更新 `.ai/` 文件夹中的文档，再修改代码或内容文件。**

执行顺序：
1. **先读** `.ai/` 目录 → 了解项目当前状态与架构
2. **先写** `.ai/` 文档 → 描述计划的变更内容
3. **再改** 实际代码/内容文件
4. **最后** 运行 `npm run build` 验证构建通过

具体映射：
| 变更类型 | 需更新的 .ai/ 文档 |
|----------|-------------------|
| 架构变更 | `architecture.md` + 新增 `decisions/ADR-xxx.md` |
| 模块变更 | 对应 `modules/*.md` |
| 新增模块 | 新增 `modules/*.md` + 更新 `project_map.md` |
| 内容/文件增删 | `project_map.md` |
| 开发规则变更 | 本文件 (`CLAUDE.md`) |

---

## 📖 知识库入口

开始任何任务前，先阅读以下文件了解项目全貌：

- [`.ai/architecture.md`](.ai/architecture.md) — 整体架构与技术栈
- [`.ai/project_map.md`](.ai/project_map.md) — 模块索引与文件导航
- [`.ai/modules/`](.ai/modules/) — 各模块详细说明
- [`.ai/decisions/`](.ai/decisions/) — 架构决策记录 (ADR)

---

## 🚫 禁区 (Protected Files)

未经用户明确要求，**严禁修改**以下文件：
- `.github/workflows/*` — CI/CD 配置
- `docmd.config.json` — 站点配置
- `package.json` — 依赖管理
- `site/*` — 构建输出目录

---

## ✅ 操作规范

### 新增报告
1. 根据类型放入正确子目录 (`docs/reports/weekly|monthly|quarterly|annual/`)
2. 按命名规范命名（见 `.ai/project_map.md`）
3. **必须**同步更新 `docs/index.md` 导航链接
4. 运行 `npm run build` 验证
5. **不要**自动 push，等待用户确认

### 修改代码/配置
1. 先更新 `.ai/` 相关文档
2. 修改目标文件
3. 运行 `npm run build` 验证
4. 等待用户确认后推送

---

## 📁 项目结构速览

```
.ai/                        # AI 知识库（文档先行！）
docs/                       # 核心内容区
├── index.md                # 首页 & 导航入口
├── reports/                # 报告分类
│   ├── weekly/             # 周报 YYYY-WW.md
│   ├── monthly/            # 月报 YYYY-MM.md
│   ├── quarterly/          # 季报 YYYY-Qx.md
│   └── annual/             # 年报 YYYY.md
└── assets/                 # 静态资源
.github/workflows/          # CI/CD (⚠️ 受保护)
site/                       # 构建输出 (⚠️ 自动生成)
docmd.config.js             # 站点配置 (⚠️ 受保护)
package.json                # 依赖 (⚠️ 受保护)
CLAUDE.md                   # 本文件
```
