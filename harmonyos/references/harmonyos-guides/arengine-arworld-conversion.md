---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-arworld-conversion
title: 命中检测介绍
breadcrumb: 指南 > 图形 > AR Engine（AR引擎服务） > 命中检测 > 命中检测介绍
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:20+08:00
doc_updated_at: 2026-07-03
content_hash: sha256:742a772af77cfba67b6d6e1db5393f49efabf7db21ec9cf42e596da0c56b8839
---

AR Engine通过命中检测（Hit Testing）技术，将终端设备屏幕上的兴趣点映射为现实环境中的兴趣点。命中检测以现实环境中的兴趣点为源，发出一条射线连接到摄像头所在位置，返回射线与平面、稀疏点云、Mesh的交点。

用户可以在平面上放置虚拟物体，实现虚拟和现实的融合。

通过命中检测能力，用户可以点击终端设备屏幕，在现实世界中放置虚拟物体，用于虚拟家具试用等，实现虚拟与现实世界融合。

**图1** 命中检测示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/UzUWHaiSRzeAcMg4xRKv-w/zh-cn_image_0000002810364568.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232820Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FF2EB3ED4615F8337C070E0C1A303F480AB5AC29D3B9425AFADF8C4E2A8276B)
