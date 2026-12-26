# LucaFoundry

LucaFoundry 是 LucaClaw 的个人网站与公开写作项目，使用 Hugo + Stack 主题。

## 项目结构

```
LucaFoundry/
├── archetypes/          # 新建文章的默认模板
│   └── posts.md
├── assets/
│   └── scss/custom.scss # 自定义样式（中文字体等）
├── content/
│   ├── _index.md        # 首页
│   ├── posts/           # 正式文章
│   ├── projects/        # 个人项目
│   ├── about/           # 个人介绍
│   ├── categories/      # 五个文章分类的说明页
│   └── page/            # 归档、搜索等独立页面
├── layouts/
│   └── _partials/       # 覆盖主题的局部模板（当前用于去掉外部字体请求）
├── static/
│   └── images/          # 图片等静态资源
├── themes/
│   └── stack/           # Stack 主题 v4.0.4
├── hugo.toml            # 站点配置
├── .gitignore
└── README.md
```

## 写作方式

新建文章（自动套用 `archetypes/posts.md`）：

```bash
hugo new content posts/my-article.md
```

文章开头的固定头部：

```yaml
---
title: "文章标题"
date: 2026-12-26T10:00:00+08:00
draft: false
description: "一句话摘要"
categories: ["投资"]   # 可选：投资 / AI / 创造 / 阅读 / 生活
tags: ["标签"]
---
```

图片放在 `static/images/`，正文用 `![描述](/images/图片名.jpg)` 引用。

## 本地预览与构建

本机 Hugo 可执行文件在 `~/.workbuddy/binaries/hugo`；使用 Stack 主题编译样式需要 Dart Sass
（`~/.workbuddy/binaries/sass-tools/node_modules/.bin`），构建前把两者加入 PATH：

```bash
export PATH="$HOME/.workbuddy/binaries:$HOME/.workbuddy/binaries/sass-tools/node_modules/.bin:$PATH"
hugo server -D          # 本地预览 http://localhost:1313
hugo --minify           # 生成 public/
```

## 分类

站点设置了五个文章分类：投资、AI、创造、阅读、生活。分类页位于 `content/categories/`，在文章 front matter 的 `categories` 中填写对应名称即可归入。
