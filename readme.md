# 营销行业热点周报

基于 [docmd](https://docmd.io) 构建的纯静态站点，展示营销行业每周热点话题分析报告。

## 快速开始

```bash
npm install
npm run dev      # 本地预览 http://localhost:3000
npm run build    # 生产构建 → site/
```

## 项目结构

```
docs/reports/weekly/   # 周报源文件 (YYYY-WW.md)
docs/index.md          # 首页导航
docmd.config.json      # 站点配置
vercel.json            # Vercel 部署配置
.ai/                   # AI 辅助开发知识库
CLAUDE.md              # Claude Code 开发指令
```

## 报告命名规范

| 类型 | 路径 | 示例 |
|------|------|------|
| 周报 | `docs/reports/weekly/YYYY-WW.md` | `2026-W30.md` |
| 月报 | `docs/reports/monthly/YYYY-MM.md` | `2026-07.md` |
| 季报 | `docs/reports/quarterly/YYYY-Qx.md` | `2026-Q3.md` |
| 年报 | `docs/reports/annual/YYYY.md` | `2026.md` |

## 部署

项目部署于 Vercel，push 到主分支后自动构建部署。详见 [`vercel.json`](vercel.json)。

## License

MIT
