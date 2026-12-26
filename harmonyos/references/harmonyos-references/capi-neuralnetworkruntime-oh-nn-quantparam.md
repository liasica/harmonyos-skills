---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-neuralnetworkruntime-oh-nn-quantparam
title: OH_NN_QuantParam
breadcrumb: API参考 > AI > Neural Network Runtime Kit（Neural Network运行时服务） > C API > 结构体 > OH_NN_QuantParam
category: harmonyos-references
scraped_at: 2026-12-27T07:33:32+08:00
doc_updated_at: 2026-08-29
content_hash: sha256:76cf1b29e16f78e5d4eddd59aa7c601bd23f31a300c8f399c7808bf69bbe0bc1
---

```c
typedef struct OH_NN_QuantParam {...} OH_NN_QuantParam
```

## 概述

量化信息。

在量化的场景中，32位浮点型数据根据以下公式量化为定点数据：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/31HDr50eQRWQOZYVZ352Cg/zh-cn_image_0000002815581198.png?HW-CC-KV=V1&HW-CC-Date=20261226T233332Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F0592E5972350F2924FAB4942C6A80D000EB064E10AE284A5E156B14C625D03)

其中s和z是量化参数，在OH\_NN\_QuantParam中通过scale和zeroPoint保存，r是浮点数，q是量化后的结果，q\_min是量化后下界，q\_max是量化后的上界，计算方式如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/ErUrfK8STFO60-axweW_fg/zh-cn_image_0000002843860939.png?HW-CC-KV=V1&HW-CC-Date=20261226T233332Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D4C51114E29F2D596988A27F60FA22B6CE7E4CD498DE580E99082F29DABA9CE)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/usbPrXLTQWC9HKqdBSDqrw/zh-cn_image_0000002843780961.png?HW-CC-KV=V1&HW-CC-Date=20261226T233332Z&HW-CC-Expire=31536000000&HW-CC-Sign=E496F0C7E199E8EB7C9C6FEF6ADC18ADEC0253B1CD18ABA806E602F1CC517962)

clamp函数定义如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/Nwx_-s9rRsC50MlT3STTNw/zh-cn_image_0000002815741170.png?HW-CC-KV=V1&HW-CC-Date=20261226T233332Z&HW-CC-Expire=31536000000&HW-CC-Sign=020AA12E57DE4F66FF3560560612A6E4F7934355396ADA0D38CF30093AE562CD)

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
