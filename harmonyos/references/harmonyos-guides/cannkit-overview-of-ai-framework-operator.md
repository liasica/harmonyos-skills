---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-overview-of-ai-framework-operator
title: AI框架算子适配概述
breadcrumb: 指南 > AI > CANN Kit（CANN异构计算框架服务） > 自定义算子开发 > AscendC算子开发 > AscendC算子部署 > AI框架算子适配 > AI框架算子适配概述
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:14+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:b09312576614c6e86e0de7a210be721adf0f845918800f0459c2387a9fdc1c46
---

本章节内容介绍AI框架调用自定义算子的方法。如下图所示，PyTorch和TensorFlow仅支持图模式。

AI框架调用时，除了需要提供DDK框架调用时需要的代码实现文件，还需要对插件进行适配开发。下文仅展示通过ONNX框架进行算子适配，TensorFlow框架开发流程与ONNX框架开发流程一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/bw0IVNolRWKgSFUgEBz_zw/zh-cn_image_0000002815579412.png?HW-CC-KV=V1&HW-CC-Date=20261226T232914Z&HW-CC-Expire=31536000000&HW-CC-Sign=90DF5D7A11879FE7E541CC1992BBC12B4C52D8A537E4678B20C7552EB33E74C1)
