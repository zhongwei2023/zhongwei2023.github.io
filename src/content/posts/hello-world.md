---
title: '你好，这里是 Weizhong Huang'
date: 2026-08-16
description: '这个站点是个人主页与博客，用来沉淀学习笔记、科研记录与项目实践。'
tags: ['博客', '关于']
draft: false
---

这个站点由 GitHub Pages 免费托管，使用 Astro 构建。它的用途很简单：

1. 作为个人主页，展示教育背景、研究方向与项目。
2. 作为博客，记录 Agent 学习、科研笔记和复现实验。
3. 作为长期可维护的内容仓库，所有文章都用 Markdown 写作，历史记录跟着 Git 走。

## 怎么写一篇文章

在 `src/content/posts/` 目录新建一个 `.md` 文件，文件头写上固定字段：

```yaml
---
title: '文章标题'
date: 2026-08-16
description: '一句话摘要，会显示在列表和 RSS 中。'
tags: ['Agent', '学习计划']
draft: false
---
```

然后正常写 Markdown 正文。推送到 GitHub 后，网站会自动重新构建并发布。

## 后续计划

这里会逐步补充 Agent 开发、论文阅读、实验记录和方向调研的内容。
