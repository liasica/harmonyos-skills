---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fg-dispatch-description-vk
title: FG_DispatchDescription_VK
breadcrumb: API参考 > 图形 > Graphics Accelerate Kit（图形加速服务） > C API > 头文件和结构体 > 结构体 > FG_DispatchDescription_VK
category: harmonyos-references
scraped_at: 2026-12-01T17:26:03+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:87bb8e50ac9b2ed26ec30c511a5e0e2623f05a2ca72fb9d0dc69ea744bd83b8b
---

## 概述

此结构体描述下发帧生成命令[HMS\_FG\_Dispatch\_VK](_graphics_accelerate.md#hms_fg_dispatch_vk)需要的参数信息，每一帧都需要进行更新。该接口仅适配Vulkan图形API平台。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

**所在头文件：** [frame\_generation\_vk.h](frame-generation-vk-8h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| --- | --- |
| [FG\_ImageInfo\_VK](fg-image-info-vk.md) [inputColorInfo](fg-dispatch-description-vk.md#inputcolorinfo) | 真实渲染帧颜色缓冲区图像实例，该图像实例由[HMS\_FG\_CreateImage\_VK](_graphics_accelerate.md#hms_fg_createimage_vk)创建，由[HMS\_FG\_DestroyImage\_VK](_graphics_accelerate.md#hms_fg_destroyimage_vk)销毁。 |
| [FG\_ImageInfo\_VK](fg-image-info-vk.md) [inputDepthStencilInfo](fg-dispatch-description-vk.md#inputdepthstencilinfo) | 真实渲染帧深度模板缓冲区图像实例，该图像实例由[HMS\_FG\_CreateImage\_VK](_graphics_accelerate.md#hms_fg_createimage_vk)创建，由[HMS\_FG\_DestroyImage\_VK](_graphics_accelerate.md#hms_fg_destroyimage_vk)销毁。 |
| [FG\_ImageInfo\_VK](fg-image-info-vk.md) [outputColorInfo](fg-dispatch-description-vk.md#outputcolorinfo) | 预测帧缓冲区图像实例 ，该图像实例由[HMS\_FG\_CreateImage\_VK](_graphics_accelerate.md#hms_fg_createimage_vk)创建，由[HMS\_FG\_DestroyImage\_VK](_graphics_accelerate.md#hms_fg_destroyimage_vk)销毁。 |
| [FG\_Mat4x4](fg-mat4x4.md) [viewProj](fg-dispatch-description-vk.md#viewproj) | 真实渲染帧视图投影矩阵，即世界空间到相机裁剪空间坐标系转换矩阵，矩阵必须是4x4列主序的矩阵。 |
| [FG\_Mat4x4](fg-mat4x4.md) [invViewProj](fg-dispatch-description-vk.md#invviewproj) | 真实渲染帧视图投影逆矩阵，即相机裁剪空间到世界空间坐标系转换矩阵，矩阵必须是4x4列主序的矩阵。 |
| VkCommandBuffer [vkCommandBuffer](fg-dispatch-description-vk.md#vkcommandbuffer) | 用于录入超帧绘制指令的命令缓冲区。 |
| uint8\_t [frameIdx](fg-dispatch-description-vk.md#frameidx) | 当前帧序号，序号计数从0开始。该值必须小于[FG\_ContextDescription\_VK](fg-context-description-vk.md)中的framesInFlight，否则会返回错误码FG\_INVALID\_PARAMETER。 |

## 结构体成员变量说明

### frameIdx

```c
uint8_t FG_DispatchDescription_VK::frameIdx
```

**描述**

当前帧序号，序号计数从0开始。该值必须小于[FG\_ContextDescription\_VK](fg-context-description-vk.md)中的framesInFlight，否则会返回错误码FG\_INVALID\_PARAMETER。

### inputColorInfo

```c
FG_ImageInfo_VK FG_DispatchDescription_VK::inputColorInfo
```

**描述**

真实渲染帧颜色缓冲图像实例，该图像实例由[HMS\_FG\_CreateImage\_VK](_graphics_accelerate.md#hms_fg_createimage_vk)创建，由[HMS\_FG\_DestroyImage\_VK](_graphics_accelerate.md#hms_fg_destroyimage_vk)销毁。

### inputDepthStencilInfo

```c
FG_ImageInfo_VK FG_DispatchDescription_VK::inputDepthStencilInfo
```

**描述**

真实渲染帧深度模板缓冲区图像实例，该图像实例由[HMS\_FG\_CreateImage\_VK](_graphics_accelerate.md#hms_fg_createimage_vk)创建，由[HMS\_FG\_DestroyImage\_VK](_graphics_accelerate.md#hms_fg_destroyimage_vk)销毁。

### invViewProj

```c
FG_Mat4x4 FG_DispatchDescription_VK::invViewProj
```

**描述**

真实渲染帧视图投影逆矩阵，即相机裁剪空间到世界空间坐标系转换矩阵，矩阵必须是4x4列主序的矩阵。

### outputColorInfo

```c
FG_ImageInfo_VK FG_DispatchDescription_VK::outputColorInfo
```

**描述**

预测帧缓冲区图像实例，该图像实例由[HMS\_FG\_CreateImage\_VK](_graphics_accelerate.md#hms_fg_createimage_vk)创建，由[HMS\_FG\_DestroyImage\_VK](_graphics_accelerate.md#hms_fg_destroyimage_vk)销毁。

### viewProj

```c
FG_Mat4x4 FG_DispatchDescription_VK::viewProj
```

**描述**

真实渲染帧视图投影矩阵，即世界空间到相机裁剪空间坐标系转换矩阵，矩阵必须是4x4列主序的矩阵。

### vkCommandBuffer

```c
VkCommandBuffer FG_DispatchDescription_VK::vkCommandBuffer
```

**描述**

用于录入超帧绘制指令的命令缓冲区。
