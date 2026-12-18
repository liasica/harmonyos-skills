---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/graphics-accelerate-fg-interpolation-overview
title: 概述
breadcrumb: 指南 > 图形 > Graphics Accelerate Kit（图形加速服务） > 游戏渲染加速服务 > 超帧功能开发 > 内插模式 > 概述
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:23+08:00
doc_updated_at: 2026-03-09
content_hash: sha256:9875d0509827429aa035fb1cdffc5e42bdb3694318148cc588c43ab95853ee1e
---

超帧内插模式是利用相邻两个真实渲染帧进行超帧计算生成中间的预测帧，即利用第N-1帧和第N帧真实渲染帧预测第N-0.5帧预测帧，如下图所示。由于中间预测帧的像素点通常能在前后两帧中找到对应位置，因此内插模式的预测帧效果较外插模式更优。由于第N帧真实渲染帧需要等待第N-0.5帧预测帧生成并送显后才能最终送显，因此会新增1~2帧的响应时延。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/Qdg1_t0kTz-xk76iv2fhjQ/zh-cn_image_0000002838484599.png?HW-CC-KV=V1&HW-CC-Date=20261218T232823Z&HW-CC-Expire=31536000000&HW-CC-Sign=9934FF97FEE93CE7939BDEDEF69E9135C8398029B7B67C9BBAB77EB6DF8C5D91)
