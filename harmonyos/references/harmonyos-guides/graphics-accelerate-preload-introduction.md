---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/graphics-accelerate-preload-introduction
title: 业务概述
breadcrumb: 指南 > 图形 > Graphics Accelerate Kit（图形加速服务） > 游戏启动加速服务 > 游戏预启动 > 业务概述
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:24+08:00
doc_updated_at: 2026-06-12
content_hash: sha256:c0a7073a0965ba071cec1670ad215cc51cd4d6a8add94d3231e261022ff00a2e
---

从API版本26.0.0开始，支持游戏预启动能力。

预启动是一种系统级启动优化机制，根据用户的使用习惯，在系统资源充足时提前加载游戏进行部分初始化和资源加载，从而在用户触发启动时显著缩短游戏启动时间，提升用户体验。

## 约束与限制

游戏预启动能力支持Phone（运行内存大于8G）、Tablet、PC/2in1设备。

## 用户体验

打开游戏时，自动跳过游戏资源加载、编译阶段，直达游戏界面。

* 游戏预启动

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/d6lQ2G0dSZSPN5bgZI-xdw/zh-cn_image_0000002797992536.gif?HW-CC-KV=V1&HW-CC-Date=20261201T092023Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8410CBB6B807ACFB7BC471323BC602D7B6425FBE2A3409B591C3DD9B596CBC9 "点击放大")
* 游戏未预启动

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/a9AaMQ8kRkC8UtVjaPXj1Q/zh-cn_image_0000002826632403.gif?HW-CC-KV=V1&HW-CC-Date=20261201T092023Z&HW-CC-Expire=31536000000&HW-CC-Sign=5092B231D3E4674C5717213B93B9103E9AD8C3664028DB2CBCAED7872DBBC13A "点击放大")
