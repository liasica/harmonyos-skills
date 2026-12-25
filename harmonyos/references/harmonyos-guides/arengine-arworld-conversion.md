---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-arworld-conversion
title: 命中检测介绍
breadcrumb: 指南 > 图形 > AR Engine（AR引擎服务） > 命中检测 > 命中检测介绍
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:16+08:00
doc_updated_at: 2026-07-03
content_hash: sha256:342776448c2718383fa33866b6f196da6ecf7f2d051d7be290068327e27e4075
---

AR Engine通过命中检测（Hit Testing）技术，将终端设备屏幕上的兴趣点映射为现实环境中的兴趣点。命中检测以现实环境中的兴趣点为源，发出一条射线连接到摄像头所在位置，返回射线与平面、稀疏点云、Mesh的交点。

用户可以在平面上放置虚拟物体，实现虚拟和现实的融合。

通过命中检测能力，用户可以点击终端设备屏幕，在现实世界中放置虚拟物体，用于虚拟家具试用等，实现虚拟与现实世界融合。

**图1** 命中检测示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/tiOib-CmR1eRWt-_ExzSMg/zh-cn_image_0000002840625569.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000016Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EFD0DE4C2C4F8A9D27288110FC86707F2B6F5270E0B4DB41B5C2FC7CBD30253)
