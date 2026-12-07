---
title: rclone · 个人工程资料同步
aside: false
sidebar: false
---

# rclone · 个人工程资料同步

这是由 [keil101er](https://github.com/keil101er) 维护的个人桌面应用配置，使用开源工具 [rclone](https://rclone.org/) 将选定的工程源码和学习笔记从 Ubuntu 更新到本人指定的 Google Drive 文件夹，供本人在 ChatGPT 项目中查阅。此配置仅供维护者自用。

## 如何更新

维护者在本机通过 Google 授权后，Ubuntu 定时比较选定文件与云端副本。新增或内容有变化的文件会上传；本地移除文件时，已有云端副本会保留。阅读本说明无需登录。

## 为什么申请 Drive 权限

目标文件夹和部分文件已由其他工具创建。为了比较和更新这些已有文件，客户端申请 Google Drive 完整读写权限。日常更新脚本将写入范围限定在配置好的工程资料目录。

[阅读隐私政策](./privacy.html) · [联系维护者](https://github.com/keil101er/my-blog/issues)
