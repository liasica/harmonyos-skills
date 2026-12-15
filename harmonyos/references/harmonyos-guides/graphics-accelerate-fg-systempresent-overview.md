---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/graphics-accelerate-fg-systempresent-overview
title: 概述
breadcrumb: 指南 > 图形 > Graphics Accelerate Kit（图形加速服务） > 游戏渲染加速服务 > 超帧功能开发 > 系统送显模式 > 概述
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:59+08:00
doc_updated_at: 2026-03-09
content_hash: sha256:752f822149f8e8789c99632609a9dc35af6985db78289a77e6a51da11e62ed92
---

从5.1.0(18)版本开始，新增支持系统送显模式。

系统送显模式是相较于游戏送显模式，能减少开发者集成复杂度的方案。在游戏送显模式下，系统完成预测后需要游戏应用主动调用图形API来完成预测帧的送显。 系统送显模式下游戏虽仍需要触发插帧任务，但不再需要负责预测帧送显，系统会完成送显。当前系统送显模式仅支持内插模式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/RP4cEwI7Tv6Lle6PbA7V-w/zh-cn_image_0000002806146134.png?HW-CC-KV=V1&HW-CC-Date=20261215T145759Z&HW-CC-Expire=31536000000&HW-CC-Sign=C42F4D70F437059CA7D97F7B43EF9C1FDD0C0038FE5EB143F78F58E9E666931D)
