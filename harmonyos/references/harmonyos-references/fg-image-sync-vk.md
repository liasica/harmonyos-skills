---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fg-image-sync-vk
title: FG_ImageSync_VK
breadcrumb: API参考 > 图形 > Graphics Accelerate Kit（图形加速服务） > C API > 头文件和结构体 > 结构体 > FG_ImageSync_VK
category: harmonyos-references
scraped_at: 2026-12-01T17:26:03+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:39c88034f408f5b68b1e1b89aeb0d78b17b76da398476be59cd742e454d75bef
---

## 概述

此结构体描述超帧输入输出图像同步状态信息，用于创建超帧图像内存屏障。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

**所在头文件：** [frame\_generation\_vk.h](frame-generation-vk-8h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| --- | --- |
| VkAccessFlagBits [accessMask](fg-image-sync-vk.md#accessmask) | 内存访问类型的位掩码。 |
| VkImageLayout [layout](fg-image-sync-vk.md#layout) | 图像和图像子资源的内存布局。 |
| VkPipelineStageFlagBits [stages](fg-image-sync-vk.md#stages) | 管线阶段的位掩码。 |

## 结构体成员变量说明

### accessMask

```c
VkAccessFlagBits FG_ImageSync_VK::accessMask
```

**描述**

内存访问类型的位掩码。

### layout

```c
VkImageLayout FG_ImageSync_VK::layout
```

**描述**

图像和图像子资源的内存布局。

### stages

```c
VkPipelineStageFlagBits FG_ImageSync_VK::stages
```

**描述**

管线阶段的位掩码。
