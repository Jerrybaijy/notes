---
title: dpkg
author: Jerry.Baijy
tags:
  - dev
  - package-manager
  - debian
  - linux
---

# Overview

[**dpkg**](https://www.debian.org/doc/manuals/debian-handbook/sect.manipulating-packages-with-dpkg.html) 是 [Debian](debian.md) 系用于管理软件包的底层工具。它用于安装、卸载、查询和管理 `.deb` 格式的包文件。dpkg 是一种更直接、低层次的工具，通常在没有网络连接的情况下使用，因为它不处理软件包的依赖关系（与 [apt](apt.md) 不同，apt 会自动解决依赖问题）。

- **特点**
    - **不处理依赖**：仅安装当前 `.deb` 包，如果缺少依赖会报错，并提示需要运行 `sudo apt install -f` 修复依赖，但不会自动安装依赖。
    - **不修改软件源**：即使 `.deb` 包内嵌了软件源配置（如 Chrome 的 `.deb` 包），dpkg 不会主动触发 apt 更新。

- **适合场景**
    - 手动调试依赖或需要直接操作包文件时

# `dpkg`

## `dpkg`

[`dpkg`](https://manpages.debian.org/unstable/dpkg/dpkg.1.en.html) 用于管理 Debian 的 package。

```sh
dpkg [option...] <command>
```

```sh
# 查看已安装的包
dpkg -l
# 查看是否安装了某个包
dpkg -l | grep <package>

# 查看包的 status
dpkg -s <package>

# 安装 deb 包
sudo dpkg -i <package>

# remove 包（保留配置）
dpkg -r <package>

# purge 包（不保留配置）
dpkg -p <package>
```