# 模块: 部署流水线 (Deployment Pipeline)

> Vercel 静态站点自动化部署。

## 职责

- Push 到主分支后 Vercel 自动触发构建与部署
- 确保主分支始终对应线上最新版本
- 提供部署状态反馈与预览环境

## 关键文件

- `vercel.json` — Vercel 部署配置（构建命令、输出目录、安全头、SPA 路由）
- `docmd.config.json` — 站点 URL 与 base path 配置

## 部署流程

```
Push to main → Vercel trigger → npm install → npm run build (docmd build) → Deploy to Vercel CDN
```

## Vercel 配置要点

| 配置项 | 值 | 说明 |
|--------|-----|------|
| `buildCommand` | `npm run build` | 使用 package.json scripts |
| `outputDirectory` | `site` | docmd 构建输出目录 |
| `framework` | `null` | 纯静态，不使用框架检测 |
| SPA fallback | `/index.html` | 所有未匹配路由回退到首页 |
| 缓存策略 | assets: immutable / html: no-cache | 静态资源长缓存，HTML 实时验证 |
| 安全头 | CSP, X-Frame-Options 等 | 全站统一安全响应头 |

## 注意事项

- `docmd.config.json` 中的 `url` 必须与 Vercel 实际域名一致，否则 canonical/OG/sitemap 指向错误
- `base` 设为 `"/"` 适用于 Vercel 根域名部署；若部署到子路径需相应调整
- `vercel.json` 修改需谨慎，错误的 routes 规则可能导致页面 404
- 部署失败时检查 Vercel Dashboard 日志，常见原因：
  - Markdown 语法错误导致构建失败
  - 依赖版本不兼容
  - `docmd.config.json` 配置异常
- 不会自动 push，所有推送需人工确认
