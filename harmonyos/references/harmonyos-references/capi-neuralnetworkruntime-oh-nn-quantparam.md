---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-neuralnetworkruntime-oh-nn-quantparam
title: OH_NN_QuantParam
breadcrumb: API参考 > AI > Neural Network Runtime Kit（Neural Network运行时服务） > C API > 结构体 > OH_NN_QuantParam
category: harmonyos-references
scraped_at: 2026-12-09T12:44:20+08:00
doc_updated_at: 2026-08-29
content_hash: sha256:908a10d80d615ce76fdaf959713e0e29756d696a3626926406ea5f5287c1b2ba
---

```c
typedef struct OH_NN_QuantParam {...} OH_NN_QuantParam
```

## 概述

量化信息。

在量化的场景中，32位浮点型数据根据以下公式量化为定点数据：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/k-zuNg6PR1GSj_8r4YcjHg/zh-cn_image_0000002829750193.png?HW-CC-KV=V1&HW-CC-Date=20261209T044420Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE1CC18868C3BDAEB1CD2FB3F975C17587D372A820AB9F3A48E924FB92BFF0A7)

其中s和z是量化参数，在OH\_NN\_QuantParam中通过scale和zeroPoint保存，r是浮点数，q是量化后的结果，q\_min是量化后下界，q\_max是量化后的上界，计算方式如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/gIQ_nqvHSCqtF7vAYC96fA/zh-cn_image_0000002801310342.png?HW-CC-KV=V1&HW-CC-Date=20261209T044420Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD48EF92FE722AA8237E572F91FF2BC4482D27091676DB76BC2B4546E2FEA3F5)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/di3WHK-DSAuuJqxtORpZPQ/zh-cn_image_0000002801150396.png?HW-CC-KV=V1&HW-CC-Date=20261209T044420Z&HW-CC-Expire=31536000000&HW-CC-Sign=2813A85A1393EF439EFF9DF171D3BC1484221E0F5D8AE4916174C291769BFE25)

clamp函数定义如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/4U0m2JRbTz68CUTKMvifxQ/zh-cn_image_0000002829710255.png?HW-CC-KV=V1&HW-CC-Date=20261209T044420Z&HW-CC-Expire=31536000000&HW-CC-Sign=F05B546B40E554457E8D91C4EFFC11B91316EB593F062BF61920792AB74F91E7)

**起始版本：** 9

**废弃版本：** 11

**替代接口：** [NN\_QuantParam](capi-neuralnetworkruntime-nn-quantparam.md)

**相关模块：** [NeuralNetworkRuntime](capi-neuralnetworkruntime.md)

**所在头文件：** [neural\_network\_runtime\_type.h](capi-neural-network-runtime-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| --- | --- |
| uint32\_t quantCount | 指定numBits、scale和zeroPoint数组的长度。在per-layer量化的场景下，quantCount通常指定为1，即一个张量所有通道共享一套量化参数；在per-channel量化场景下，quantCount通常和张量通道数一致，每个通道使用自己的量化参数。 |
| const uint32\_t \*numBits | 量化位数。 |
| const double \*scale | 指向量化公式中scale数据的指针。 |
| const int32\_t \*zeroPoint | 指向量化公式中zero point数据的指针。 |
