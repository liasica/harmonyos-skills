---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-4
title: 运行应用时报“XXX Read timed out”异常
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 预加载 > 运行应用时报“XXX Read timed out”异常
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:27+08:00
doc_updated_at: 2026-03-09
content_hash: sha256:2eaed823b1ee2cefcad711f8c84d24270a34ccf43632c155e5a5cfc7af47f4c1
---

**问题现象**

运行应用时报“XXX Read timed out”异常。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/f53invGZRfy6SpriXBF09A/zh-cn_image_0000002840625857.png?HW-CC-KV=V1&HW-CC-Date=20261225T000027Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8C08167A7D96AEF601E7E3655D3AAF88752719EA7F7A3064C582CFB2BE447ED)

**解决措施**

出现此错误，是因为云侧没有启动云函数实例，卸载应用重新安装即可。
