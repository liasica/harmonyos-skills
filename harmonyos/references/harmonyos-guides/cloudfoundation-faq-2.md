---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-2
title: 使用云存储上传文件失败，app日志提示“"state":65”，upload进程日志提示“403 Forbidden”
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 云存储 > 使用云存储上传文件失败，app日志提示“"state":65”，upload进程日志提示“403 Forbidden”
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:54+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:f69534e4afe6c1572ccee8947b330d34ed0ef3c83a2da4d016a26ba1d08b37be
---

**问题现象**

使用云存储上传文件失败，出现如下错误提示：

* app日志提示“"state":65”

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/ELFrV9kCTzakkc8tLuW-Lw/zh-cn_image_0000002843778741.png?HW-CC-KV=V1&HW-CC-Date=20261226T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=2767C9CFB275B1F3A3C0B1093C76CB1F927C52A67B19FEDB67328995DB368962)
* upload进程的日志提示“403 Forbidden”（通过设置“No filters”模式、过滤“C01C50”关键字查找）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/y-6-UvtGTrezk8WxJecv_g/zh-cn_image_0000002815738950.png?HW-CC-KV=V1&HW-CC-Date=20261226T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=889E23A4611764540CAF34AE39738771DAB4DA3413DB464BD86A172454E77CA2)

**解决措施**

出现此问题，可按照如下步骤排查和解决：

1. 请确认应用的签名方式正确。当前Cloud Foundation Kit支持[关联注册应用进行自动签名](ide-signing-auto.md#section6333421192714)和[手动签名](ide-signing-manual.md)两种方式。
2. 请确认已通过[AuthProvider](../harmonyos-references/cloudfoundation-cloudcommon.md#authprovider)获取用户凭据。未配置用户凭据的情况下，服务端会返回“403 Forbidden”错误。
