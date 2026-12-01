---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/graphics-accelerate-fg-systempresent-overview
title: 概述
breadcrumb: 指南 > 图形 > Graphics Accelerate Kit（图形加速服务） > 游戏渲染加速服务 > 超帧功能开发 > 系统送显模式 > 概述
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:23+08:00
doc_updated_at: 2026-03-09
content_hash: sha256:089a69386b57eeb53d0a4bfd1de0652462c94f742c7da48f0a4e76d4b507797b
---

从5.1.0(18)版本开始，新增支持系统送显模式。

系统送显模式是相较于游戏送显模式，能减少开发者集成复杂度的方案。在游戏送显模式下，系统完成预测后需要游戏应用主动调用图形API来完成预测帧的送显。 系统送显模式下游戏虽仍需要触发插帧任务，但不再需要负责预测帧送显，系统会完成送显。当前系统送显模式仅支持内插模式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/CPG4fTVlQB6r_WXN0ZsM-Q/zh-cn_image_0000002797992516.png?HW-CC-KV=V1&HW-CC-Date=20261201T092023Z&HW-CC-Expire=31536000000&HW-CC-Sign=23A8CB88724F78D24FAFB2AC3EEA4323255781B91F4D7A28A94BDF345295F9C1)
