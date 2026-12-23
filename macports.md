---
title: macports
author: Jerry.Baijy
tags:
  - dev
  - package-manager
  - macos
  - unix
---

# Overview

[**MacPorts**](https://www.macports.org/) 是一个开源的包管理器，用于在 [Mac](macos.md) 上编译、安装、升级和管理开源软件。

> [Macports Docs](https://guide.macports.org/)

MacPorts 与 [Homebrew](homebrew.md) 对比，两个功能相似但哲学相反：

| 维度     | MacPorts                   | Homebrew                         |
| -------- | -------------------------- | -------------------------------- |
| 安装位置 | `/opt/local`               | `/opt/homebrew`（Apple Silicon） |
| 依赖策略 | 自己编译一套，不依赖系统库 | 尽量复用系统已有库               |
| 安装速度 | 偏慢（常从源码编译）       | 快（多用预编译 bottle）          |
| 隔离性   | 强，不污染系统             | 弱一些，与系统耦合较紧           |
| 流行度   | 较小众                     | Mac 上的主流选择                 |

一句话：**Homebrew 省心快，MacPorts 干净稳**。大多数教程默认你用 Homebrew；只有当你需要强隔离、要装一些 Homebrew 里没有的冷门/科学计算包，或者系统版本比较老时，才倾向选 MacPorts 。

# Install

1. 安装 [Xcode CLT](xcode-clt.md)

2. 下载 [MacPorts 官方安装包](https://www.macports.org/install.php)并安装

3. 验证

    ```bash
    port version
    ```