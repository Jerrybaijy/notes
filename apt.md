---
title: apt
author: Jerry.Baijy
tags:
  - dev
  - package-manager
  - debian
  - ubuntu
  - linux
---

# Overview

[**Apt**](https://www.debian.org/doc/manuals/debian-handbook/sect.apt-get.zh-cn.html) 是 [Debian](debian.md) 系的主要包管理器，它是一个管理软件包的上层工具，是 [dpkg](dpkg.md) 的前端工具，简化了软件包的安装、升级、删除等操作。

**特点**：

- **自动处理依赖**：安装本地 `.deb` 包时，`apt` 会从系统已配置的软件源（包括 `.deb` 包内自动添加的源）下载并安装缺失的依赖。
- **触发软件源更新**：如果 `.deb` 包内嵌了软件源配置（如 Chrome 的包），`apt` 会识别并更新源信息。

# `apt`

## `apt`

[`apt`](https://manpages.debian.org/unstable/apt/apt.8.en.html)

```bash
# 更新软件包列表
sudo apt update

# 升级所有软件包
sudo apt upgrade
# 升级所有软件包，并且允许安装新的依赖包，同时自动删除不再需要的包
sudo apt full-upgrade

# 安装新软件包
sudo apt install <package_name>
# 安装本地软件包
sudo apt install path/to/package/<package_name>

# 查看已安装的软件包
apt list --installed

# 搜索软件包
apt search <package_name>

# 查看软件包信息
apt show <package_name>

# 删除已安装的软件包（保留配置文件）
sudo apt remove <package_name>
# 删除已安装的软件包（包括配置文件）
sudo apt purge <package_name>
# 删除不再需要的依赖包
sudo apt autoremove
```

# apt-get

[**apt-get**](https://www.debian.org/doc/manuals/debian-handbook/sect.apt-get.zh-cn.html) 是 APT 的传统命令行工具，偏脚本和底层操作；日常交互推荐 `apt`。它的设计目标是**稳定性和脚本兼容性**，语法较为严格。它用于从软件源安装、升级、删除和管理 `.deb` 包，并且能够处理包的依赖关系，通常与 `dpkg` 配合使用。

> [`apt-get`](https://manpages.debian.org/unstable/apt/apt-get.8.en.html)

- `apt-get` 的输出格式稳定，适合脚本解析（如 CI/CD 流水线）。
- `apt-get` vs `apt`
  - **`apt-get`** 提供更强的控制，适合脚本和系统管理员使用。
  - **`apt`** 是更现代化、更面向用户的工具，语法更简洁，通常在日常操作中推荐使用。

# AptCLI

> [AptCLI](https://wiki.debian.org/AptCLI)

# FAQ

## 清除指向 CD 光驱的 apt 下载源

- 当执行 `sudo apt update` 时，如果提示以下信息：

  ```bash
  E: 仓库 “file:/cdrom noble Release” 不再含有 Release 文件。
  N: 无法安全地用该源进行更新，所以默认禁用该源。
  N: 参见 apt-secure(8) 手册以了解仓库创建和用户配置方面的细节。
  ```

  ```
  Error: The repesitory 'cdrom://[Debian GNU/linux 13.8.0 _Trixte OfficialL amd64 DVD Binary-1 with firmuare 20261121-09:47] trixie Release' does not have a Release file.
  ```

- 表明系统无法从指定的仓库（`file:/cdrom noble Release`）获取 `Release` 文件，因此该源被禁用。这通常发生在你尝试从一个无效或不可用的源更新软件仓库。

- 使用 `nano` 打开 `/etc/apt/sources.list` 文件，检查是否有指向 `file:/cdrom` 的源。

  > [!CAUTION]
  >
  > 只有 root 用户或 sudo 组用户有权限

  ```bash
  sudo nano /etc/apt/sources.list
  ```

  ```
  deb cdrom:[Debian GNU/linux 13.8.0 _Trixte OfficialL amd64 DVD Binary-1 with firmuare 20261121-09:47]/ trixie contrib main non-free-firmuare
  ```

- 如果发现 `file:/cdrom` 相关的行，可以将其注释掉或删除，然后保存。

- 重新更新。

## 修改 apt 下载源镜像

可将 apt 下载源设置为国内镜像。

- **Ubuntu**：
  
    - 源文件：`/etc/apt/sources.list.d/ubuntu.sources`
    
        ```
        Types: deb
        URIs: http://us.archive.ubuntu.com/ubuntu/
        Suites: resolute resolute-updates resolute-backports
        Components: main restricted universe multiverse
        Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
        
        Types: deb
        URIs: http://security.ubuntu.com/ubuntu/
        Suites: resolute-security
        Components: main restricted universe multiverse
        Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
        ```
    
    - 将第一个 url 修改为清华镜像：`https://mirrors.tuna.tsinghua.edu.cn/ubuntu/`
    
        ```
        Types: deb
        URIs: https://mirrors.tuna.tsinghua.edu.cn/ubuntu/
        Suites: resolute resolute-u
        pdates resolute-backports
        Components: main restricted universe multiverse
        Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
        
        Types: deb
        URIs: http://security.ubuntu.com/ubuntu/
        Suites: resolute-security
        Components: main restricted universe multiverse
        Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
      ```

- **Debian**：
    - 源文件：`/etc/apt/sources.list`，下面是修改之后的内容：

        ```
        # deb cdrom:[Debian GNU/Linux 13.8.0 _Trixie_ - Official amd64 DVD Binary-1 with firmware 20261121-09:47]/ trixie contrib main non-free-firmware
        
        deb http://mirrors.tuna.tsinghua.edu.cn/debian/ trixie main non-free-firmware
        deb-src http://mirrors.tuna.tsinghua.edu.cn/debian/ trixie main non-free-firmware
        
        deb http://security.debian.org/debian-security trixie-security main non-free-firmware
        deb-src http://security.debian.org/debian-security trixie-security main non-free-firmware
        
        # trixie-updates, to get updates before a point release is made;
        # see https://www.debian.org/doc/manuals/debian-reference/ch02.en.html#_updates_and_backports
        deb http://mirrors.tuna.tsinghua.edu.cn/debian/ trixie-updates main non-free-firmware
        deb-src http://mirrors.tuna.tsinghua.edu.cn/debian/ trixie-updates main non-free-firmware
        ```
    
- **重新登陆验证生效**：

    ```bash
    sudo apt update
    ```
