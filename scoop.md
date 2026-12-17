---
title: win-scoop
author: Jerry.Baijy
tags:
  - dev
  - package-managers
  - windows
---

# Overview

[**Scoop**](https://github.com/ScoopInstaller/Scoop/wiki) 是一个开源的 Windows 包管理器。

Scoop 的设计哲学是**“轻量、绿色、非侵入式”**。

- **无弹窗，无全家桶**：安装软件时，没有安装程序界面，没有“下一步”，更没有捆绑软件。
- **非管理员权限**：默认安装在 `C:\Users\<username>\scoop` 下，不需要 UAC 管理员授权，不会污染系统的 `C:\Program Files`。
- **不污染系统**：默认安装在 `C:\Users\<username>\scoop` 下，绿色版本便携，不产生注册表，卸载干净。
- **自动处理环境变量**：安装完编译器（如 Python, Go, Node.js）后，它会自动把路径挂载到 `shims` 文件夹并加入 PATH，你开箱即用。
- **版本切换极其简单**：通过 `scoop reset` 命令，你可以秒级在不同版本的 Java 或 Node.js 之间切换。

# Install

> [安装 Scoop](https://github.com/ScoopInstaller/Scoop/wiki/Quick-Start)

- 开启稳定的科学上网

- 以**非管理员**身份打开 Powershell：

  ```powershell
  # PowerShell 临时授权
  Set-ExecutionPolicy Bypass -Scope Process

  # 安装
  irm get.scoop.sh | iex
  ```

- 重启终端

  ```bash
  # 查看版本
  scoop -v
  # 查看已安装软件
  scoop list
  ```

# Uninstall

```bash
scoop uninstall scoop
rm -rf ~/scoop
```

# Quickstart

- Install

- 添加 Bucket

  ```bash
  scoop bucket add extras
  scoop bucket add scoopcn https://github.com/scoopcn/scoopcn.git
  scoop bucket add dorado https://github.com/chawyehsu/dorado.git
  ```

- 搜索软件

  ```bash
  scoop search <app-name>
  ```
  
- 安装软件

  ```bash
  scoop install <app-name>
  ```

# Bucket

建议 Scoop 桶组合保持在3-4个即可，太多会影响 `scoop search` 的速度。

```bash
# 添加
scoop bucket add <bucket> [bucket-dir]
scoop bucket add scoopcn https://github.com/scoopcn/scoopcn.git

scoop bucket list
```

| Bucket   | 来源                                      | 地区                                         | 添加命令                                           | 用途                                 |
| :------- | :------------------------------------------------- | :----------------------------------- | ------------------------------------ | ------------------------------------ |
| `main`   | 官方 | 国外 | `scoop bucket add main` | 默认主仓库，开发工具、命令行软件为主 |
| `extras` | 官方                        | 国外                        | `scoop bucket add extras`                          | 官方扩展库，大量 GUI 软件、常用工具  |
| `scoopcn`     | 第三方 | 国内 | `scoop bucket add scoopcn https://gitee.com/scoop-installer/scoopcn` | 国内软件镜像 / 合集，如 WPS、腾讯会议、向日葵等     |
| `dorado`      | 第三方 | 国内 | `scoop bucket add dorado https://github.com/chawyehsu/dorado` | 中文用户维护，收录大量国内常用软件、绿色版 / 便携版 |
| `scoopet`     | 第三方 | 国内 | `scoop bucket add scoopet https://github.com/ivaquero/scoopet` | 学术科研、办公、国产软件等                          |
| `scoop-zapps` | 第三方 | 国内 | `scoop bucket add scoop-zapps https://gitee.com/scoop-installer/scoop-zapps` | 国产软件、工具、便携应用合集                        |
| `Extras-CN`   | 第三方 |  | `scoop bucket add Extras-CN https://github.com/Scoopforge/Extras-CN` | 面向中文用户的 Extras 扩展库                        |
