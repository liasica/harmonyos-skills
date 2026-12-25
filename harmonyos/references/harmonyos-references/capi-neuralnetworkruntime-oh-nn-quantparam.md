---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-neuralnetworkruntime-oh-nn-quantparam
title: OH_NN_QuantParam
breadcrumb: API参考 > AI > Neural Network Runtime Kit（Neural Network运行时服务） > C API > 结构体 > OH_NN_QuantParam
category: harmonyos-references
scraped_at: 2026-12-25T08:05:57+08:00
doc_updated_at: 2026-08-29
content_hash: sha256:6676979fbfd92d19a5212ade742f7767b2ecf9e72e4ec78d8147b06277c14618
---

```c
typedef struct OH_NN_QuantParam {...} OH_NN_QuantParam
```

## 概述

量化信息。

在量化的场景中，32位浮点型数据根据以下公式量化为定点数据：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/h6Q3eVHTQn27ROOifxqXAw/zh-cn_image_0000002812588228.png?HW-CC-KV=V1&HW-CC-Date=20261225T000557Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFF7669FE1FCF14F86B86D3E056D0E0530BF5B44EF75086FCC6BB6E8867E12BD)

其中s和z是量化参数，在OH\_NN\_QuantParam中通过scale和zeroPoint保存，r是浮点数，q是量化后的结果，q\_min是量化后下界，q\_max是量化后的上界，计算方式如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/Iip18FWtQ-C0BgdqjmMQtg/zh-cn_image_0000002812748232.png?HW-CC-KV=V1&HW-CC-Date=20261225T000557Z&HW-CC-Expire=31536000000&HW-CC-Sign=3351DA29857B301218F2798D5C7BB988A70F923746C28930A58B17D0A0A48220)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/ufUOtMtwS-iygxdNsmCUgQ/zh-cn_image_0000002840748075.png?HW-CC-KV=V1&HW-CC-Date=20261225T000557Z&HW-CC-Expire=31536000000&HW-CC-Sign=89AEBBEA7C465D4E4FBDFCB1C6B5AD7631229307FFEBC4A0B7085282E3DED855)

clamp函数定义如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/aZGB9h9PRFyappSEoTPhkA/zh-cn_image_0000002840628089.png?HW-CC-KV=V1&HW-CC-Date=20261225T000557Z&HW-CC-Expire=31536000000&HW-CC-Sign=C92E0791C85AAE0454C9FF5D6E4F3F9CB07CBE6A887E222789305084FB5DD2F9)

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
