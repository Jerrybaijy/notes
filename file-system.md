---
title: file-system
author: Jerry.Baijy
tags:
  - dev
  - computer
---

# Overview

# 文件名

- **命名规范**
    - 尽量使用英文命名
    - 完全用小写字母
    - 最好用连字符 `-` 而不是下划线 `_` 来分隔单词

- **大小写敏感**
    - **敏感**：Linux、Unix、Android、iOS
    - **不敏感**：Windows、macOS

- 名称以 `.` 开头的文件和目录为隐藏文件

# 路径

| 符号 |         名称         |                             备注                             |
| :--: | :------------------: | :----------------------------------------------------------: |
| `/`  |      路径分隔符      | `/`：Linux、Unix、Windows、macOS、Android、IOS、URL 等都支持<br />`\`：仅 Windows PowerShell 支持，且为默认 |
| `/`  |        根目录        | Unix-like：`/`<br />Windows PowerShell ：当前磁盘分区根目录，如 `C:\`<br />Windows GitBash：仅支持 `/`，为 Git Bash 的虚拟根目录 |
| `~`  | 当前用户的 home 目录 | `~` 是 shell 的符号<br />Unix-like：`/home/<username>`<br />Windows：`C:\Users\<username>`<br />环境变量 `$HOME` |
| `.`  |       当前目录       |               大多数情况都可以省略当前目录路径               |
| `..` |       上级目录       | Unix-like：支持<br />Windows GitBash：支持<br />Windows PowerShell：支持 |
| `-`  |    上一次工作目录    | Unix-like：支持<br />Windows GitBash：支持<br />Windows PowerShell：不支持 |
