---
title: server
author: Jerry.Baijy
tags:
  - dev
  - server
  - computer
  - web
  - network
---

# Overview

# FAQ

## 服务器安全

- 禁用密码登录，只允许 SSH 密钥认证。
- SSH 私钥设置强密码
- 防火墙（iptables/firewalld/ 云厂商安全组）做来源 IP 白名单，只放行可信地址。
- 配置 fail2ban 这类工具拦截多次失败尝试