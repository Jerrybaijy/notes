---
title: github-actions
author: Jerry.Baijy
tags:
  - dev
  - github
  - dev-ops
  - ci-cd
---

# Overview

[**GitHub Actions**](https://github.com/features/actions) 是 [GitHub](github.md) 内置的 **CI/CD** 工具。

> [GitHub Actions Docs](https://docs.github.com/zh/actions)

# GitHub Actions 基础示例

```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  # 构建阶段
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "18"

      - name: Install Dependencies
        run: npm install

      - name: Build Application
        run: npm run build

      - name: Upload Build Artifacts
        uses: actions/upload-artifact@v4
        with:
          name: build-dist
          path: dist/

  # 测试阶段
  test:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "18"

      - name: Download Build Artifacts
        uses: actions/download-artifact@v4
        with:
          name: build-dist

      - name: Install Dependencies
        run: npm install

      - name: Run Tests
        run: npm test

  # 部署阶段
  deploy:
    runs-on: ubuntu-latest
    needs: test
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Download Build Artifacts
        uses: actions/download-artifact@v4
        with:
          name: build-dist

      - name: Deploy to Server
        run: scp -r dist/ user@server:/var/www/html
        env:
          SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}

      - name: Clean Up Artifacts
        run: rm -rf dist/
```

# 推送至云服务器并部署

> 此部分参考自 [medi-chatbot-full-stack](https://www.youtube.com/watch?v=KnoVFU0yCUc&list=PLkz_y24mlSJa5JQCRA519psvRqTMqxvMv&index=13) 项目

## 源代码

- `Dockerfile`
- `.github/workflows/cicd.yaml`

## 云服务器

- 创建实例
    - 升级 `apt`
    - 安装 Docker
- 创建镜像仓库：用来存储 Docker Image

## GitHub

### 创建 Self-hosted Runner

- 远程仓库 > `Settings` > `Actins` > `Runners`
- 新建自托管：`New self-hosted runner`
- 在云服务虚拟机实例中执行 GitHub 推荐的命令，详见具体页面，以连接到 GitHub。

### 第三方

- 远程仓库 > `Settings` > `Secrets and variables` > `Actions`
- 创建各种密钥变量
    - 云服务器
    - 云服务器镜像仓库
    - 源代码的环境变量

# 下载构建产物

GitHub Actions 构建产物下载链接的有效期仅有10分钟，而且不适合迅雷那种多线程下载，如果构建产物体积比较大，应使用 [AzCopy](azcopy.md) 进行下载。

# 相关条目

- [AzCopy](azcopy.md)