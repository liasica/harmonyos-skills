---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-2
title: 使用云存储上传文件失败，app日志提示“"state":65”，upload进程日志提示“403 Forbidden”
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 云存储 > 使用云存储上传文件失败，app日志提示“"state":65”，upload进程日志提示“403 Forbidden”
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:07+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:9a4e1e729106ab7e40dc1fdbdae2d5ec456190ad3a6c69ceda6177b12ba430e4
---

**问题现象**

使用云存储上传文件失败，出现如下错误提示：

* app日志提示“"state":65”

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/s9AIx6EzTbG_ZK5MjkptgA/zh-cn_image_0000002805986384.png?HW-CC-KV=V1&HW-CC-Date=20261215T145807Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2EDA11609AF8FF38A6D907B37D957C6CEBE4B60A95EF84AC83A41DA5231E9C0)
* upload进程的日志提示“403 Forbidden”（通过设置“No filters”模式、过滤“C01C50”关键字查找）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/DpsOlCgAQn-X6GkwBa_-vA/zh-cn_image_0000002834466065.png?HW-CC-KV=V1&HW-CC-Date=20261215T145807Z&HW-CC-Expire=31536000000&HW-CC-Sign=43EF3C3D3541A8CE1B7BBA55B30BBB0CFCD685E641FAF827330C5AFA01DCBABD)

**解决措施**

出现此问题，可按照如下步骤排查和解决：

1. 请确认应用的签名方式正确。当前Cloud Foundation Kit支持[关联注册应用进行自动签名](ide-signing-auto.md#section6333421192714)和[手动签名](ide-signing-manual.md)两种方式。
2. 请确认已通过[AuthProvider](../harmonyos-references/cloudfoundation-cloudcommon.md#authprovider)获取用户凭据。未配置用户凭据的情况下，服务端会返回“403 Forbidden”错误。
