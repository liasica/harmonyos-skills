---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/graphics-accelerate-preload-introduction
title: 业务概述
breadcrumb: 指南 > 图形 > Graphics Accelerate Kit（图形加速服务） > 游戏启动加速服务 > 游戏预启动 > 业务概述
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:21+08:00
doc_updated_at: 2026-06-12
content_hash: sha256:2ea60dd173b51f9d71c00fafa0322776410c5d864257bcc11456e8926800a7d0
---

从API版本26.0.0开始，支持游戏预启动能力。

预启动是一种系统级启动优化机制，根据用户的使用习惯，在系统资源充足时提前加载游戏进行部分初始化和资源加载，从而在用户触发启动时显著缩短游戏启动时间，提升用户体验。

## 约束与限制

游戏预启动能力支持Phone（运行内存大于8G）、Tablet、PC/2in1设备。

## 用户体验

打开游戏时，自动跳过游戏资源加载、编译阶段，直达游戏界面。

* 游戏预启动

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/R9PEarS6R4i_zNFSYcQB9Q/zh-cn_image_0000002840745685.gif?HW-CC-KV=V1&HW-CC-Date=20261225T000020Z&HW-CC-Expire=31536000000&HW-CC-Sign=07AD3A1DCA58EDF4FF40748B490E151AE861FD2278ACD23E2860E03BD4722E65 "单击放大")
* 游戏未预启动

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/FjjrvXyMQtqiG6_-_1Rk_A/zh-cn_image_0000002840625697.gif?HW-CC-KV=V1&HW-CC-Date=20261225T000020Z&HW-CC-Expire=31536000000&HW-CC-Sign=51E07A999A82D12AA9611E98C57A7FF67108CFDF4698904FBCEFDCDC4141CDAC "单击放大")
