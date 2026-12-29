# 宇宙回声

一个适合 GitHub Pages 的轻量个人博客，文章使用 Markdown 保存，支持两级分类、关键词标签、搜索、归档和独立阅读页。

## 本地运行

```bash
npm run build
npm run dev
```

打开 http://localhost:4173 。新增文章可以打开 `/write.html`，下载 Markdown 文件后放进与分类对应的 `posts/` 子文件夹，再运行 `npm run build`。

## 写文章和分类

打开 `/write.html`，填写一级分类、可选的二级分类和关键词标签，再下载 Markdown 文件。以学习笔记 `posts/学习笔记/2026-10/2026-10-21-transformer.md` 为例。

```md
---
title: Transformer 阅读笔记
date: 2026-10-21
category: 学习笔记/NLP
summary: 记录注意力机制的核心思路。
tags: Transformer, 注意力机制, 论文阅读
---

# Transformer 阅读笔记

这里写正文。
```

`category` 写成 `一级分类/二级分类`；二级分类可省略，例如 `category: 随笔`。归档页会先显示一级分类，选中后显示对应的二级分类。`tags` 是多个自由关键词，用英文逗号隔开，也能被搜索。

网页按文章的 `category` 字段归档。文件夹按下表组织，`YYYY-MM` 取自文章的 `date`。

| 一级分类 | 存放目录 |
| --- | --- |
| 学习笔记 | `posts/学习笔记/YYYY-MM/` |
| 论文 | `posts/论文/YYYY-MM/` |
| 随笔 | `posts/随笔/` |

例如，TranCLR 的分类为 `category: 论文`，文件放在 `posts/论文/2026-12/2026-12-29-TranCLR.md`。构建脚本递归读取 Markdown 文件。文章链接由文件名决定，移动目录时保留文件名即可沿用原链接。

学习笔记和论文的配图放在根目录 `assets/`，在年月文件夹内用 `../../../assets/图片名` 引用。构建脚本会将其转换为网页使用的 `assets/图片名`。

## 上传 Markdown

打开 [GitHub 仓库的 posts 文件夹](https://github.com/Hamster-zc/Hamster-zc.github.io/tree/main/posts)，进入对应目录（如 `学习笔记/2026-12` 或 `论文/2026-12`），点击 **Add file → Upload files**，选择下载的 `.md` 文件，点击 **Commit changes**。新月份可先用 **Add file → Create new file** 在相应路径下创建文章。稍等 [Actions](https://github.com/Hamster-zc/Hamster-zc.github.io/actions) 部署完成，博客就会显示新文章。

如果从本地上传，按上表将文章放入 `C:\ZC\Blog\posts` 下的对应文件夹，再运行以下命令。

```bash
npm run build
git add posts generated/posts.json
git commit -m "Add a post"
git push
```

## 发布到 `xxx.github.io`

1. 在 GitHub 新建名为 `你的用户名.github.io` 的公开仓库。
2. 把本项目文件上传到仓库根目录。
3. 在仓库的 **Settings → Pages** 中选择 **GitHub Actions**。
4. 之后每次推送，Actions 会重新生成 `generated/posts.json` 并发布。

博客地址是 `https://你的用户名.github.io/`。如果仓库使用别的名字，地址通常会多一个仓库名路径，本项目也支持这种相对路径部署。
