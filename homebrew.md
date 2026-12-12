---
title: homebrew
author: Jerry.Baijy
tags:
  - dev
  - package-managers
  - linux
  - macos
  - wsl
---

# Overview

[**Homebrew**](https://brew.sh/zh-cn/) 是 macOS、Linux 和 WSL 上的软件包管理器。

# Install

## Apple Silicon 芯片

[Homebrew 官方脚本](https://brew.sh/zh-cn/)安装：

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew --version
```

## Intel 芯片

1. [Homebrew 官方脚本](https://brew.sh/zh-cn/)不支持 Intel 芯片的 macOS
2. 通过第三方开源仓库安装 Homebrew

    ```bash
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/itsmaclol/homebrew-intel/HEAD/install.sh)"
    brew --version
    ```
    