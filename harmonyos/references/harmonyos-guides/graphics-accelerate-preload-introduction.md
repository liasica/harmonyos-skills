---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/graphics-accelerate-preload-introduction
title: 业务概述
breadcrumb: 指南 > 图形 > Graphics Accelerate Kit（图形加速服务） > 游戏启动加速服务 > 游戏预启动 > 业务概述
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:00+08:00
doc_updated_at: 2026-06-12
content_hash: sha256:4e9458e3f895de93a5481f6cbde78569ad75b68c7fab47ac5252c04c382fc7f0
---

从API版本26.0.0开始，支持游戏预启动能力。

预启动是一种系统级启动优化机制，根据用户的使用习惯，在系统资源充足时提前加载游戏进行部分初始化和资源加载，从而在用户触发启动时显著缩短游戏启动时间，提升用户体验。

## 约束与限制

游戏预启动能力支持Phone（运行内存大于8G）、Tablet、PC/2in1设备。

## 用户体验

打开游戏时，自动跳过游戏资源加载、编译阶段，直达游戏界面。

* 游戏预启动

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/pDMG5dd6TYyw4CVixPotpQ/zh-cn_image_0000002806146154.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145800Z&HW-CC-Expire=31536000000&HW-CC-Sign=91099C4207158285AD84D2DA74C3B3E915255B9F98B8D3EB15E69DA8F41B39EA "单击放大")
* 游戏未预启动

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/JpWNfleDTWad2O43WeEG5g/zh-cn_image_0000002834385913.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145800Z&HW-CC-Expire=31536000000&HW-CC-Sign=5253E3E298E1080408DC5ABED84E6FD7BFF652DEAC0982964CEA5B256CA902DA "单击放大")
