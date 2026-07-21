# 模块: 站点构建 (Site Build)

> docmd 构建工具的配置与使用。

## 职责

- 将 `docs/` 下的 Markdown 源文件转换为静态 HTML
- 管理站点配置（主题、导航、元信息）
- 提供本地预览与生产构建命令

## 关键文件

- `docmd.config.json` — 站点配置（JSON 格式，⚠️ 未经许可不得修改）
- `package.json` — 依赖与脚本定义（⚠️ 未经许可不得修改）
- `site/` — 构建输出目录（自动生成，勿手动修改）

## 常用命令

| 命令 | 说明 |
|------|------|
| `npm run build` | 生产构建，输出至 `site/` |
| `npm run dev` | 本地开发预览（如已配置） |
| `npm install` | 安装/更新依赖 |

## 构建流程

```
docs/**/*.md + docmd.config.js → docmd → site/**/*.html
```

## 注意事项

- 构建前确保所有新增报告已保存且格式正确
- 构建失败时优先检查 Markdown 语法和 `docs/index.md` 中的链接引用
- `site/` 目录完全由构建工具管理，不应纳入版本控制的手动编辑范围
