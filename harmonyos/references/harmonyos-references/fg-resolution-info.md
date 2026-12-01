---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fg-resolution-info
title: FG_ResolutionInfo
breadcrumb: API参考 > 图形 > Graphics Accelerate Kit（图形加速服务） > C API > 头文件和结构体 > 结构体 > FG_ResolutionInfo
category: harmonyos-references
scraped_at: 2026-12-01T17:26:03+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:5d25b51206ea1276910a184c488d4b8a7c3ebc27f4fb4c4fe9520aeda5a553bd
---

## 概述

此结构体描述超帧输入输出图像的分辨率。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

**所在头文件：** [frame\_generation\_base.h](frame-generation-base-8h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| --- | --- |
| [FG\_Dimension2D](fg-dimension2-d.md) [inputColorResolution](fg-resolution-info.md#inputcolorresolution) | 真实渲染帧颜色缓冲区分辨率。 |
| [FG\_Dimension2D](fg-dimension2-d.md) [inputDepthStencilResolution](fg-resolution-info.md#inputdepthstencilresolution) | 真实渲染帧深度模板缓冲区分辨率。当设置成0时，系统中会默认使用[inputColorResolution](fg-resolution-info.md#inputcolorresolution)作为真实帧深度模板缓冲区分辨率。 |
| [FG\_Dimension2D](fg-dimension2-d.md) [outputColorResolution](fg-resolution-info.md#outputcolorresolution) | 预测帧缓冲区分辨率。当设置成0时，系统中会默认使用[inputColorResolution](fg-resolution-info.md#inputcolorresolution)作为预测帧缓冲区分辨率。 |

## 结构体成员变量说明

### inputColorResolution

```c
FG_Dimension2D FG_ResolutionInfo::inputColorResolution
```

**描述**

真实渲染帧颜色缓冲区分辨率。

### inputDepthStencilResolution

```c
FG_Dimension2D FG_ResolutionInfo::inputDepthStencilResolution
```

**描述**

真实渲染帧深度模板缓冲区分辨率。当设置成0时，系统中会默认使用[inputColorResolution](fg-resolution-info.md#inputcolorresolution)作为真实帧深度模板缓冲区分辨率。

### outputColorResolution

```c
FG_Dimension2D FG_ResolutionInfo::outputColorResolution
```

**描述**

预测帧缓冲区分辨率。当设置成0时，系统中会默认使用[inputColorResolution](fg-resolution-info.md#inputcolorresolution)作为预测帧缓冲区分辨率。
