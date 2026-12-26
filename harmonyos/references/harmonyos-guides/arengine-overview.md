---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-overview
title: AR Engine简介
breadcrumb: 指南 > 图形 > AR Engine（AR引擎服务） > AR Engine简介
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:42+08:00
doc_updated_at: 2026-12-26
content_hash: sha256:a50122b199175e887e601ea04b62fa365337d141362dd2ad42f07b2bbb504886
---

AR Engine（AR引擎服务）是一个用于在HarmonyOS上构建增强现实应用的引擎，提供了运动跟踪、环境跟踪等空间计算能力。

## 能力介绍

AR Engine主要包含运动跟踪与平面识别特性、平面语义及物体语义特性、环境Mesh识别特性、深度估计特性、图像跟踪特性、高精几何重建特性、人脸识别与跟踪特性、人体骨骼点识别与跟踪特性。

通过这些能力，应用可以实现虚拟世界与现实世界的融合，给用户提供全新的视觉体验和交互方式。

### 环境识别与运动跟踪能力

* [运动跟踪](arengine-get-pose-conversion.md)：实时获取设备位置和姿态。
* [平面识别](arengine-get-plane-conversion.md)：识别环境中的平面。
* [命中检测](arengine-arworld-conversion.md)：获取碰撞检测结果后可以在识别的平面上放置虚拟物体。
* [平面语义](arengine-get-semantics-conversion.md)：识别环境中的平面类型。
* [物体语义](arengine-get-plane-shape-conversion.md)：识别平面上的物体形状。
* [环境Mesh识别](arengine-get-mesh-conversion.md)：获取环境Mesh数据。
* [深度估计](arengine-get-depth-conversion.md)：获取环境的深度信息。
* [高精几何重建](arengine-get-volume-measurement-conversion.md)：高精几何重建主要包含稠密点云绘制、体积测量、空间识别三大能力。

### 人体骨骼识别与跟踪能力

* [人体骨骼点识别与跟踪](arengine-body-conversion.md)：识别环境中的人体骨骼点信息。

### 人脸识别与跟踪能力

* [人脸识别与跟踪](arengine-face-conversion.md)：识别环境中的人脸信息。

### 图像识别与跟踪能力

* [图像跟踪](arengine-get-image-track-conversion.md)：识别环境中已预置在AR Engine中的图像并输出图像位置和姿态。

## 坐标系说明

### AR Engine重力对齐世界坐标系

* 以相机启动时相机中心为坐标原点；
* 重力方向为Y轴，向上+Y，向下-Y；
* 设备水平前后移动为X轴，由近及远+X，由远及近-X；
* 设备水平左右移动为Z轴，向右+Z，向左-Z。

**图1** 重力对齐世界坐标系示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/iQD6sAFXRi2WDnwYNNPdSQ/zh-cn_image_0000002843778451.png?HW-CC-KV=V1&HW-CC-Date=20261226T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=B203E97703910FAED8218E029B6D882CF3018312C2DFE7B86F9F04961FA5EAA8)

### AR Engine重力对齐北向坐标系

* 以相机启动时相机中心为坐标原点；
* 重力方向为Y轴，向上+Y，向下-Y；
* 指南针北向为+X轴，南向为-X轴；
* 指南针东向为+Z轴，西向为-Z轴；
* 重力对齐北向坐标系为固定坐标系，不受设备位姿变化影响。

**图2** 重力对齐北向坐标系示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/uciqbdXuRzGFzjMw1xM1hg/zh-cn_image_0000002815738660.png?HW-CC-KV=V1&HW-CC-Date=20261226T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=48ED0301379263229015C47ED2F111E88A59D8FC5F282B6C0B053680A73F8CC7)

### AGP世界坐标系

* 以相机启动时相机中心为坐标原点；
* 设备垂直方向为Y轴，向上+Y，向下-Y；
* 设备水平前后移动为Z轴，向前+Z，向后-Z；
* 设备水平左右移动为X轴，向左+X，向右-X。

**图3** AGP世界坐标系示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/N-wzwJoiT-6jXXaCbSufTg/zh-cn_image_0000002815578690.png?HW-CC-KV=V1&HW-CC-Date=20261226T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C95325065D69AF8125BB482F45449BD60CF3318B78A5E8F108CC7474524B34E)

## 约束与限制

* 在调用AR Engine能力前，需要先通过[canIUse](../harmonyos-references/syscap.md#使用caniuse判断syscap是否可调用)查询您的目标设备是否支持SystemCapability.AREngine.Core系统能力。
* 支持的设备类型：Phone、Tablet。从API版本6.1.0(23)版本开始，新增支持TV。
* 不同设备支持的特性范围有所差异，可以通过以下方式查询设备是否支持对应的特性：

  + 对于C API，使用[HMS\_AREngine\_CheckSupported](../harmonyos-references/arengine-capi-arengine.md#hms_arengine_checksupported)拓展特性查询接口进行查询。
  + 对于ArkTS API，使用[arViewController.isARTypeSupported](../harmonyos-references/arengine-api-arviewcontroller.md#arviewcontrollerisartypesupported)拓展特性查询接口进行查询。

  两种方式均返回对应的特性是否支持，具体使用方式参考各个特性的示例代码。
* 支持机型的产品型号也可以参考[社区问答贴](https://developer.huawei.com/consumer/cn/forum/topic/0204192741933553355?fid=0104164651529951067)。

## 支持的国家/地区

本Kit当前仅支持在中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）接入使用。

## 模拟器支持情况

本Kit暂不支持模拟器。
