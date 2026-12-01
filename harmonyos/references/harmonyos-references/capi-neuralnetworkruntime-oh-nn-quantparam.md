---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-neuralnetworkruntime-oh-nn-quantparam
title: OH_NN_QuantParam
breadcrumb: API参考 > AI > Neural Network Runtime Kit（Neural Network运行时服务） > C API > 结构体 > OH_NN_QuantParam
category: harmonyos-references
scraped_at: 2026-12-01T17:26:48+08:00
doc_updated_at: 2026-08-29
content_hash: sha256:d614dbcc03cbc0679ecac0ad1a39125bca8da5afa4cdbe1422fdbd1286e86a1a
---

```c
typedef struct OH_NN_QuantParam {...} OH_NN_QuantParam
```

## 概述

量化信息。

在量化的场景中，32位浮点型数据根据以下公式量化为定点数据：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/eZ6D-xIOSbGSPU3_xQa4nA/zh-cn_image_0000002797994650.png?HW-CC-KV=V1&HW-CC-Date=20261201T092648Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0EDF7E91164E77D6A904BD78298D88BCED9DA9F24AD82835D85ACF1096C21E1)

其中s和z是量化参数，在OH\_NN\_QuantParam中通过scale和zeroPoint保存，r是浮点数，q是量化后的结果，q\_min是量化后下界，q\_max是量化后的上界，计算方式如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/zYcKrReaR8yEh397KWxzKg/zh-cn_image_0000002826634519.png?HW-CC-KV=V1&HW-CC-Date=20261201T092648Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7B5977EB307745634DAAFC7AE315C8555FFC882C2857D1CECA2005C94153F6B)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/wag4bxSDQAm0DFU90TRsOA/zh-cn_image_0000002826514581.png?HW-CC-KV=V1&HW-CC-Date=20261201T092648Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C84217E4DA19AEBB21C561968EEEED423AAD180EC071B9F4DCC4A4278E98E1D)

clamp函数定义如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/iYv-wnX1T1yJ_U0yu_JEkA/zh-cn_image_0000002798154586.png?HW-CC-KV=V1&HW-CC-Date=20261201T092648Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA9A778AC53EF8A012952C28C7E3372B3403FE17559E9EF3ED04E069F2204CC7)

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
