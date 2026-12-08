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

- [gibMacOS](https://github.com/corpnewt/gibMacOS)：可通过执行 `gibMacOS.bat` 脚本下载 MacOS 镜像
- [QEMU](qemu.md)：可把下载的 MacOS 镜像从 dmg 转成 VMware 能直接用的 vmdk
- [OC4VM](oc4vm.md)：使用 VMware 安装 MacOS 系统