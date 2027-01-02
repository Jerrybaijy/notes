---
title: openssh
author: Jerry.Baijy
tags:
  - dev
  - computer
---

# Overview

**SSH (Secure Shell)** 是一种加密的网络传输协议，用于在不安全的网络中为网络服务提供安全的传输层。

[**OpenSSH**](https://www.openssh.org/) 是 SSH 协议的**免费开源版本**。它是目前 Linux、Unix（包括 macOS）以及现代 Windows 系统中默认使用的 SSH 工具集。

> [OpenSSH Docs](https://www.openssh.org/manual.html)
>
> [关于 SSH - GitHub](https://docs.github.com/zh/authentication/connecting-to-github-with-ssh/about-ssh)

# Install

大多数系统默认提供。

- 客户端：`openssh-client`
- 服务端：`openssh-server`

## 安装 openssh-server

出于安全考虑，某些系统（如 Ubuntu Desktop）默认只安装 `openssh-client`，未安装 `openssh-server`，即只允许本机通过 SSH 连接其它机器，而不允许其它机器通过 SSH 连接本机。如果想在其它机器通过 SSH 连接本机，则需要自己在本机安装 `openssh-server`。下面以 Ubuntu Desktop 为例安装 `openssh-server`：

- 查看本机是否

    ```bash
    dpkg -s openssh-server
    # dpkg-query：package 'openssh-server' is not installed and no infomation is available
    # 此反馈说明本机未安装 openssh-server
    ```

- 安装 openssh-server

    ```bash
    sudo apt update
    sudo apt install openssh-server
    ```

- 验证

    ```bash
    dpkg -s openssh-server
    # Package: openssh-server
    # status: install ok installed
    # ...
    ```

# Quickstart

## 创建 SSH 密钥对

```bash
ssh-keygen
```

## 获取 SSH 公钥

```bash
cat ~/.ssh/id_ed25519.pub
```

## 使用公钥

### 登录平台

- 复制公钥内容，粘贴至平台公钥区域，如 Gitee。

- 登录 Gitee

    ```bash
    ssh -T git@gitee.com
    ```

### 登录服务器

- 使用 [`ssh-copy-id`](openssh.md#`ssh-copy-id`) 将公钥内容发送至 [Host](<network.md#获取自己的 IP>)。

    ```bash
    ssh-copy-id jerry@114.55.65.143
    ```
    
- 输入登录密码

- 使用 [`ssh`](openssh.md#`ssh`) 免密连接至 host。

# `ssh`

[`ssh`](https://man.openbsd.org/ssh) 用于通过 SSH 协议建立加密远程会话。

> [!TIP]
>
> [Host IP](<network.md#获取自己的 IP>)
>
> - 本地虚拟机使用客户机本机网卡 IP
> - 网络服务器使用公网 IP

```bash
ssh [option...] [user@]<host> [command]
# e.g.
ssh jerry@192.168.1.1
```

```bash
ssh [user@]<host>                  # 以 user 身份登录 host
ssh -p 2222 [user@]<host>          # 指定端口 2222
ssh -i ~/.ssh/id_ed25519 [user@]<host>  # 使用指定私钥文件
ssh [user@]<host> 'ls -l'          # 登录后单次执行命令，执行完断开

ssh -L [local-bind-address]:[local-port]:[remote-target-address]:[remote-target-port] [user@]<host>
ssh -L 5432:127.0.0.1:5432 jerry@47.105.211.205 # 将本地5432端口转发至远程主机的 127.0.0.1:5432 端口
```



# `ssh-keygen`

[`ssh-keygen`](https://man.openbsd.org/ssh-keygen) 是 OpenSSH 密钥生成工具。

## 基本命令

```bash
ssh-keygen
```

**命令结果**：

- 输入 passphrase （私钥密码）
  - 自己使用时，默认为空即可，否则以后每次 git pull /git push / 连服务器都要输密码。
  - 输入密码时终端不会显示任何字符。
  - 日常可以搭配 `ssh-agent` 缓存口令，不用每次敲密码。
  
- 这会在 `~/.ssh/` 目录生成一对 Ed25519 类型密钥对
    - **私钥**，`id_ed25519`，需妥善保管，不可泄露。
    - **公钥**，`id_ed25519.pub`，可公开，如配置到 GitHub 或者服务器。

## 完整命令

```bash
ssh-keygen -t <secret_type> -b 2048 -f ~/.ssh/<secret_key_name> -C <comment>
ssh-keygen -t rsa -b 2048 -f ~/.ssh/my_secret_key -C my-comment
```

**在以上代码中**：

- `ssh-keygen`：SSH 密钥生成的专用工具
- `-t rsa`：加密算法类型为 RSA
- `-b 2048`：指定 RSA 密钥的长度
- `-f ~/.ssh/my_secret_key`：
  - `~/.ssh/`，密钥存储路径
  - `my_secret_key`：密钥基础名称
- `-C my-comment`：
  - 给生成的公钥添加注释信息，注意 `C` 是大写。

# `ssh-copy-id`

## `ssh-copy-id`

[`ssh-copy-id`](https://manpages.debian.org/unstable/openssh-client/ssh-copy-id.1.en.html) 用于把本地 SSH 公钥上传到 [Host](<network.md#获取自己的 IP>) 的 `~/.ssh/authorized_keys`。

> [`ssh-copy-id` on GitHub](https://github.com/openssh/openssh-portable/blob/master/contrib/ssh-copy-id.1)

> [!CAUTION]
>
> `ssh-copy-id` 原本是一个独立脚本，[OpenBSD](https://www.openbsd.org/) 原生 base 系统没有 `ssh-copy-id`，后来很多 Linux 发行版打包进 openssh-client。

```bash
ssh-copy-id [option...] [user@]<host>
# e.g.
ssh-copy-id jerry@114.55.65.143
```

这会将公钥内容添加至 host 的 `~/.ssh/authorized_keys` 文件（如果没有此文件会自动创建）。

```bash
# 免密连接 host
ssh jerry@114.55.65.143

# 查看自己的公钥是否添加到 host
cat ~/.ssh/authorized_keys
```

## 常用命令

```bash
ssh-copy-id -p 2222 [user@]<host>          # 指定 host 端口
ssh-copy-id -i ~/.ssh/id_ed25519.pub [user@]<host>  # 指定要上传的公钥
```

# FAQ

## 防止自动断开连接

默认情况下，出于安全考虑，连接成功以后，几分钟无交互会断开连接。修改或创建本地 `~/.ssh/config` 文件：

```
Host 34.96.174.31
  ServerAliveInterval 30
  ServerAliveCountMax 6
```

## 远程主机标识已更改

当远程主机标识已更改（比如重装系统），使用密钥连接远程主机时，会出现如下错误：

```
jerry@PC-Jerry-2 MINGW64 ~
$ ssh root@47.115.210.245
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the ED25519 key sent by the remote host is
SHA256:tdHQdzhKytoWTrCVy13NAf3H7yC8M6T7vg/akR1tcqc.
Please contact your system administrator.
Add correct host key in /c/Users/jerry/.ssh/known_hosts to get rid of this message.
Offending ECDSA key in /c/Users/jerry/.ssh/known_hosts:16
Host key for 47.115.210.245 has changed and you have requested strict checking.
Host key verification failed.
```

这可能是由于服务器系统重装、SSH服务重新配置或服务器迁移导致的正常情况。您需要更新您本地计算机上存储的旧的主机密钥。根据错误信息，具体的操作步骤如下：

- 定位并删除旧的密钥记录

  错误信息指出有问题的ECDSA密钥位于您本地文件 `/c/Users/jerry/.ssh/known_hosts` 中的第16行。

  这个命令会自动从 `known_hosts`文件中移除IP地址 `47.115.210.245` 对应的所有密钥。

  ```bash
  ssh-keygen -R 47.115.210.245
  ```

- 删除以后，[重新连接](#登录服务器)即可。
