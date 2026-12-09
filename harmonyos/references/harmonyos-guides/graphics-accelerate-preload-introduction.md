---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/graphics-accelerate-preload-introduction
title: 业务概述
breadcrumb: 指南 > 图形 > Graphics Accelerate Kit（图形加速服务） > 游戏启动加速服务 > 游戏预启动 > 业务概述
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:31+08:00
doc_updated_at: 2026-06-12
content_hash: sha256:0571f202dd60b9c026cdc8d64c4d9bdd4cf5bfbdcf4ada1180146b1a8e04085b
---

从API版本26.0.0开始，支持游戏预启动能力。

预启动是一种系统级启动优化机制，根据用户的使用习惯，在系统资源充足时提前加载游戏进行部分初始化和资源加载，从而在用户触发启动时显著缩短游戏启动时间，提升用户体验。

## 约束与限制

游戏预启动能力支持Phone（运行内存大于8G）、Tablet、PC/2in1设备。

## 用户体验

打开游戏时，自动跳过游戏资源加载、编译阶段，直达游戏界面。

* 游戏预启动

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/cu8jpaZpQ5iMwlo04WC0oQ/zh-cn_image_0000002801147954.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043831Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D49558FEFBD088EBE81B54C0C3C31EAFD2FC20419F381C189B28736DDFEBDA6 "单击放大")
* 游戏未预启动

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/ZN5PFMcfTJGU1-iPI6F_JA/zh-cn_image_0000002829707809.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043831Z&HW-CC-Expire=31536000000&HW-CC-Sign=8172D242A9EC8980BFC91E0E85418E1A3AA73642CB3281AB5D6DF8479213155E "单击放大")
