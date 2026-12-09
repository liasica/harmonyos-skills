---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-overview-of-ai-framework-operator
title: AI框架算子适配概述
breadcrumb: 指南 > AI > CANN Kit（CANN异构计算框架服务） > 自定义算子开发 > AscendC算子开发 > AscendC算子部署 > AI框架算子适配 > AI框架算子适配概述
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:58+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:ae591ac3608733e4bbdd688d738ebb58d0c6dd9b7743a67573ee51775b709d5a
---

本章节内容介绍AI框架调用自定义算子的方法。如下图所示，PyTorch和TensorFlow仅支持图模式。

AI框架调用时，除了需要提供DDK框架调用时需要的代码实现文件，还需要对插件进行适配开发。下文仅展示通过ONNX框架进行算子适配，TensorFlow框架开发流程与ONNX框架开发流程一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/nndD7foyQXm8Qh9FOvnxbQ/zh-cn_image_0000002829748343.png?HW-CC-KV=V1&HW-CC-Date=20261209T043858Z&HW-CC-Expire=31536000000&HW-CC-Sign=F67B9FA169204E38027C6547C6C1BD67428E373FE4EE8131D11C31C9410DD530)
