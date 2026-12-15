---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-4
title: 运行应用时报“XXX Read timed out”异常
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 预加载 > 运行应用时报“XXX Read timed out”异常
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:07+08:00
doc_updated_at: 2026-03-09
content_hash: sha256:2a7a50fb36ed03bfe1946622fd3e714064cf11ddee99cb844004786d4c776e26
---

**问题现象**

运行应用时报“XXX Read timed out”异常。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/sXkFCZAPSLKEOGkryk5dVQ/zh-cn_image_0000002834386075.png?HW-CC-KV=V1&HW-CC-Date=20261215T145807Z&HW-CC-Expire=31536000000&HW-CC-Sign=4939F2483737F2A79FC6798A40825EE557697AEE24A0CB223FCC2F1CE5138124)

**解决措施**

出现此错误，是因为云侧没有启动云函数实例，卸载应用重新安装即可。
