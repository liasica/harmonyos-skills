---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fg-image-format-vk
title: FG_ImageFormat_VK
breadcrumb: API参考 > 图形 > Graphics Accelerate Kit（图形加速服务） > C API > 头文件和结构体 > 结构体 > FG_ImageFormat_VK
category: harmonyos-references
scraped_at: 2026-12-01T17:26:03+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:b5f0fdf0e321cb35fd27f5ff8dad6c3536435d7845f6fb88a0ba6475a8aba339
---

## 概述

此结构体描述超帧输入输出图像的格式信息，该接口仅适配Vulkan图形API平台。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

**所在头文件：** [frame\_generation\_vk.h](frame-generation-vk-8h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| --- | --- |
| VkFormat [inputColorFormat](fg-image-format-vk.md#inputcolorformat) | 真实渲染帧颜色缓冲区图像格式。 |
| VkFormat [inputDepthStencilFormat](fg-image-format-vk.md#inputdepthstencilformat) | 深度模板缓冲区图像格式。 |
| VkFormat [outputColorFormat](fg-image-format-vk.md#outputcolorformat) | 预测帧缓冲区图像格式。 |

## 结构体成员变量说明

### inputColorFormat

```c
VkFormat FG_ImageFormat_VK::inputColorFormat
```

**描述**

真实渲染帧颜色缓冲区图像格式。

### inputDepthStencilFormat

```c
VkFormat FG_ImageFormat_VK::inputDepthStencilFormat
```

**描述**

深度模板缓冲区图像格式。

### outputColorFormat

```c
VkFormat FG_ImageFormat_VK::outputColorFormat
```

**描述**

预测帧缓冲区图像格式。
