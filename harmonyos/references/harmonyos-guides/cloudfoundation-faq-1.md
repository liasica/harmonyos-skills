---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-1
title: 使用云存储上传文件失败，提示“404:Product does not exist”
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 云存储 > 使用云存储上传文件失败，提示“404:Product does not exist”
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:27+08:00
doc_updated_at: 2026-03-19
content_hash: sha256:63a4f701b1edaf971eb68737b26243995ba922a67c9665e538d29bed28d5c05a
---

**问题现象**

使用云存储上传文件失败，HiLog提示“404:Product does not exist”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/nSjEzGAnQwOuLs2LGp5I2g/zh-cn_image_0000002840625853.png?HW-CC-KV=V1&HW-CC-Date=20261225T000027Z&HW-CC-Expire=31536000000&HW-CC-Sign=638E93E3F34BDFF6B2671344808819BE033090D1FC10BA5E92B8E93DEEDCB58B)

**解决措施**

此错误由云存储服务端返回，原因是云存储服务未开通。请[开通云存储服务](cloudfoundation-enable-storage.md)。
