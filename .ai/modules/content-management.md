# 模块: 内容管理 (Content Management)

> 报告的创建、命名、分类、存储与导航同步。

## 职责

- 定义报告文件的命名规范与目录归属
- 确保新增报告后 `docs/index.md` 导航同步更新
- 维护报告元数据（日期、标题、摘要）的一致性

## 关键文件

- `docs/index.md` — 导航总入口
- `docs/reports/weekly/*.md` — 周报
- `docs/reports/monthly/*.md` — 月报（待建）
- `docs/reports/quarterly/*.md` — 季报（待建）
- `docs/reports/annual/*.md` — 年报（待建）
- `docs/assets/` — 静态资源

## 操作规范

### 新增报告

1. 根据报告类型选择正确的子目录
2. 按命名规范创建文件（见 `project_map.md` 命名表）
3. 编写报告内容（Markdown 格式）
4. **必须** 在 `docs/index.md` 中添加导航链接
5. 运行 `npm run build` 验证构建通过

### 修改报告

1. 定位目标文件
2. 修改内容
3. 如标题/摘要变更，同步更新 `docs/index.md`
4. 运行 `npm run build` 验证

## 约束

- 严禁直接修改 `site/` 目录下的文件
- 所有内容为 Markdown 格式，不含可执行代码
- 报告内容需经人工审核后方可入库
