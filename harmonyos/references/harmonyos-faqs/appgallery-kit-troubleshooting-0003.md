---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/appgallery-kit-troubleshooting-0003
title: 如何解决首次运行弹出两个隐私政策弹窗的问题
breadcrumb: FAQ > 应用服务开发 > 应用市场服务（AppGallery Kit） > 故障排查 > 如何解决首次运行弹出两个隐私政策弹窗的问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:06+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:93d1af78970e7673c14a12cc29ea89f4d0c418884c4ca57d7249971f1b7fea2c
---

## 问题现象

为应用做了隐私弹窗，本地运行是正常的，上架应用市场之后，下载安装首次打开会弹出两个隐私弹窗，是什么原因？

## 定位过程

根据问题描述，初步判断是重复设置了隐私弹窗，排查是否在应用市场设置隐私托管服务。

## 分析结论

应用内自定义了隐私弹窗并且在应用市场设置了隐私托管服务，导致首次安装时触发了两个隐私弹窗。

## 修改建议

方法一：关闭应用市场的隐私托管。

方法二：删除应用内自定义的隐私弹窗。
