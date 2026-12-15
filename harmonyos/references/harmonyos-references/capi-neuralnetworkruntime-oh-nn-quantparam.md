---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-neuralnetworkruntime-oh-nn-quantparam
title: OH_NN_QuantParam
breadcrumb: API参考 > AI > Neural Network Runtime Kit（Neural Network运行时服务） > C API > 结构体 > OH_NN_QuantParam
category: harmonyos-references
scraped_at: 2026-12-15T23:03:56+08:00
doc_updated_at: 2026-08-29
content_hash: sha256:d9a8600051e5f8a5c7d5ae499864f42d7874af11e534c0817838f5776dd62b67
---

```c
typedef struct OH_NN_QuantParam {...} OH_NN_QuantParam
```

## 概述

量化信息。

在量化的场景中，32位浮点型数据根据以下公式量化为定点数据：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/pfNOUp92Tp-rfm01PzSUUA/zh-cn_image_0000002805988612.png?HW-CC-KV=V1&HW-CC-Date=20261215T150356Z&HW-CC-Expire=31536000000&HW-CC-Sign=44C17F38E7382CE8CDD82312201DBA7BF5B743A1BFE0D6CB6500B802FD5790A0)

其中s和z是量化参数，在OH\_NN\_QuantParam中通过scale和zeroPoint保存，r是浮点数，q是量化后的结果，q\_min是量化后下界，q\_max是量化后的上界，计算方式如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/SKBOxkbgQ5-CwJaND4vOsg/zh-cn_image_0000002834468303.png?HW-CC-KV=V1&HW-CC-Date=20261215T150356Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BA870BA9BC39C303957D6B12FDDF59EA95C6EB0B885DB9A9FB37E1550264413)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/vPfw1EEhSEOa-mF_YPh9Bw/zh-cn_image_0000002806148546.png?HW-CC-KV=V1&HW-CC-Date=20261215T150356Z&HW-CC-Expire=31536000000&HW-CC-Sign=57479A58221A4655E39682B976F69A0FEC3D258F7D8AC51A9268B17712C7B18C)

clamp函数定义如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/MzkcR8UcQNurlYifsppIMA/zh-cn_image_0000002834388307.png?HW-CC-KV=V1&HW-CC-Date=20261215T150356Z&HW-CC-Expire=31536000000&HW-CC-Sign=974EFA94C3B16CD3EF37ADC1C08738CEE9000E0F882AC991B1751949A4BCD8FF)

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
