---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/graphics-accelerate-preload-introduction
title: 业务概述
breadcrumb: 指南 > 图形 > Graphics Accelerate Kit（图形加速服务） > 游戏启动加速服务 > 游戏预启动 > 业务概述
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:47+08:00
doc_updated_at: 2026-06-12
content_hash: sha256:bcdb771af10ab91a92400ef2c34322f83c41862246434a3e8a2295943e779ff2
---

从API版本26.0.0开始，支持游戏预启动能力。

预启动是一种系统级启动优化机制，根据用户的使用习惯，在系统资源充足时提前加载游戏进行部分初始化和资源加载，从而在用户触发启动时显著缩短游戏启动时间，提升用户体验。

## 约束与限制

游戏预启动能力支持Phone（运行内存大于8G）、Tablet、PC/2in1设备。

## 用户体验

打开游戏时，自动跳过游戏资源加载、编译阶段，直达游戏界面。

* 游戏预启动

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/xBtB7Iz3TfmQnDqZCdWWsA/zh-cn_image_0000002815578822.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232846Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CF6BE73BBCDC7BF3BEB3EAB5CDA2AB27B4AB0E9B252E9110889D364E840E407 "单击放大")
* 游戏未预启动

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/H84CF_bPST-Ys_JG1Kp9NA/zh-cn_image_0000002843858565.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232846Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0812E0E12A9B7EBA7EC0C3B12498F8AF359893B415B8CC3E76A2217B93E2DB3 "单击放大")
