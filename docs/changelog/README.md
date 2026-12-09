# 变更记录

> 仅对重大改动、架构调整或踩坑复盘追加记录。本页是索引与规范。
>
> 更新日期：2026-09-29

## 0. 为什么要记

变更记录只承担三件事：

1. 用一段话讲清这次改了什么、影响哪个页面/组件；
2. 把当时的量化结论（视口、尺寸、阈值）留下来，避免重复测量；
3. 写清验证方式与回滚方式，让改动可复查、可撤回。

## 1. 什么时候写

| 情况 | 是否写 |
| --- | --- |
| 架构调整、包边界/构建链变更、跨模块数据口径变化 | 写 |
| 复杂 bug 排查与踩坑复盘（方便后续避免再踩） | 写 |
| 常规页面样式/文案调整、小 bug 修复、行为等价重构 | 不写（靠 commit / PR 描述） |
| 改错别字、加注释、格式化 | 不写 |

## 2. 文件命名与结构

- 路径：`docs/changelog/YYYY-MM-DD-<kebab-slug>.md`，例如 `2026-09-28-heatmap-month-label-overlap.md`。
- slug 用**问题或改动本身**命名，不要用“update”“fix-bug”这类无信息量的词。
- 一条记录只讲一件事。同一件事的后续修正另起一条，并在两条正文里互相链接。
- 新增记录后，回到本页第 3 节索引表补一行（倒序，最新的在最上面）。
- 结构固定为 0–7 节，模板见 [TEMPLATE.md](./TEMPLATE.md)：

  0. 摘要（一句话 + 元信息）
  1. 现象
  2. 根因
  3. 方案取舍
  4. 实施步骤
  5. 验证
  6. 影响面与回滚
  7. 遗留 / 后续

## 3. 索引

| 日期 | 范围 | 类型 | 摘要 | 记录 |
| --- | --- | --- | --- | --- |
| 2026-11-28 | 全仓工程与包边界 | 重构 | 覆盖表归口 `@tabi/config`，合并站点单测与 `typecheck`，加固 CLI，清理冗余依赖与死代码 | [2026-11-28-monorepo-boundaries-and-cleanup.md](./2026-11-28-monorepo-boundaries-and-cleanup.md) |
| 2026-11-28 | `packages/scripts` & Sync CI | 优化 | Bangumi/WeRead 落盘字段裁剪、无变更跳过写入、WeRead 超时重试与并发、CI 按需装依赖 | [2026-11-28-sync-scripts-slim-and-diff-guard.md](./2026-11-28-sync-scripts-slim-and-diff-guard.md) |
| 2026-11-28 | `apps/site` & `packages/plugins` | 修复 | 修复文章页 View Transitions 与按需 Mermaid、去 Less、主题水合、Memo 时区、Bangumi 竞态与书摘分页 | [2026-11-28-site-bugs-hydration-and-perf.md](./2026-11-28-site-bugs-hydration-and-perf.md) |
| 2026-10-19 | `apps/site` 读书页书架 | 功能 | 同系列多册折叠成一张系列卡，原位展开分册；卡片改为语义化链接/按钮 | [2026-10-19-weread-series-collapse.md](./2026-10-19-weread-series-collapse.md) |
| 2026-09-29 | `packages/scripts` | 重构 | 脚本改为 CLI + `commands/` + `lib/` + `overrides/` + `test/` 分层，行为等价并补单元测试 | [2026-09-29-scripts-directory-restructure.md](./2026-09-29-scripts-directory-restructure.md) |
| 2026-09-28 | `apps/site` 读书页热力图 | 调整 | 摘要「N 天 · 时长 …」移到底栏、移除标题行，保留点击查看某天时长的交互 | [2026-09-28-heatmap-footer-summary.md](./2026-09-28-heatmap-footer-summary.md) |
| 2026-09-28 | `apps/site` 读书页热力图 | 修复 | 月份标签在手机宽度下与下个月重叠：年份从标签内联改为标签上方小字 | [2026-09-28-heatmap-month-label-overlap.md](./2026-09-28-heatmap-month-label-overlap.md) |

## 4. 写法要点

- **摘要先行**：第 0 节读完要能判断“这条和我有关吗”。
- **数字留档**：涉及布局/性能的改动，记录当时测到的具体数值（视口、像素、阈值），而不是“有点窄”。
- **折叠细节**：推导过程、逐宽度测量表、方案对比放 `<details>` 里，正文只留结论。
- **可复跑**：验证一节写清命令或方法（如“无头 Chrome 复刻组件结构，视口 320/393/402px”），不写“已手动确认”。
- **可回滚**：写明改动范围（单文件/多文件）与回滚方式，能直接 revert 一个 commit 最好。
- **行号会漂移**：代码行号以记录当时的代码为准；引用时带上函数名/元素特征（如「月份标签行容器」「底栏 `span.truncate`」），便于后续改动后仍能找到位置。
