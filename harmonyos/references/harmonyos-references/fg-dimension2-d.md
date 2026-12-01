---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fg-dimension2-d
title: FG_Dimension2D
breadcrumb: API参考 > 图形 > Graphics Accelerate Kit（图形加速服务） > C API > 头文件和结构体 > 结构体 > FG_Dimension2D
category: harmonyos-references
scraped_at: 2026-12-01T17:26:03+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:d2aaf2748b0eb86ef8cdcbdda3cbcc7ffe037805c0ff817a45a8bbb0e37ded1b
---

## 概述

此结构体描述2D图像分辨率，以px为单位。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

**所在头文件：** [frame\_generation\_base.h](frame-generation-base-8h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| --- | --- |
| uint32\_t [width](fg-dimension2-d.md#width) | 图像宽度，以px为单位。 |
| uint32\_t [height](fg-dimension2-d.md#height) | 图像高度，以px为单位。 |

## 结构体成员变量说明

### height

```c
uint32_t FG_Dimension2D::height
```

**描述**

图像高度，以px为单位。

### width

```c
uint32_t FG_Dimension2D::width
```

**描述**

图像宽度，以px为单位。
