# hugo-papermod-blog

一个高性能、极简风格的中文个人技术博客，基于 **Hugo Extended + PaperMod**。主题通过 Git Submodule 引入，所有定制都放在根目录的 `layouts/` 与 `assets/`，不修改主题源码。

- **站点名称**：Ceres's Notes
- **站点域名**：`https://blog.example.com/`（占位，部署前请替换为你的正式域名）
- **作者**：Ceres
- **默认语言**：简体中文（`zh-cn`，时区 `Asia/Shanghai`）
- **目标部署平台**：Cloudflare Pages（已附 GitHub Actions 工作流）
- **验证环境**：Hugo Extended `0.172.4`，Node 与额外前端依赖均不需要

## 功能一览

- 导航菜单：首页、归档、标签、搜索、关于
- 首页：`homeInfoParams` 简洁个人简介 + 社交图标 + 最近文章列表，无轮播大图
- 文章增强：阅读时间、字数统计、目录（TOC）、上一篇/下一篇、代码一键复制、面包屑
- 中文优化：`hasCJKLanguage: true`、Fuse.js 中文搜索、`PingFang SC / Noto Sans SC` 字体栈、1.75 行高、更舒适的正文宽度
- 搜索与页面管理：`index.json` + Fuse.js 本地搜索；`/search/` 与 `/archives/` 设置 `robotsNoIndex: true`
- 技术写作扩展：KaTeX 与 Mermaid **按需加载**（仅 `math: true` / `mermaid: true` 的文章）；Mermaid 跟随 PaperMod 明暗主题切换
- 评论与统计：Giscus 模板覆盖与配置占位；Cloudflare Web Analytics / Umami 开关占位
- SEO 与订阅：全文 RSS、Sitemap、Open Graph、Twitter Card、Schema.org JSON-LD
- 零 404 占位：Favicon 与默认分享封面保持留空，未配置时不会输出对应标签

## 快速开始

```bash
# 1. 克隆仓库并递归拉取主题子模块（关键，否则会构建出空站/报错）
git clone --recurse-submodules https://github.com/CeresBebop/hugo-papermod-blog.git
cd hugo-papermod-blog

# 2. 确认 Hugo Extended 版本（建议 0.172.4）
hugo version

# 3. 启动本地预览（-D 同时显示草稿）
hugo server -D

# 4. 生产构建验证
hugo --gc --minify
```

预览地址默认为 <http://localhost:1313/>。如果克隆时忘记加 `--recurse-submodules`：

```bash
git submodule update --init --recursive
```

## 目录结构

```text
hugo-papermod-blog/
├── .github/workflows/deploy.yml    # GitHub Actions → Cloudflare Pages
├── .gitignore
├── .gitmodules                     # themes/PaperMod 子模块
├── hugo.yaml                       # 唯一配置文件
├── wrangler.toml                   # Cloudflare Pages 项目配置
├── archetypes/
│   └── default.md                  # 新文章默认 Frontmatter
├── assets/
│   └── css/extended/custom.css     # 中文阅读与代码块等扩展样式
├── content/
│   ├── about.md
│   ├── archives.md                 # layout: archives, robotsNoIndex
│   ├── search.md                   # layout: search, robotsNoIndex
│   ├── tags/_index.md
│   ├── categories/_index.md
│   ├── series/_index.md
│   └── posts/
│       ├── _index.md               # 文章列表页（面包屑“文章”）
│       └── hello-world/
│           └── index.md            # 示例文章（Page Bundle）
├── layouts/
│   ├── _default/
│   │   ├── baseof.html             # 覆盖：适配 Hugo 0.172 语言字段
│   │   └── rss.xml                 # 覆盖：完整全文 RSS + 中文
│   └── partials/
│       ├── head.html               # 覆盖：按需 favicon / KaTeX CSS / 元数据
│       ├── comments.html           # 覆盖：Giscus（默认禁用）
│       ├── extend_footer.html      # 按需加载 KaTeX / Mermaid
│       └── templates/
│           ├── schema_json.html    # 覆盖：无 favicon 时不输出默认图标
│           ├── opengraph.html      # 覆盖：适配 Hugo 0.172
│           └── twitter_cards.html  # 覆盖：适配 Hugo 0.172
├── themes/
│   └── PaperMod/                   # Git Submodule，只读，不修改
└── README.md
```

## 配置说明（`hugo.yaml`）

所有可调项都在 [`hugo.yaml`](hugo.yaml)，并带有中文注释。部署前至少修改：

