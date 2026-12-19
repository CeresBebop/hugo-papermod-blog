---
title: "你好，世界：用 Hugo + PaperMod 搭建中文技术博客"
date: 2026-12-19T10:00:00+08:00
lastmod: 2026-12-19T10:00:00+08:00
draft: false
author: "Ceres"
summary: "从零搭建一个高性能、极简风格的中文技术博客：配置要点、写作约定与部署方式。"
description: "记录 Hugo + PaperMod 博客的初始化配置、中文写作约定、本地预览和 Cloudflare Pages 部署流程。"
slug: "hello-world"
weight: 1
tags: ["Hugo", "PaperMod", "静态站点", "博客搭建"]
categories: ["工程实践"]
series: ["博客搭建"]

# 按需加载：只有设为 true 的文章才会引入 KaTeX / Mermaid 资源。
math: true
mermaid: true

# 默认分享封面留空占位：将图片放入本目录（例如 cover.png），再取消注释并填写：
# cover:
#   image: "cover.png"
#   alt: "文章封面"
#   caption: "可选说明"
#   relative: true

ShowToc: true
TocOpen: false
ShowReadingTime: true
ShowWordCount: true
ShowCodeCopyButtons: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowShareButtons: false
comments: true
robotsNoIndex: false
searchHidden: false
---

这是博客的第一篇文章，也是一份可以照着复现的搭建记录。目标很简单：**加载快、读起来舒服、写起来不折腾**。

## 为什么是 Hugo + PaperMod

- **构建快**：Hugo 把 Markdown 直接编译成静态 HTML，没有运行时数据库。
- **依赖少**：PaperMod 原生支持暗黑模式、目录、阅读时间、代码复制和 Fuse.js 本地搜索。
- **部署轻**：产物是一组静态文件，可以直接交给 Cloudflare Pages、GitHub Pages 或 Vercel。
- **可迁移**：所有配置和内容都在自己的 Git 仓库里，主题通过 Git Submodule 固定版本。

> 好的个人站点，不是功能堆出来的，而是让作者愿意持续写下去。

## 目录结构与写作约定

文章默认使用 **Page Bundle**：每篇文章一个目录，正文命名为 `index.md`，图片放在同一目录。这样本地预览、RSS 和部署后的图片路径保持一致。

```text
content/
└── posts/
    └── hello-world/
        ├── index.md
        └── cover.png        # 需要封面时再放入
```

几个容易忽略的配置点：

1. 首页输出 JSON，搜索页才能读取到索引：`outputs.home` 包含 `JSON`。
2. 中文需要开启 `hasCJKLanguage: true`，否则字数和阅读时间会按英文单词切分。
3. 分页使用 `pagination.pagerSize`，不要使用已经废弃的 `paginate`。
4. 搜索页和归档页通过 `robotsNoIndex: true` 避免被搜索引擎收录。
5. 主题文件保持只读，所有覆盖放在根目录的 `layouts/` 和 `assets/`。

按 <kbd>Ctrl</kbd> + <kbd>K</kbd> 只是这里的按键示例；站内搜索请点击顶部导航的「搜索」。

<details>
<summary>展开查看：如何添加一篇新文章</summary>

在站点根目录执行：

```bash
hugo new content posts/my-new-post/index.md
```

编辑生成的 `index.md`，把 `draft` 改为 `false`，然后运行 `hugo server -D` 预览。

</details>

## 一段代码，以及一键复制

PaperMod 会在文章页为每个代码块添加复制按钮，不需要引入额外脚本：

```javascript
// 根据当前主题选择 Mermaid 主题色，与 PaperMod 的暗黑模式保持一致
const isDark = () => document.body.classList.contains("dark");

async function renderDiagram() {
  const theme = isDark() ? "dark" : "default";
  await mermaid.initialize({ startOnLoad: false, theme });
  await mermaid.run({ querySelector: ".mermaid" });
}
```

代码块由 Hugo 内置 Chroma 高亮（`markup.highlight.noClasses: false`），主题已自带 Catppuccin 配色；不要额外引入 highlight.js。

## 按需加载：数学公式与 Mermaid

普通页面不会加载任何公式或图表脚本。只有 Frontmatter 中设置 `math: true` 时，才会引入 KaTeX；设置 `mermaid: true` 时，才会引入 Mermaid。

行内公式示例：$e^{i\pi} + 1 = 0$。

块级公式示例：

$$
\operatorname{KL}(P \parallel Q) = \sum_{x} P(x)\log\frac{P(x)}{Q(x)}
$$

Mermaid 流程图示例：

```mermaid
flowchart LR
    A["写作 Markdown"] --> B["Hugo 构建"]
    B --> C["PaperMod 静态页面"]
    C --> D["Cloudflare Pages"]
```

切换右上角的明暗主题时，Mermaid 会监听 `document.body` 的 `dark` 类变化，自动以对应的 `theme` 重新渲染。

## 搜索、评论与统计

- **搜索**：Fuse.js 在浏览器本地检索 `index.json`，中文场景开启 `ignoreLocation: true` 并适当放宽 `threshold`。
- **评论**：Giscus 通过 `layouts/partials/comments.html` 覆盖接入，配置集中在 `hugo.yaml` 的 `params.giscus`。目前留空并关闭，填好仓库信息后把 `enabled` 改为 `true` 即可。
- **统计**：`params.analytics` 预留 Cloudflare Web Analytics 与 Umami 开关，默认关闭，不影响本地预览。

## 部署到 Cloudflare Pages

1. 在 Cloudflare Pages 连接 GitHub 仓库。
2. Framework preset 选择 **Hugo**，构建命令填 `hugo --gc --minify --baseURL "$CF_PAGES_URL"`，输出目录填 `public`。
3. 在环境变量中设置 `HUGO_VERSION`（与本地验证版本一致），构建时务必拉取 Submodule。
4. 绑定自定义域名后，把 `hugo.yaml` 中的 `baseURL` 改为正式域名。

```yaml
# .github/workflows/deploy.yml 的关键步骤（Cloudflare Pages）
- uses: actions/checkout@v4
  with:
    submodules: recursive
- uses: peaceiris/actions-hugo@v3
  with:
    hugo-version: "0.172.4"
    extended: true
- run: hugo --gc --minify
```

## 下一步

博客的骨架已经搭好。接下来只需要做三件事：

1. 把 `hugo.yaml` 里的站点域名、作者和社交链接换成你自己的信息。
2. 在 `content/posts/` 下用 Page Bundle 持续写作。
3. 在需要时填入 Giscus、统计和站点图标配置。

保持好奇，持续构建。下一篇见。
