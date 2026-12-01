---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-6
title: 调用云存储业务接口失败，app日志提示“"state":65”，upload进程日志提示“404 Not Found”
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 云存储 > 调用云存储业务接口失败，app日志提示“"state":65”，upload进程日志提示“404 Not Found”
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:32+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:f3f4ce1099a5b529c8916b60f910b15efac8aa6a870895454b9754c711a012a8
---

**问题现象**

通过“使用指定的实例”方式初始化云存储实例时，调用业务接口（如调用uploadFile接口上传文件）失败，出现如下错误提示：

* app日志提示“"state":65”

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/PSIslEHRR9Ol0VqsHdsHUQ/zh-cn_image_0000002826512619.png?HW-CC-KV=V1&HW-CC-Date=20261201T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=2298FA253EC4B5BA4A2BD6ED9BDEEEBD9F4B5E744C705A2B3663BA696800DBDA)
* upload进程的日志提示“404 Not Found”（通过设置“No filters”模式、过滤“C01C50”关键字查找）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/OrLO8wkCTGqb_Q6-zw3o_w/zh-cn_image_0000002797992696.png?HW-CC-KV=V1&HW-CC-Date=20261201T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6C2BC3853427D93D5B1477D0CF79F513204BFC990CF6AED969C56245396CF2D)

**解决措施**

出现此问题，原因是当前云侧不存在该存储实例，或传入的存储实例名称错误。

请检查您传入的存储实例名称，确保云侧存在该存储实例，且传入的存储实例名称与云侧存储实例名称完全一致。