| 配置项 | 当前值 | 说明 |
| --- | --- | --- |
| `baseURL` | `https://blog.example.com/` | 换成你的正式域名（末尾保留 `/`） |
| `title` / `params.label.text` | `Ceres's Notes` | 站点名称 |
| `params.author` | `Ceres` | 作者名 |
| `params.socialIcons` | GitHub、RSS | 按需增删邮箱等链接 |
| `params.description` | 站点简介 | 同时用于 SEO 描述 |

几个关键点：

- **语言字段**：Hugo 0.158+ 将 `languageCode` 更名为 `locale`，本配置使用 `locale: "zh-cn"`，避免使用已弃用的 `languageCode`；主题的中文翻译仍由 `defaultContentLanguage: "zh"` 提供。
- **分页**：使用 `pagination.pagerSize: 10`，未使用已废弃的 `paginate`。
- **搜索**：`outputs.home` 包含 `JSON`；`params.fuseOpts` 使用全小写键名（PaperMod 的 `fastsearch.js` 读取小写键），并设置 `ignorelocation: true`、`threshold: 0.3`、`distance: 1000` 以适配中文。
- **归档**：`params.ShowAllPagesInArchive: false`，只展示 `mainSections`（`posts`）中的文章，不会把关于/搜索页混进归档。
- **代码高亮**：使用 Hugo 内置 Chroma（`markup.highlight.noClasses: false`），未引入 highlight.js。
- **HTML 内嵌**：`markup.goldmark.renderer.unsafe: true`，示例文章演示了 `<details>` 与 `<kbd>`。

## 写作：Page Bundle 工作流

新文章默认采用目录形式，图片与 `index.md` 放在一起，保证本地预览、RSS 与部署后的路径一致：

```bash
hugo new content posts/my-first-note/index.md
```

生成的 Frontmatter 来自 [`archetypes/default.md`](archetypes/default.md)。常用字段：

```yaml
---
title: "文章标题"
date: 2026-12-19T10:00:00+08:00
lastmod: 2026-12-19T10:00:00+08:00
draft: false
author: "Ceres"
summary: "列表与搜索摘要"
description: "SEO 描述"
tags: ["Hugo", "前端"]
categories: ["工程实践"]
math: false       # true 时才加载 KaTeX
mermaid: false    # true 时才加载 Mermaid
# cover:
#   image: "cover.png"
#   alt: "封面说明"
#   relative: true
---
```

在正文里引用同目录图片：`![图片说明](cover.png)`。

## 按需加载的数学公式与 Mermaid

- 文章 Frontmatter 设置 `math: true`：`head.html` 输出 KaTeX CSS，`extend_footer.html` 延迟加载 `katex.min.js` 与 `auto-render.min.js`，支持 `$...$`、`$$...$$`、`\(...\)`、`\[...\]`。
- 文章 Frontmatter 设置 `mermaid: true`：`extend_footer.html` 延迟加载 Mermaid，把 `pre > code.language-mermaid` 转换为图表。
- Mermaid 通过 `MutationObserver` 监听 `document.body` 的 `class` 变化；PaperMod 切换暗黑模式时会增删 `body.dark`，脚本据此选择 `dark` 或 `default` 主题并重新渲染。
- 两个开关默认均为 `false`；普通文章不会加载任何 CDN 脚本或样式。

## Giscus 评论

评论由根目录 [`layouts/partials/comments.html`](layouts/partials/comments.html) 覆盖实现，配置全部集中在 `hugo.yaml` 的 `params.giscus`：

1. 在 GitHub 创建公开仓库并开启 Discussions。
2. 打开 <https://giscus.app>，填入仓库并选择 Discussion 分类。
3. 将生成的 `data-repo`、`data-repo-id`、`data-category`、`data-category-id` 填入 `params.giscus` 对应字段。
4. 把 `enabled` 改为 `true`。

未启用或必填项为空时，模板不输出任何评论 DOM 或脚本。启用后会自动跟随 PaperMod 的明暗主题切换 Giscus 主题。

## 统计开关

`hugo.yaml` 的 `params.analytics` 预留两种轻量方案，默认全部关闭：

- **Cloudflare Web Analytics**：设置 `cloudflare.enabled: true` 与 `token`。主题 `head.html` 内会按 `site.Params.analytics.cloudflare` 注入脚本。
- **Umami**：设置 `umami.enabled: true`、`websiteId` 与 `src`。主题 `head.html` 内会按 `site.Params.analytics.umami` 注入脚本。

本地开发环境（非 production）不会注入统计脚本。

## Favicon 与默认分享图

当前全部留空，不会产生 404：

