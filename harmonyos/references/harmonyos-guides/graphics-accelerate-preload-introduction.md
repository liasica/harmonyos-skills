---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/graphics-accelerate-preload-introduction
title: 业务概述
breadcrumb: 指南 > 图形 > Graphics Accelerate Kit（图形加速服务） > 游戏启动加速服务 > 游戏预启动 > 业务概述
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:25+08:00
doc_updated_at: 2026-06-12
content_hash: sha256:000dfd92f449562f8b2a350994bc421423efbb480a9d270a3595956e6d252cf8
---

从API版本26.0.0开始，支持游戏预启动能力。

预启动是一种系统级启动优化机制，根据用户的使用习惯，在系统资源充足时提前加载游戏进行部分初始化和资源加载，从而在用户触发启动时显著缩短游戏启动时间，提升用户体验。

## 约束与限制

游戏预启动能力支持Phone（运行内存大于8G）、Tablet、PC/2in1设备。

## 用户体验

打开游戏时，自动跳过游戏资源加载、编译阶段，直达游戏界面。

* 游戏预启动

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/thsF5wmlTRKs8JOP6ojHXA/zh-cn_image_0000002838484623.gif?HW-CC-KV=V1&HW-CC-Date=20261218T232824Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E217DC2332C607E9E4943FB22BA4E14D0EB19871955521A40AAE05EEF2533F4 "单击放大")
* 游戏未预启动

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/0Feg0MvDS22Ecdtg1y6Ssw/zh-cn_image_0000002810364696.gif?HW-CC-KV=V1&HW-CC-Date=20261218T232824Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDDC78F753A5AB6A8E4C760BADA1E5D745A1A0CDD92E5972C4F7F46C197A488A "单击放大")
