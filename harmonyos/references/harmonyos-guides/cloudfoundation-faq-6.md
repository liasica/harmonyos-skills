---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-6
title: 调用云存储业务接口失败，app日志提示“"state":65”，upload进程日志提示“404 Not Found”
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 云存储 > 调用云存储业务接口失败，app日志提示“"state":65”，upload进程日志提示“404 Not Found”
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:33+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:d6df1b3824fe3dc1b308ecc3147964bc0f36c1adb7fd012ec1e410af40d486ea
---

**问题现象**

通过“使用指定的实例”方式初始化云存储实例时，调用业务接口（如调用uploadFile接口上传文件）失败，出现如下错误提示：

* app日志提示“"state":65”

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/H8FAmEFZTSGk6g0gbwGsTg/zh-cn_image_0000002838524749.png?HW-CC-KV=V1&HW-CC-Date=20261218T232833Z&HW-CC-Expire=31536000000&HW-CC-Sign=555FEC02CA5AF411C12B7B5BB3576202215812A727FC7EB8E3DE7E11883DFD2D)
* upload进程的日志提示“404 Not Found”（通过设置“No filters”模式、过滤“C01C50”关键字查找）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/3sVYO8KnQ7qUbRJyXv5C8Q/zh-cn_image_0000002838484781.png?HW-CC-KV=V1&HW-CC-Date=20261218T232833Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BE42399F42CC111871DA3D36F46A8069F4F370939C1F6B25D0C461FEDB6DF3F)

**解决措施**

出现此问题，原因是当前云侧不存在该存储实例，或传入的存储实例名称错误。

请检查您传入的存储实例名称，确保云侧存在该存储实例，且传入的存储实例名称与云侧存储实例名称完全一致。
