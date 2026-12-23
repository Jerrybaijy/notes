---
title: tldr-pages
author: Jerry.Baijy
tags:
  - dev
  - manual
  - utility
---

# Overview

[**tldr pages**](https://tldr.sh/)（Too Long; Didn't Read），是一个社区维护的**命令行工具精简帮助文档**项目，定位是传统 [man-db](man-db.md) 手册的轻量补充，旨在提供比传统 man-db 页面更简洁、更实用的命令帮助信息。

> [Docs](https://tldr.sh/tlrc/)
>
> [GitHub Repo](https://github.com/tldr-pages/tldr)

# Install

使用 [pipx](pipx.md) 安装 tldr

```bash
pipx install tldr
tldr -v
```

# Quickstart

```bash
pipx [-option] <utility-name>
```

```bash
pipx -L zh man
# 以中文显示 man 命令的手册
```

# 常用命令

```bash
# 查看命令的精简示例
tldr tar

# 查看子命令
tldr git checkout

# 更新本地缓存
tldr --update

# 列出当前平台可用页面
tldr --list

# 搜索关键词
tldr --search "archive"

# 指定平台
tldr --platform linux tar

# 指定语言
tldr -L zh tar
```

