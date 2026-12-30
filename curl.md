---
title: curl
author: Jerry.Baijy
tags:
  - dev
  - utility
  - unix
  - shell
  - linux
---

# Overview

[**Curl**](https://curl.se/) 是一个用于与网络服务器进行数据交换的命令行工具。

> [Docs](https://curl.se/docs/)
>
> - [curl man page](https://curl.se/docs/manpage.html)

# Install

> [下载 curl](https://curl.se/download.html)

```bash
sudo apt install curl
curl --version
```

# 常用命令

```bash
# 简要帮助
curl --help

# 完整官方手册
curl --manual

# 系统 man 手册
man curl
```

# FAQ

## 下载文件

- 下载并显示文件内容

    ```bash
    curl http://example.com/file.txt
    ```

- 下载的文件，并按原文件名保存

    ```bash
    curl -O http://example.com/file.txt
    ```

- 下载的文件，并按指定路径和文件名保存

    ```bash
    curl -o myfile.txt http://example.com/file.txt
    ```

## 上传文件

- 上传文件

    ```bash
    curl -X POST -F "file=@myfile.txt" http://example.com/upload
    ```
