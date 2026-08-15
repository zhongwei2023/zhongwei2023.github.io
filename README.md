# Weizhong Huang 的个人主页与博客

基于 Astro 的静态网站，由 GitHub Pages 免费托管，部署地址：`https://zhongwei2023.github.io/`。

## 本地开发

```bash
npm install
npm run dev
```

浏览器打开终端提示的本地地址即可预览。

## 写一篇文章

在 `src/content/posts/` 下新建 `xxx.md`，文件头必须包含：

```yaml
---
title: '文章标题'
date: 2026-08-16
description: '一句话摘要'
tags: ['标签1', '标签2']
draft: false
---
```

写完正文后，本地运行 `npm run dev` 查看效果，满意后提交并推送。

## 发布

发布依赖两个条件：

1. GitHub 上存在名为 `zhongwei2023.github.io` 的公开仓库。
2. 仓库 Settings → Pages 中，发布源选择 “GitHub Actions”。

之后每次推送到 `main` 分支，GitHub Actions 都会自动构建并发布：

```bash
git add .
git commit -m "更新内容"
git push origin main
```

完整流程：

```bash
git init -b main
git add .
git commit -m "初始化个人主页"
git remote add origin git@github.com:zhongwei2023/zhongwei2023.github.io.git
git push -u origin main
```
