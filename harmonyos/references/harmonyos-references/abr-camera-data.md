---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/abr-camera-data
title: ABR_CameraData
breadcrumb: API参考 > 图形 > Graphics Accelerate Kit（图形加速服务） > C API > 头文件和结构体 > 结构体 > ABR_CameraData
category: harmonyos-references
scraped_at: 2026-12-01T17:26:03+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:e0482a5a786ee7899a0cdaffb712db3e7bc54f2658c079da28b590c908e2d2cc
---

## 概述

此结构体描述游戏应用每帧的相机运动数据，ABR会结合相机运动数据自适应调整FrameBuffer（帧缓冲，下文简称Buffer）分辨率因子。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

**所在头文件：** [abr\_base.h](abr-base-8h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| --- | --- |
| [ABR\_Vector3](abr-vector3.md) [rotation](abr-camera-data.md#rotation) | 相机变换的世界空间旋转欧拉角。取值范围：[0, 360]，（单位：deg），参数不在范围内会返回ABR\_INVALID\_PARAMETER错误码。 |
| [ABR\_Vector3](abr-vector3.md) [position](abr-camera-data.md#position) | 相机变换的世界空间位移。 |

## 结构体成员变量说明

### position

```c
ABR_Vector3 ABR_CameraData::position
```

**描述**

相机变换的世界空间位移。

### rotation

```c
ABR_Vector3 ABR_CameraData::rotation
```

**描述**

相机变换的世界空间旋转欧拉角。取值范围：[0, 360]，（单位：deg），参数不在范围内会返回ABR\_INVALID\_PARAMETER错误码。
