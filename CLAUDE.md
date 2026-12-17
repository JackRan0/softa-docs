# CLAUDE.md

Claude Code 在本仓库内工作时遵循的指引。softa-docs 是 Softa 的官网和文档站（`https://softa.io`）。

## 技术栈与构建

- Next.js 16（App Router）+ Nextra 4（`nextra` + `nextra-theme-docs`），React 18，Tailwind 4，包管理用 `pnpm`。
- `pnpm dev` 本地预览，`pnpm build` 构建，两者都走 webpack。`postbuild` 会生成 Pagefind 搜索索引并同步到 `out/`（`scripts/patch-pagefind-html-lang.mjs`、`scripts/sync-pagefind-to-out.mjs`）。
- 生产构建是静态导出：`next.config.mjs` 只在 `NODE_ENV=production` 时设 `output: 'export'`，产物在 `out/`，部署到 Cloudflare Pages。`trailingSlash: true`。
- dev 页面莫名 404 时，删掉 `.next/dev` 缓存再启动：那里会留着旧的 page map。

## 路由与语言

- 语言只有 `en-US`、`zh-CN` 两个，这是固定写法，不要改成 `en` / `zh`。定义在 `i18n/config.ts`，`normalizeLocale`、`prefixPathWithLocale` 等工具在 `i18n/routing.ts`。
- `app/page.tsx`：根路径 `/` 由 `LocaleRedirectScript` 在浏览器里跳到带语言的路径。线上由 Cloudflare Pages Functions（`functions/[[path]].ts`）在边缘先跳，脚本只是兜底。选语言的顺序：cookie `SOFTA_LOCALE` / `NEXT_LOCALE` → 浏览器语言 → `en-US`。
- `app/[...mdxPath]/page.tsx`：第一段是语言时用 `importPage` 渲染 MDX，否则 404。`app/[...mdxPath]/layout.tsx` 负责文档主题布局：Logo 链到 `/<locale>`，全站关掉 Copy page（`copyPageButton={false}`）。
- 站点界面文案放在 `i18n/messages/<locale>/{app,home}.json`，类型在 `i18n/types.ts`，由 `i18n/get-messages.ts` 按 `Record<Locale, …>` 加载，缺一种语言或少一个键会编译不过。
- 展示组件不自己判断语言：由页面或容器层（例如 `HomeEntry`）取到 locale 再传进去。文案里的站内链接不带语言前缀（写 `/docs/...`），渲染时再加前缀；站外链接写完整 URL，并标 `"external": true`。

## 内容

- 文档放在 `content/<locale>/...`，导航由同目录的 `_meta.ts` 定义。可点进去的目录（例如 `/docs/features`）必须有 `index.md`，否则线上会报 `Cannot find module 'private-next-content-dir/<locale>/undefined'`。
- **zh-CN 是源文本**：先改中文，再手工同步英文（有 `crowdin.yml`，但没接自动化）。两种语言的页面结构要保持一致。
- 文档里的链接按源文件的相对路径解析（`plugins/remark-source-relative-doc-links.mjs`），写相对于当前 Markdown 文件的路径即可。
- `.md` 按纯 Markdown 编译：写进去的 JSX 组件会被当成小写 HTML 标签输出。要用组件就把文件改成 `.mdx`，正文里也不能出现裸的 `{` `}`。
- 文档组件在 `components/docs/doc-blocks.tsx`，已在 `mdx-components.tsx` 全局注册，`.mdx` 里不用 import：`Lead`（结论先行）、`Dev`（开发者细节，默认折叠）、`Status`（状态标签）、`FlowFigure` / `MessageFigure`（图在 `components/docs/*-figures.ts`，中英文各一套，改一张要两套一起改）、`RoleCards` / `RoleCard`。成段的文字写在 children 里，不要写进 props。样式在 `style.css` 的 "Doc blocks" 段。
- 提示框写成 `> [!NOTE]`，下面要空一个 `>` 行，才会渲染成提示框。
- 根元素上没有 Nextra 的主色变量（`--x-color-primary-*`）。SVG 引用它们会变成黑色，颜色要写死。

## 样式

- CSS Modules 里的全局选择器写 `:global(...)`，不是 `::global(...)`。
