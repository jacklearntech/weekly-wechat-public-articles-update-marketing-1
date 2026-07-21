# 📊 公众号热点报告静态站 (Weekly Report Hub)

> **项目性质**: 基于 `docmd` 构建的纯静态 HTML 站点，用于展示由 WorkBuddy 生成的 AI 热点分析报告。
> **核心目标**: 人工审核并更新内容，自动化构建部署。

---

## 🤖 写给 Claude Code 的指令集 (System Instructions)

当你（Claude）在此项目中协助我时，请严格遵守以下**文件命名规范**、**目录结构**和**更新流程**。

### 1. 核心规则 (Golden Rules)
- **勿动配置**: 严禁修改 `.github/`、`docmd.config.js` 和 `package.json`，除非我明确要求。
- **精准定位**: 新增或修改报告时，必须根据报告类型放入正确的子文件夹。
- **双端同步**: 新增报告后，**必须**同步更新 `docs/index.md` 中的导航链接，否则用户无法找到新页面。
- **构建验证**: 修改文件后，运行 `npm run build` 确保无报错（但不要自动 push，需等我确认）。

---

## 📁 项目目录结构 (File Tree)

```text
my-weekly-reports/
├── .github/workflows/       # CI/CD 部署脚本 (GitHub Actions)
├── docs/                    # 【核心内容区】所有源 Markdown 文件存放于此
│   ├── index.md             # 🏠 网站首页 (导航总入口)
│   ├── reports/             # 报告分类存放目录
│   │   ├── weekly/          # 📅 周报 (Weekly Reports)
│   │   │   └── YYYY-WW.md   # 命名示例: 2026-W30.md (2026年第30周)
│   │   ├── monthly/         # 📆 月报 (Monthly Reports) - 未来扩展
│   │   │   └── YYYY-MM.md   # 命名示例: 2026-07.md (2026年7月)
│   │   ├── quarterly/       # 📈 季报 (Quarterly Reports) - 未来扩展
│   │   │   └── YYYY-Qx.md   # 命名示例: 2026-Q3.md (2026年第三季度)
│   │   └── annual/          # 🗓️ 年报 (Annual Reports) - 未来扩展
│   │       └── YYYY.md      # 命名示例: 2026.md (2026年度)
│   └── assets/              # 静态资源 (图片/CSS 补丁)
├── site/                    # 构建输出目录 (由 docmd 自动生成，请勿手动修改)
├── docmd.config.js          # 站点配置文件
└── package.json             # 依赖管理