---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-2
title: 使用云存储上传文件失败，app日志提示“"state":65”，upload进程日志提示“403 Forbidden”
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 云存储 > 使用云存储上传文件失败，app日志提示“"state":65”，upload进程日志提示“403 Forbidden”
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:33+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:41b9095f444b06597ffbd7122c3443ef9733bf027843143b85cb83ec72cbb6e3
---

**问题现象**

使用云存储上传文件失败，出现如下错误提示：

* app日志提示“"state":65”

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/BMMKAsbRSlKi8u0OllSfBA/zh-cn_image_0000002838524749.png?HW-CC-KV=V1&HW-CC-Date=20261218T232833Z&HW-CC-Expire=31536000000&HW-CC-Sign=61DE81394ADFFB4A540ED8107CB9197AE4698A713ED89BD7D6A9922516C61C7B)
* upload进程的日志提示“403 Forbidden”（通过设置“No filters”模式、过滤“C01C50”关键字查找）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/8-6ZBiiJQXa4cTya-7fcrg/zh-cn_image_0000002810524848.png?HW-CC-KV=V1&HW-CC-Date=20261218T232833Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A82E73CC598C421217B69432DC6F4560406B611D1D12B46CDBD2F5BFBF24BE1)

**解决措施**

出现此问题，可按照如下步骤排查和解决：

1. 请确认应用的签名方式正确。当前Cloud Foundation Kit支持[关联注册应用进行自动签名](ide-signing-auto.md#section6333421192714)和[手动签名](ide-signing-manual.md)两种方式。
2. 请确认已通过[AuthProvider](../harmonyos-references/cloudfoundation-cloudcommon.md#authprovider)获取用户凭据。未配置用户凭据的情况下，服务端会返回“403 Forbidden”错误。
