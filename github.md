---
title: github
author: Jerry.Baijy
tags:
  - dev
  - git
  - github
  - dev-ops
  - ci-cd
---

# Overview

[**GitHub**](https://github.com/) 是用于构建软件的平台。

> [GitHub Docs](https://docs.github.com/zh)

# 身份验证

> [身份验证](https://docs.github.com/zh/authentication)

## 在浏览器中验证

## 使用令牌验证

1. 网页登录 GitHub；
2. 点击你的头像 > `Settings`；
3. 在左侧导航栏中，选择 `Developer settings`；
4. 在左侧导航栏中，选择 `Generate new token`；
5. 点击 `Tokens (classic)`；
6. 在下拉菜单中选择 `Generate new token (classic)`；
  1. `Note` 随便填，只是用于标记这个令牌想在哪用；
  2. `Expiration` 使用期限；
  3. 如果自己用，所有选项都打勾（实际经验只勾选 `repo` 大类也没影响目前使用）；
  4. 创建令牌，会得到令牌，注意令牌内容只能看见这一次；
7. 当在 Bash 中要求输入用户名密码时；
  1. 用户名依然是原来的用户名 `Jerrybaijy`；
  2. 密码用令牌代替；

## 使用 SSH 连接

> [将新的 SSH 密钥添加到GitHub帐户](https://docs.github.com/zh/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

1. 网页登录 GitHub
2. 点击你的头像 > `Settings`
3. 在左侧导航栏中选择 `SSH and GPG keys`
4. 点击 `New SSH key`
5. 添加 SSH 公钥并保存
6. 在终端通过 SSH 连接 GitHub

# Remote Repo

## 网页端创建 Remote Repo

1. GitHub 网页点击 `+`，选择 `New repository`
2. `Repository name`
    1. 仓库名称尽量与本地项目根目录同名，便于管理；
    2. 填写小写连字符文件名；
3. `Choose visibility *` 选 `Public`；
4. 不要在这里创建 `README.md`，否则本地无法直接 `push`；
5. 点击 `Create Repository` 创建仓库。

## 修改 Remote Repo 名称

- **改名**：仓库导航栏 > `Settings` > `Repository name`
- **改地址**：GitHub 改完项目名称后，仓库地址自动更改。
- **本地仓库**：移除旧仓库，重新添加远程地址，重新关联 `main` 分支。

# 存储库限制

> [GitHub 官方关于存储库大小的限制](https://docs.github.com/zh/repositories/working-with-files/managing-large-files/about-large-files-on-github)

## 单个文件

- 推荐小于 50MB，阻止超过 100MB 的单个文件。
- 超过 100MB 的单个文件应使用 LFS。
- 通过浏览器将文件添加到存储库，该文件不得大于 25 MiB。

## 存储库

- 理想情况下小于 1 GB，强烈建议小于 5 GB。

## 历史经验

- 单次推送总大小达到 1.17GB

# FAQ

## 下载文件

在 Linux 中从 GitHub 上下载特定文件

```bash
curl -O https://raw.githubusercontent.com/$USER/$REPO/$BRANCH/$PATH_TO_FILE
# eg：同时下载两个，可同时使用两个 -O 下载两个文件
curl -O https://raw.githubusercontent.com/Jerrybaijy/it-notes/main/devops/docker/docker.md
```

## 使用 Web VSCode 查看代码

在 GitHub 中查看代码时，可通过将 URL 中的 `.com` 修改为 `.dev`，使用 Web VSCode 查看代码：

```
# 原地址
https://github.com/Jerrybaijy/blog-flak-sqlite-html

# Web VSCode 地址
https://github.dev/Jerrybaijy/blog-flak-sqlite-html
```

# 相关条目

- [GitHub CLI](github-cli.md)
- [GitHub Actions](github-actions.md)

