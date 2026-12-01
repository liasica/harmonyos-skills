---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fg-algorithm-mode-info
title: FG_AlgorithmModeInfo
breadcrumb: API参考 > 图形 > Graphics Accelerate Kit（图形加速服务） > C API > 头文件和结构体 > 结构体 > FG_AlgorithmModeInfo
category: harmonyos-references
scraped_at: 2026-12-01T17:26:03+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:ae6385382ee336cdbbaea1fe6e89ab214b4cc763a99a629782b04e106af69275
---

## 概述

此结构体描述超帧算法模式信息。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

**所在头文件：** [frame\_generation\_base.h](frame-generation-base-8h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| --- | --- |
| [FG\_PredictionMode](_graphics_accelerate.md#fg_predictionmode-1) [predictionMode](fg-algorithm-mode-info.md#predictionmode) | 超帧预测算法模式，支持内插模式和外插模式。 |
| [FG\_MeMode](_graphics_accelerate.md#fg_memode-1) [meMode](fg-algorithm-mode-info.md#memode) | 超帧运动估计算法模式，支持基础模式和增强模式。 |

## 结构体成员变量说明

### meMode

```c
FG_MeMode FG_AlgorithmModeInfo::meMode
```

**描述**

超帧运动估计算法模式，支持基础模式和增强模式。

### predictionMode

```c
FG_PredictionMode FG_AlgorithmModeInfo::predictionMode
```

**描述**

超帧预测算法模式，支持内插模式和外插模式。
