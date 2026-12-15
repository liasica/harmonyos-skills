---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-get-depth-conversion
title: 深度估计介绍
breadcrumb: 指南 > 图形 > AR Engine（AR引擎服务） > 深度估计 > 深度估计介绍
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:56+08:00
doc_updated_at: 2026-04-24
content_hash: sha256:69ba369ad25aabcafc2b3d3448c9e6bd18c52b90e98e31fd0c3e2af8278487a4
---

AR Engine支持持续输出周围环境相对终端设备的深度信息，利用这些深度信息，可以实现更加自然、无缝的虚实体验。

本功能提供的深度信息是指从终端设备摄像头到显示场景中各点的深度值，每个像素点都有深度值、置信度信息，开发者可自行根据应用需求根据置信度选择更稠密或者更精确的深度信息。

该技术可应用于例如测量、体积估算、场景重建等获取空间物体深度信息场景，基于此信息完成一些空间计算任务，比如计算物体体积等。

**图1** 深度渲染示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/E7dtD3KJRgCZ80jWJQXCsQ/zh-cn_image_0000002834385787.png?HW-CC-KV=V1&HW-CC-Date=20261215T145756Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9F4561BAFC87E699BB5427187ED5D86062B741373236CF63C16BB3FDA547558)
