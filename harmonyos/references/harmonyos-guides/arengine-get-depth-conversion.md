---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-get-depth-conversion
title: 深度估计介绍
breadcrumb: 指南 > 图形 > AR Engine（AR引擎服务） > 深度估计 > 深度估计介绍
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:43+08:00
doc_updated_at: 2026-04-24
content_hash: sha256:0ba982adeebe25d5842e8ab5498bf8eb7279b3c73e189d42a0ca55fc1ffb8646
---

AR Engine支持持续输出周围环境相对终端设备的深度信息，利用这些深度信息，可以实现更加自然、无缝的虚实体验。

本功能提供的深度信息是指从终端设备摄像头到显示场景中各点的深度值，每个像素点都有深度值、置信度信息，开发者可自行根据应用需求根据置信度选择更稠密或者更精确的深度信息。

该技术可应用于例如测量、体积估算、场景重建等获取空间物体深度信息场景，基于此信息完成一些空间计算任务，比如计算物体体积等。

**图1** 深度渲染示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/Vo-Pnj7MTjaXid-X8C_yxg/zh-cn_image_0000002843858439.png?HW-CC-KV=V1&HW-CC-Date=20261226T232843Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A2BAE2DD8C13BF41A8DC2C9113B7A0D3F76DF8140032554AE449E4F25E74F19)
