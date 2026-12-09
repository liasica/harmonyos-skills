---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/graphics-accelerate-fg-interpolation-overview
title: 概述
breadcrumb: 指南 > 图形 > Graphics Accelerate Kit（图形加速服务） > 游戏渲染加速服务 > 超帧功能开发 > 内插模式 > 概述
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:30+08:00
doc_updated_at: 2026-03-09
content_hash: sha256:2fe3557f046ee94b238039f20c4710c20c8b4c49c65887e35fa9fec99679e39d
---

超帧内插模式是利用相邻两个真实渲染帧进行超帧计算生成中间的预测帧，即利用第N-1帧和第N帧真实渲染帧预测第N-0.5帧预测帧，如下图所示。由于中间预测帧的像素点通常能在前后两帧中找到对应位置，因此内插模式的预测帧效果较外插模式更优。由于第N帧真实渲染帧需要等待第N-0.5帧预测帧生成并送显后才能最终送显，因此会新增1~2帧的响应时延。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/eDldNbXPTcCoeQ-j-gq9jg/zh-cn_image_0000002801147928.png?HW-CC-KV=V1&HW-CC-Date=20261209T043830Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A0D851BB326D1A838A501361F7F5D1383E85D6AD5824A5FBDD0B15369FDF4F5)
