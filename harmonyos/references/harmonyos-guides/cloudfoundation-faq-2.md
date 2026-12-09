---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-2
title: 使用云存储上传文件失败，app日志提示“"state":65”，upload进程日志提示“403 Forbidden”
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 云存储 > 使用云存储上传文件失败，app日志提示“"state":65”，upload进程日志提示“403 Forbidden”
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:38+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:c37b8678ca29772d1283c81c17ffeefb6d0191fc69e3e41a57f6f8b5b22080d3
---

**问题现象**

使用云存储上传文件失败，出现如下错误提示：

* app日志提示“"state":65”

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/tZmOvRopQlupufC46lToHw/zh-cn_image_0000002829747907.png?HW-CC-KV=V1&HW-CC-Date=20261209T043838Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AB5B92F9B9EA54CD005E43CCD2BD8871E558AB353CBAC803189DAD2527780FD)
* upload进程的日志提示“403 Forbidden”（通过设置“No filters”模式、过滤“C01C50”关键字查找）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/l7WoW3XtQwqgEjT3-p-qUw/zh-cn_image_0000002801308054.png?HW-CC-KV=V1&HW-CC-Date=20261209T043838Z&HW-CC-Expire=31536000000&HW-CC-Sign=3435DEBE1C39F153798E52A189AE2C3690910300EB6BD70916FBF034D5BDF35E)

**解决措施**

出现此问题，可按照如下步骤排查和解决：

1. 请确认应用的签名方式正确。当前Cloud Foundation Kit支持[关联注册应用进行自动签名](ide-signing-auto.md#section6333421192714)和[手动签名](ide-signing-manual.md)两种方式。
2. 请确认已通过[AuthProvider](../harmonyos-references/cloudfoundation-cloudcommon.md#authprovider)获取用户凭据。未配置用户凭据的情况下，服务端会返回“403 Forbidden”错误。
