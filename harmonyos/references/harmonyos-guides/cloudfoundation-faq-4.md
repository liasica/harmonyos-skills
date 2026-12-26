---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-4
title: 运行应用时报“XXX Read timed out”异常
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 预加载 > 运行应用时报“XXX Read timed out”异常
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:54+08:00
doc_updated_at: 2026-03-09
content_hash: sha256:d71bce26510be354756d6e37870207b79af6fda3abf893f8b505c3b468aa8e7f
---

**问题现象**

运行应用时报“XXX Read timed out”异常。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/6aAihrl4Q5WoMaz5UUPWyA/zh-cn_image_0000002843858725.png?HW-CC-KV=V1&HW-CC-Date=20261226T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=0381C36A7C84BB80295B768E1CC5374477FA3CCA3825AEB8810E98AE46404463)

**解决措施**

出现此错误，是因为云侧没有启动云函数实例，卸载应用重新安装即可。