- **Favicon**：将 `favicon.ico`、`favicon-16x16.png`、`favicon-32x32.png`、`apple-touch-icon.png`、`safari-pinned-tab.svg` 放入 `static/` 根目录，然后在 `params.assets` 中填写文件名（例如 `favicon: "favicon.ico"`）。`layouts/partials/head.html` 只在配置非空时输出对应 `<link>`。
- **默认分享图 / 封面**：将图片放入 `static/images/og-default.png`，再在 `params.images` 中填写 `["/images/og-default.png"]`。未配置时 Open Graph / Twitter Card 不输出图片标签，Schema.org 也不输出默认 `thumbnailUrl` 或 `logo`。
- **文章封面**：图片放入对应 Page Bundle 目录，并在 Frontmatter 中填写 `cover.image`（例如 `cover.png`）与 `relative: true`。

## 部署到 Cloudflare Pages

### 方式 A：Cloudflare Pages 连接 Git 仓库（推荐）

1. 打开 Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git，选择 `CeresBebop/hugo-papermod-blog`。
2. 构建设置：
   - Framework preset：`Hugo`
   - Build command：`hugo --gc --minify --baseURL "$CF_PAGES_URL"`（绑定自定义域名后，可改为你的正式域名）
   - Build output directory：`public`
3. 环境变量（Settings → Environment variables）：
   - `HUGO_VERSION` = `0.172.4`
   - `HUGO_EXTENDED` = `true`（若当前构建镜像未识别该变量，Pages 构建镜像通常已提供扩展版；也可改用下方 GitHub Actions 工作流，显式安装 Extended 版）
4. 构建时务必拉取 Git Submodule。如果 Pages 构建日志提示找不到主题，检查仓库根目录的 `.gitmodules`，或在构建命令前加：

   ```bash
   git submodule update --init --recursive && hugo --gc --minify --baseURL "$CF_PAGES_URL"
   ```

5. 部署完成后绑定自定义域名，把 `hugo.yaml` 的 `baseURL` 改为正式域名并提交。

> Cloudflare Pages 的 Git 集成与 GitHub Actions 二选一即可，不要同时向同一个项目重复部署。

### 方式 B：GitHub Actions + Wrangler（已附带）

仓库包含 [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)，推送到 `main` 或手动触发时：

1. 使用 `actions/checkout@v4` 并设置 `submodules: recursive`。
2. 使用 `peaceiris/actions-hugo@v3` 安装 `HUGO_VERSION: "0.172.4"` 的 **Extended** 版。
3. 执行 `hugo --gc --minify --baseURL "$SITE_URL"` 构建。
4. 若已配置 Cloudflare 凭据，则用 `cloudflare/wrangler-action@v3` 执行 `pages deploy public --project-name=hugo-papermod-blog --branch=main`。

首次使用前：

- 在 Cloudflare 创建名为 `hugo-papermod-blog` 的 Pages 项目（Direct Upload 即可）。
- 在 GitHub 仓库 Settings → Secrets and variables → Actions 添加：
  - `CLOUDFLARE_API_TOKEN`：具有 Cloudflare Pages 编辑权限的 API Token
  - `CLOUDFLARE_ACCOUNT_ID`：Cloudflare 账户 ID
- 在 Variables 中添加 `SITE_URL`（例如 `https://blog.example.com/`）；未设置时使用占位域名构建。

没有配置 Cloudflare 凭据时，工作流仍会完成 Hugo 构建验证，但会跳过部署步骤，不会让首次提交显示失败。

### 其他平台

- **GitHub Pages**：将构建产物 `public/` 发布到 `gh-pages` 分支或使用 Pages 的 GitHub Actions 部署；同样需要 `submodules: recursive` 与 `HUGO_VERSION`。
- **Vercel**：Framework Preset 选择 Hugo，Build Command `hugo --gc --minify`，Output Directory `public`，环境变量设置 `HUGO_VERSION=0.172.4`；确保仓库已包含子模块内容或在构建命令前执行 `git submodule update --init --recursive`。

## 维护主题

主题固定在 `themes/PaperMod` 子模块中，更新时：

```bash
cd themes/PaperMod
git fetch --tags
git checkout <新的稳定 tag>
cd ../..
git add themes/PaperMod
git commit -m "chore: bump PaperMod"
```

升级后运行 `hugo --gc --minify` 并检查页面。**不要直接修改 `themes/PaperMod` 内的任何文件**；需要调整模板或样式时，在根目录 `layouts/` 或 `assets/css/extended/` 新增覆盖文件。

## 许可与致谢

- 主题：[adityatelange/hugo-PaperMod](https://github.com/adityatelange/hugo-PaperMod)
- 静态站点生成器：[Hugo](https://gohugo.io/)
- 示例文章与站点内容由本仓库作者维护。
