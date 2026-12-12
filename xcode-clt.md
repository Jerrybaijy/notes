---
title: xcode-clt
author: Jerry.Baijy
tags:
  - dev
  - apple
  - macos
  - xcode
---

# Overview

[**Xcode CLT**](https://developer.apple.com/documentation/xcode/command-line-tools)（Xcode Command Line Tools）是 [Xcode](xcode.md) 的命令行工具。

# Install

> [Installing the command-line tools](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools)

```bash
xcode-select --install
```

```bash
# 验证
xcode-select -p

# 输出以下内容意味着安装成功
/Library/Developer/CommandLineTools
```