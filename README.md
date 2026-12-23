# CHI_3 的小窝 · 编辑指南

网站：https://chi3ccb.github.io
可视化后台（发博客、改主页、改公告）：https://app.pagescms.org

## 改哪里

| 想改什么 | 改哪个文件 |
|---|---|
| 主页内容 | `index.md`（Markdown，写在注释下面） |
| 写新博客 | 在 `_posts/` 新建 `年-月-日-英文短名.md`，格式见下 |
| 站名、站点描述 | `_config.yml` 的 `title` / `description` |
| 颜色、字号、圆角 | `assets/style.css` 顶部 `:root` 变量 |
| 导航栏、页脚 | `_layouts/default.html` |
| BOT 公告 | 在 Pages CMS 的「BOT公告」里改；Mac 每 10 分钟只把 AstrBot 的新公告追加进来，不覆盖网站上的修改，也不同步回 AstrBot |

## 新博客格式

文件名：`_posts/2026-12-24-my-first-post.md`（日期-英文短名，短名会出现在网址里）

```markdown
---
title: "文章标题"
date: 2026-12-24
tags: [标签一, 标签二]
---

正文从这里开始，Markdown 格式。

## 二级标题

段落之间空一行。**加粗**，[链接](https://example.com)，图片 ![说明](图片地址)。
```

图片放 `assets/img/` 文件夹，引用写 `/assets/img/文件名.png`。

## 发布流程

改完提交（Commit）后，GitHub Pages 约一分钟自动重新构建，刷新网站即可。
在 github.dev 里改完，左侧源代码管理面板填一句说明，点提交并推送。
