---
title: macos
author: Jerry.Baijy
tags:
  - dev
  - os
  - macos
---

# Overview

MacOS 是苹果电脑的操作系统。

# 快捷键

## 系统

<!-- prettier-ignore -->

| 操作 | macOS 快捷键 |
| :---: | :---: |
| 显示/隐藏文件 | <kbd>Opt</kbd> + <kbd>Shift</kbd> + <kbd>.</kbd> |

# FAQ

## 显示隐藏文件

```bash
defaults write com.apple.finder AppleShowAllFiles -bool true
killall Finder
```

# 相关条目

- 镜像
    - [macos-iso-builder](macos-iso-builder.md)：构建 macOS 镜像的构建工具
    - [gibMacOS](https://github.com/corpnewt/gibMacOS)：可通过执行 `gibMacOS.bat` 脚本下载 MacOS 镜像**组件**
    - [Releases 聚合页](https://github.com/LongQT-sea/macos-iso-builder/releases)：这个页面会汇总各 Fork 最近的构建产物，可下载各种格式的镜像
    - [QEMU](qemu.md)：可将恢复镜像的格式由 `.dmg` 转换为 VMware 能直接用的 `.vmdk`