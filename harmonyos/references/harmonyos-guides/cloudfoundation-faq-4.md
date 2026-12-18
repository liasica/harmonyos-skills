---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-4
title: 运行应用时报“XXX Read timed out”异常
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 预加载 > 运行应用时报“XXX Read timed out”异常
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:33+08:00
doc_updated_at: 2026-03-09
content_hash: sha256:791b12f0f58ff79e444d353f238507ad2b95e60baf294ef99f8122f50a4d6ce3
---

**问题现象**

运行应用时报“XXX Read timed out”异常。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/jpJ7_4HMSSaSW4cwVGVe0Q/zh-cn_image_0000002810364856.png?HW-CC-KV=V1&HW-CC-Date=20261218T232833Z&HW-CC-Expire=31536000000&HW-CC-Sign=74031785101CC5D83051DABB4C97AD7EE7879EB9FB70F932731F8FD656768520)

**解决措施**

出现此错误，是因为云侧没有启动云函数实例，卸载应用重新安装即可。
