---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-neuralnetworkruntime-oh-nn-quantparam
title: OH_NN_QuantParam
breadcrumb: API参考 > AI > Neural Network Runtime Kit（Neural Network运行时服务） > C API > 结构体 > OH_NN_QuantParam
category: harmonyos-references
scraped_at: 2026-12-19T07:35:13+08:00
doc_updated_at: 2026-08-29
content_hash: sha256:7f796779e909fdf9b2b3ae0413ddf783108086fd76e1dd884227be503da42e96
---

```c
typedef struct OH_NN_QuantParam {...} OH_NN_QuantParam
```

## 概述

量化信息。

在量化的场景中，32位浮点型数据根据以下公式量化为定点数据：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/pE9SZmCWSuKwI90AzDeQpA/zh-cn_image_0000002838526967.png?HW-CC-KV=V1&HW-CC-Date=20261218T233513Z&HW-CC-Expire=31536000000&HW-CC-Sign=61861A3C85DBAA926E1853407269FF47A648083DE96036FD50B9DE31F4E2F212)

其中s和z是量化参数，在OH\_NN\_QuantParam中通过scale和zeroPoint保存，r是浮点数，q是量化后的结果，q\_min是量化后下界，q\_max是量化后的上界，计算方式如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/IBUsp_SVQ26LxYbKtzSx1w/zh-cn_image_0000002810527064.png?HW-CC-KV=V1&HW-CC-Date=20261218T233513Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0FF7DD1935D951817E4BB938ED515CFC1598C455D71CC709D4D09B34AD1119F)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/Rh0EFlI8T-2BogDs1r6znQ/zh-cn_image_0000002838486997.png?HW-CC-KV=V1&HW-CC-Date=20261218T233513Z&HW-CC-Expire=31536000000&HW-CC-Sign=B956D38F3EE156AD79200A55F5398709A5A88A485A3C7D32A243371CCE586966)

clamp函数定义如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/MZYmygIRQ8CNkUxFE8uidQ/zh-cn_image_0000002810367070.png?HW-CC-KV=V1&HW-CC-Date=20261218T233513Z&HW-CC-Expire=31536000000&HW-CC-Sign=085633F1447FC1D4F33F4B605FA08BF032AA82D1DCFD15D5BB670B39E900E90D)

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
