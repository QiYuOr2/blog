# AGENTS.md

> 本文件供 AI 编码助手快速建立上下文。接手新任务前先读这里，可大幅减少重复解释。

## 项目概览

- 柒宇的个人技术博客，纯静态站点（SSG）。
- 技术栈：Astro 7 + Vue 3 + UnoCSS；内容走 `astro:content`，markdown/mdx 文章，自定义 remark 插件。
- 包管理：pnpm monorepo（见 `pnpm-workspace.yaml`），`.npmrc` 里 `shamefully-hoist=true`。
- 部署：Vercel（https://blog.qiyuor2.me），使用了 `@vercel/analytics` / `@vercel/speed-insights`；仓库里另有一套 GitHub Pages workflow（`.github/workflows/deploy.yml`，属于 legacy/备用）。

## 目录结构

- `apps/site` — 主站点（Astro 页面/布局 + Vue 交互组件）。
- `apps/cli` — `tabi` 命令行：`tabi post <title>` 新建文章、`tabi memo <content>` 新建碎碎念。
- `packages/config` — 共享路径常量（`POSTS_DIR` / `MEMOS_DIR` / `WEREAD_DIR` / `BANGUMI_DIR`）及手工覆盖表（`overrides/`）。
- `packages/scripts` — 数据脚本：CLI 入口 `src/cli.mjs`，命令在 `src/commands/`，共用工具在 `src/lib/`；结构与用法见 `packages/scripts/README.md`。
- `packages/plugins` — remark 插件：`remark-reading-time`、`remark-image`、`remark-mermaid`。
- `packages/utils` — 通用工具（如 `findMonorepoRoot`）。
- `content/` — 内容数据：`posts/`（md/mdx）、`memos/`（yaml）、`weread/`（json）。

## 常用命令

- `pnpm dev` / `pnpm build` / `pnpm preview` — 开发 / 构建 / 预览（转发到 `@tabi/site`）。
- `pnpm build:cli` — 构建 `tabi` CLI（产物 `apps/cli/dist`，已被 gitignore）。
- `pnpm tabi <command>` — 在仓库根目录运行 `tabi`（会先自动构建，再执行命令），如 `pnpm tabi post "标题"`、`pnpm tabi memo "内容"`。
- `pnpm weread:sync` — 拉取微信读书数据。
- `pnpm bangumi:sync` — 拉取 Bangumi 动画收藏。
- `pnpm summary:gen` — 为文章生成 AI 摘要（详见下文）。
- `pnpm test` — 跑 `packages/scripts` 与 `apps/site` 的单元测试（Node 内置 runner，无额外依赖）。
- `pnpm typecheck` — 跑 `astro check` 与 `@tabi/cli` 类型检查。
- 构建产物在 `apps/site/dist`。

## 内容模型

- `apps/site/src/content.config.ts` 用 glob loader 定义三套 collection：`posts` / `memos` / `weread`。
- 文章 schema 在 `apps/site/src/features/posts/schema.ts`：`title`、`description`、`summary`(可选)、`draft`(可选)、`date`、`pubDate`、`lastModified`(可选，目前页面未渲染)、`tags`(可选)、`category`(可选)。
- 文章的 `id` = 相对 `content/posts` 的路径去掉扩展名（正斜杠），例如 `2025/ai_agent_what`。
- 首页/列表通过 `visibleFilter` 过滤 `draft`，`sortByDate` 按 `date` 倒序。
- `remark-reading-time` 会在构建期往 `remarkPluginFrontmatter.minutesRead` 注入阅读时长。
- 文章正文里的图片由 `remark-image` 处理，mermaid 图表由 `remark-mermaid` 处理。
- 微信读书数据（`content/weread/weread.json`）由 `packages/scripts/src/commands/fetch-weread.mjs` 生成后每日自动提交，手工改 JSON 会被下次同步覆盖。产物含 `highlights`（全部划线书摘，来自 `/user/notebooks` + `/book/bookmarklist`，只收划线不含想法/书签，且不收 `CB_` 前缀的用户导入书籍）：读书页在热力图与书架之间展示随机书摘卡片，点击跳 `/weread/highlights#<bookmarkId>` 定位到对应书摘。
- 需要修正书籍分类、书名或系列时改覆盖表（按 `bookId` 命中）：`packages/config/overrides/weread/category-overrides.json` 覆盖 `category`（只作用于书架），`packages/config/overrides/weread/title-overrides.json` 覆盖 `title`（作用于含书架在内的所有书籍对象），`packages/config/overrides/weread/series-overrides.json` 控制读书页系列折叠。

