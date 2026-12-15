---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-1
title: 使用云存储上传文件失败，提示“404:Product does not exist”
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 云存储 > 使用云存储上传文件失败，提示“404:Product does not exist”
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:07+08:00
doc_updated_at: 2026-03-19
content_hash: sha256:c7577aef84f2140f28104c5b1f1119e63cd3674b77e958c7a495819d6b02ec22
---

**问题现象**

使用云存储上传文件失败，HiLog提示“404:Product does not exist”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/tFzSTH48S_mkvfBB4Ipjig/zh-cn_image_0000002834386071.png?HW-CC-KV=V1&HW-CC-Date=20261215T145807Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB497874596ADEFC72FE03B57417E419EB6CB43D3613C0B249A6DA319391DC63)

**解决措施**

此错误由云存储服务端返回，原因是云存储服务未开通。请[开通云存储服务](cloudfoundation-enable-storage.md)。
