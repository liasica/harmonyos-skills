---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/fast-kit--fast-poly
title: FAST_Poly
breadcrumb: API参考 > 系统 > 基础功能 > FAST Kit（算法加速服务） > C API > 头文件和结构体 > 结构体 > FAST_Poly
category: harmonyos-references
scraped_at: 2026-12-15T23:02:00+08:00
doc_updated_at: 2026-08-29
content_hash: sha256:9e8c337f7a11dea5bb8613891c66c697a1f027faad8bc8a02aaf4482fefa0ade
---

## 概述

定义稀疏格式多项式的数据结构。多项式![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/4OYruQ99SkmS3rD8Xy0C4A/zh-cn_image_0000002805988228.png?HW-CC-KV=V1&HW-CC-Date=20261215T150159Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBE93559494975A879EB64D9F1A5157B24A03317DE8238F906E9782F35530870)由系数数组coeff和指数数组pow共同描述，且需按指数升序排列。

**系统能力：** SystemCapability.FAST.Core

**起始版本：** 26.0.0

**相关模块：** [FAST](fast-kit-fast.md)

**所在头文件：** [fast\_solver\_polynomial.h](fast-kit-fast-solver-polynomial-8h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| --- | --- |
| double \* [coeff](fast-kit--fast-poly.md#coeff) | 多项式的系数数组。 |
| uint32\_t \* [pow](fast-kit--fast-poly.md#pow) | 多项式的指数数组。 |
| size\_t [length](fast-kit--fast-poly.md#length) | 多项式的项数。 |

## 结构体成员变量说明

### coeff

```c
double * FAST_Poly::coeff
```

**描述**

多项式的系数数组，与pow数组一一对应，表示对应指数项的系数值。

### length

```c
size_t FAST_Poly::length
```

**描述**

多项式的项数，即coeff和pow数组的长度。

### pow

```c
uint32_t * FAST_Poly::pow
```

**描述**

多项式的指数数组，与coeff数组一一对应，且需按指数升序排列。
