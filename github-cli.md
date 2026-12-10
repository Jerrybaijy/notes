---
title: github-cli
author: Jerry.Baijy
tags:
  - dev
  - github
  - cli
---

# Overview

[**GitHub CLI**](https://cli.github.com/) 是 [GitHub](github.md) 的命令行工具。

> [GitHub CLI Docs](https://docs.github.com/zh/github-cli)
>
> [GitHub CLI Reference](https://cli.github.com/manual/)

# Install

> [GitHub CLI Installation](https://github.com/cli/cli#installation)

## Windows

```bash
winget install --id GitHub.cli
gh --version
```

# Quickstart

1. 已安装 GitHub CLI

2. 网络配置

    1. GitHub CLI 并不能像 Git 那样在配置文件中设置网络代理，需要每次使用时，先在 Bash 窗口临时声明环境变量（端口号换成正在使用的代理软件的端口号）

        ```bash
        export HTTPS_PROXY=http://127.0.0.1:7897
        ```

    2. 然后再进行连接 GitHub 的具体操作

3. 登录

    ```bash
    gh auth login
    ```

    > [!CAUTION]
    >
    > `Authenticate Git with your GitHub credentials?` 要输入 `No`，否则会让 GitHub CLI 接管 Git 中 GitHub 的凭证，由于网络代理原因，会很麻烦。

4. 每次新开专属窗口，临时声明 `HTTPS_PROXY` 环境变量的值。