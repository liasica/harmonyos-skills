---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-1
title: 使用云存储上传文件失败，提示“404:Product does not exist”
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 云存储 > 使用云存储上传文件失败，提示“404:Product does not exist”
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:38+08:00
doc_updated_at: 2026-03-19
content_hash: sha256:98e8e011d1ef3c69a153c83504e55f6162a536da7df2e5fb048b55c5febf849e
---

**问题现象**

使用云存储上传文件失败，HiLog提示“404:Product does not exist”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/G3DI6wL0T-qPvkmkK8kURA/zh-cn_image_0000002829707965.png?HW-CC-KV=V1&HW-CC-Date=20261209T043838Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CA1F2B59EB1BA975E70080723AFE3873C95D6BA4B4A6C4CE0FBFFC1EDDAF159)

**解决措施**

此错误由云存储服务端返回，原因是云存储服务未开通。请[开通云存储服务](cloudfoundation-enable-storage.md)。
