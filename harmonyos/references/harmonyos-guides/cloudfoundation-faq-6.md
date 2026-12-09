---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-6
title: 调用云存储业务接口失败，app日志提示“"state":65”，upload进程日志提示“404 Not Found”
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 云存储 > 调用云存储业务接口失败，app日志提示“"state":65”，upload进程日志提示“404 Not Found”
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:38+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:b37a0ba260cb23f80b67f2c82763476154513675ff8213187b9f10f18d3140a9
---

**问题现象**

通过“使用指定的实例”方式初始化云存储实例时，调用业务接口（如调用uploadFile接口上传文件）失败，出现如下错误提示：

* app日志提示“"state":65”

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/J2hdc3RdShKpVWvyChY4JA/zh-cn_image_0000002829747907.png?HW-CC-KV=V1&HW-CC-Date=20261209T043838Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DDF597C3DC463BF4218E72384441B624F9529639A62A5290D0C3F43BEA7C54D)
* upload进程的日志提示“404 Not Found”（通过设置“No filters”模式、过滤“C01C50”关键字查找）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/VyD4c1rnQYqFA2jGSkf5_A/zh-cn_image_0000002801148112.png?HW-CC-KV=V1&HW-CC-Date=20261209T043838Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ABC9ED260C9B33877FB5A14A1A240115763B9E2FB9C006B7757FA1729C5A3C5)

**解决措施**

出现此问题，原因是当前云侧不存在该存储实例，或传入的存储实例名称错误。

请检查您传入的存储实例名称，确保云侧存在该存储实例，且传入的存储实例名称与云侧存储实例名称完全一致。
