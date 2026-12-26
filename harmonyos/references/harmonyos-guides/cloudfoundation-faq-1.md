---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-1
title: 使用云存储上传文件失败，提示“404:Product does not exist”
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 云存储 > 使用云存储上传文件失败，提示“404:Product does not exist”
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:54+08:00
doc_updated_at: 2026-03-19
content_hash: sha256:87511c8db51c92d1ae81ddb9ce23d89e34069fdd54d504d7f76582d216f10476
---

**问题现象**

使用云存储上传文件失败，HiLog提示“404:Product does not exist”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/y4mrzJyFTp2QH0zDeCDOjA/zh-cn_image_0000002843858721.png?HW-CC-KV=V1&HW-CC-Date=20261226T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=B49A1EF5E3A92FDE4EF4AF5009A9B7690A5B3E862E0E86FDE938D5DA0AA32D7D)

**解决措施**

此错误由云存储服务端返回，原因是云存储服务未开通。请[开通云存储服务](cloudfoundation-enable-storage.md)。
