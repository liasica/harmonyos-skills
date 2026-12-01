---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-4
title: 运行应用时报“XXX Read timed out”异常
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 预加载 > 运行应用时报“XXX Read timed out”异常
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:32+08:00
doc_updated_at: 2026-03-09
content_hash: sha256:e9e5d3b233f0347289f05b09fd068dd8210384568619fca639935a67c65b8297
---

**问题现象**

运行应用时报“XXX Read timed out”异常。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/w3_lMcl1TmG4dIrRzND-GQ/zh-cn_image_0000002826632563.png?HW-CC-KV=V1&HW-CC-Date=20261201T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=B09DF98069CD07468A17B1053A670E44380EA4D6DDA69F2F0E5C20A1DFC78222)

**解决措施**

出现此错误，是因为云侧没有启动云函数实例，卸载应用重新安装即可。
