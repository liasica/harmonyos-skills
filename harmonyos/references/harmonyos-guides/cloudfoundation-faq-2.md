---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-2
title: 使用云存储上传文件失败，app日志提示“"state":65”，upload进程日志提示“403 Forbidden”
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 云存储 > 使用云存储上传文件失败，app日志提示“"state":65”，upload进程日志提示“403 Forbidden”
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:32+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:b6ce71a5ba354e468abc26de7260dad63da40f69a57deaf7a9c7056bcf7042d3
---

**问题现象**

使用云存储上传文件失败，出现如下错误提示：

* app日志提示“"state":65”

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/kRBFaiDUQUuk2zF0_tHBmQ/zh-cn_image_0000002826512619.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=13A59798E684B0DC8EEE67479931FBF5D379D66528721B1A55949C5DF521E237)
* upload进程的日志提示“403 Forbidden”（通过设置“No filters”模式、过滤“C01C50”关键字查找）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/GSjVB1CbRuiki3RNofBkDQ/zh-cn_image_0000002798152624.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C7EE3C7EA5E7DEE032596E3F4B8959C474E6B1C20FB53EAEBCD96D16DACF754)

**解决措施**

出现此问题，可按照如下步骤排查和解决：

1. 请确认应用的签名方式正确。当前Cloud Foundation Kit支持[关联注册应用进行自动签名](ide-signing-auto.md#section6333421192714)和[手动签名](ide-signing-manual.md)两种方式。
2. 请确认已通过[AuthProvider](../harmonyos-references/cloudfoundation-cloudcommon.md#authprovider)获取用户凭据。未配置用户凭据的情况下，服务端会返回“403 Forbidden”错误。