## 样式约定（重要，非标准写法）

- UnoCSS presets：`presetWind3` + `presetTypography` + `presetIcons` + `presetAttributify`。
- **颜色数字色阶是去掉尾零的写法**：`stone-1` = stone-100、`zinc-4` = zinc-400、`stone-9` = stone-900；裸写 `stone` 等于 stone-400。同时存在 Tailwind v2 色名（`true-gray-*`、`warm-gray-*` 等，完整 50–900）。
- 正文排版用 `prose-stone dark:prose-invert`；可用 CSS 变量 `--un-prose-body`、`--un-prose-bg-soft`、`--un-prose-borders`、`--un-prose-invert-*` 等。
- 暗色模式：`<html>` 上加 `.dark` class；CSS 里用 `:root.dark` 或 UnoCSS 的 `dark:` 前缀。
- 图标用 `presetIcons`：`i-mingcute:*` / `i-mdi:*` / `i-fluent:*`。
- 路径别名：`@/` → `apps/site/src`。
- 构建期全局变量：`__BUILD_TIME__`（在 `astro.config.mjs` 的 vite define 里注入）。

## AI 摘要功能

- 脚本：`packages/scripts/src/commands/generate-summaries.mjs`，用 openai SDK 调 DeepSeek（OpenAI 兼容接口）。
- 逻辑：遍历 `content/posts/**/*.md`，用 `gray-matter` 读写 frontmatter；已有 `summary` 就跳过（除非 `--force`）；支持 `--dry-run`、`--limit N`。
- 环境变量（所有脚本启动时都会用 `process.loadEnvFile` 加载根目录 `.env.local` 和 `.env`，要求 Node ≥ 20.12）：
  - `AI_API_KEY`（必填）
  - `AI_BASE_URL`（默认 `https://api.deepseek.com`）
  - `AI_MODEL`（默认 `deepseek-v4-flash`）
- 展示：`apps/site/src/pages/[...slug].astro` 在标题下渲染 `post.data.summary` 卡片（「AI 摘要」+ `i-mingcute:sparkles-line` 图标）。

## 环境变量 / 密钥

- `apps/site/.env`（已提交，只有 `PUBLIC_BASE_URL`、`PUBLIC_COLOR_MODE`）和 `apps/site/.env.development`。
- `.gitignore` 已忽略根目录 `.env`、`.env.local`、`.env.*.local`，同时保留了 `apps/site/.env` 与 `apps/site/.env.development`。
- 脚本要读的密钥放根目录 `.env.local`（已被 gitignore）；模板见 `.env.example`。

## 已知坑 / 约定

- `generate-summaries` 用 gray-matter 回写会规范化 frontmatter：`date`/`pubDate` 加引号、`tags` 由行内数组变列表、长 `description` 折叠成 `>-` 块。值不变，但提交前要看一眼 diff。
- 交互部分用 Vue 组件（`comments.vue`、`post-list.vue`、`toc.vue`、memo/weread 卡片等）；静态页面/布局用 Astro。
- 新样式统一使用 UnoCSS，项目不再依赖 Less。

## 协作与交付

- 一次只做当前任务；发现范围外的问题只记录，不顺手修改或重构。
- 沿用现有 pnpm / Astro / Vue / UnoCSS 工具链，不私自引入新构建工具或额外 hook 框架。
- 外部输入只在入口校验一次；计算与数据解析尽量保持纯函数并与 I/O 隔离；单元测试禁止真实出网，不碰真实数据文件。
- 界面改动以实际渲染结果验收，不写像素/坐标单测；密钥与 Token 绝不提交仓库或写入日志。
- 完成后简短交代：改了什么、实际跑了哪些验证（如 `pnpm typecheck` / `pnpm test` / `pnpm build`，未验证项明确标出）；确有风险或遗留问题再提，无则省略。
