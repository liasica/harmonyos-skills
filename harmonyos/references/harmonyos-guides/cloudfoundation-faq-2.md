---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-2
title: 使用云存储上传文件失败，app日志提示“"state":65”，upload进程日志提示“403 Forbidden”
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 云存储 > 使用云存储上传文件失败，app日志提示“"state":65”，upload进程日志提示“403 Forbidden”
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:27+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:99e1f1d68d644dd70dfee2fbd3a085846896b223720f7e820548ebb9ae7cb6c8
---

**问题现象**

使用云存储上传文件失败，出现如下错误提示：

* app日志提示“"state":65”

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/XOM3N2UQSeCas_kptDlUuw/zh-cn_image_0000002812585998.png?HW-CC-KV=V1&HW-CC-Date=20261225T000027Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BAC92338706D5DCFA513A27904B659146BC9573F21A6F6DC5D7795F2851AFAD)
* upload进程的日志提示“403 Forbidden”（通过设置“No filters”模式、过滤“C01C50”关键字查找）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/0gWrhiJcT8OkSnEmlO1A9w/zh-cn_image_0000002812746002.png?HW-CC-KV=V1&HW-CC-Date=20261225T000027Z&HW-CC-Expire=31536000000&HW-CC-Sign=F15E842101585512A1CC9D55984217DFDB2742129894651A2B0C903D68737271)

**解决措施**

出现此问题，可按照如下步骤排查和解决：

1. 请确认应用的签名方式正确。当前Cloud Foundation Kit支持[关联注册应用进行自动签名](ide-signing-auto.md#section6333421192714)和[手动签名](ide-signing-manual.md)两种方式。
2. 请确认已通过[AuthProvider](../harmonyos-references/cloudfoundation-cloudcommon.md#authprovider)获取用户凭据。未配置用户凭据的情况下，服务端会返回“403 Forbidden”错误。
