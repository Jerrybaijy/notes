---
title: macos-iso-builder
author: Jerry.Baijy
tags:
  - os
  - macos
  - macos-iso-builder
---

# Overview

[**macos-iso-builder**](https://github.com/LongQT-sea/macos-iso-builder) 是一个开源的 [macOS](macos.md) 构建工具（已 fork 到[私人 GitHub 仓库](https://github.com/Jerrybaijy/macos-iso-builder)），它借助 [GitHub Actions](github-actions.md) 从苹果官方服务器直接拉取 macOS 安装器并打包成可引导的 ISO / DMG 镜像。

# Quickstart

1. 将源代码仓库 fork 至私人 GitHub 仓库
2. 启动 GitHub Actions
3. 左侧边栏选择对应工作流
4. 点击 `Run workflow`
    1. 选择镜像版本
    2. 选择镜像格式
    3. 点击菜单底部的 `Run workflow`，开始构建。
5. 构建完整镜像约1小时
6. 构建完成后点击工作流，进入工作流页面。
7. 使用 [AzCopy](azcopy.md) 下载 GitHub Actions 的构建产物。