---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-6
title: 调用云存储业务接口失败，app日志提示“"state":65”，upload进程日志提示“404 Not Found”
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 云存储 > 调用云存储业务接口失败，app日志提示“"state":65”，upload进程日志提示“404 Not Found”
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:07+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:5bc2d38946f8b4e27f7978f627232905b1ac09cb8c20bba4c72d045810fab44f
---

**问题现象**

通过“使用指定的实例”方式初始化云存储实例时，调用业务接口（如调用uploadFile接口上传文件）失败，出现如下错误提示：

* app日志提示“"state":65”

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/ZcDp8TeqSBC5wC9gc5bh5A/zh-cn_image_0000002805986384.png?HW-CC-KV=V1&HW-CC-Date=20261215T145807Z&HW-CC-Expire=31536000000&HW-CC-Sign=B82F74334D970D54522B04AA2A2EAD46388011144D74B6586C5D855DED049482)
* upload进程的日志提示“404 Not Found”（通过设置“No filters”模式、过滤“C01C50”关键字查找）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/ngnmRD_ESzO3PxBYstInHQ/zh-cn_image_0000002806146314.png?HW-CC-KV=V1&HW-CC-Date=20261215T145807Z&HW-CC-Expire=31536000000&HW-CC-Sign=9566C47DD4B1AC110CDF054A97BDF983CC04BF4D18A6444FB9991C808C2F843D)

**解决措施**

出现此问题，原因是当前云侧不存在该存储实例，或传入的存储实例名称错误。

请检查您传入的存储实例名称，确保云侧存在该存储实例，且传入的存储实例名称与云侧存储实例名称完全一致。
