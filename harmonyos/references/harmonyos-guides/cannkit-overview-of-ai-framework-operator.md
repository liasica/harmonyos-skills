---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-overview-of-ai-framework-operator
title: AI框架算子适配概述
breadcrumb: 指南 > AI > CANN Kit（CANN异构计算框架服务） > 自定义算子开发 > AscendC算子开发 > AscendC算子部署 > AI框架算子适配 > AI框架算子适配概述
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:48+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:cea02ce7fbf0e1e0cba963551c173d999e80589e08ca70018b3063e609e138ef
---

本章节内容介绍AI框架调用自定义算子的方法。如下图所示，PyTorch和TensorFlow仅支持图模式。

AI框架调用时，除了需要提供DDK框架调用时需要的代码实现文件，还需要对插件进行适配开发。下文仅展示通过ONNX框架进行算子适配，TensorFlow框架开发流程与ONNX框架开发流程一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/pjd-N1CGTpeZum7nd6v4kA/zh-cn_image_0000002812586430.png?HW-CC-KV=V1&HW-CC-Date=20261225T000048Z&HW-CC-Expire=31536000000&HW-CC-Sign=39271D8F5BFE47D9FD0667E5835C56C8CE47555F76171B0CC82D9FE092BE156F)
