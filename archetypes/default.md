---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: "{{ .Date }}"
lastmod: "{{ .Date }}"
draft: true
author: "Ceres"

# 摘要会用于列表页、搜索索引和 RSS 描述；建议用一两句话概括文章。
summary: ""
description: ""

# 文章固定链接中的 slug；留空时 Hugo 使用目录名。
slug: ""
weight: 0

# 分类与标签
tags: []
categories: []
series: []

# 按需加载：只有设为 true 时才引入 KaTeX / Mermaid。
math: false
mermaid: false

# 默认分享封面留空占位。把图片放入当前 Page Bundle 目录后，取消注释并填写：
# cover:
#   image: "cover.png"
#   alt: "文章封面"
#   caption: ""
#   relative: true

# 阅读体验
ShowToc: true
TocOpen: false
ShowReadingTime: true
ShowWordCount: true
ShowCodeCopyButtons: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowShareButtons: false
comments: true

# 搜索与收录
searchHidden: false
robotsNoIndex: false
---

在这里写正文。图片请放在本文件同目录，然后使用相对路径引用：

<!-- 示例：![图片说明](cover.png) -->
