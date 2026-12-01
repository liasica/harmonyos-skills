---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-faqs-4
title: 如何处理ATC离线模型输出算子类型错误？
breadcrumb: 指南 > AI > CANN Kit（CANN异构计算框架服务） > CANN Kit常见问题 > 如何处理ATC离线模型输出算子类型错误？
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:56+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:f26517c6be154eb8536bcfa372f9bb7279cec09a0932be95d79a79f74e898721
---

Caffe网络中具有相同类型名但计算功能不同的层。比如DetectionOutput层，需要使用算子映射指明为FSRDetectionOutput、SSDDetectionOutput等检测算子类型，否则ATC生成离线模型会执行失败。为了避免出现错误，以下两种方案二选一即可。

* 方案1：可以在ATC命令中加入--op\_name\_map参数，参考[ATC参数](cannkit-overall-parameter.md)中op\_name\_map参数设置。
* 方案2：可以在原始网络proto模型文件中将输出算子类型指定为SSDDetectionOutput等算子类型，如下图所示。

  **图1** 输出算子类型修改前（左）和修改后（右）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/csIgZf0USfq3WQ21cFz_uA/zh-cn_image_0000002826633001.png?HW-CC-KV=V1&HW-CC-Date=20261201T092055Z&HW-CC-Expire=31536000000&HW-CC-Sign=E78286BC0758D435128E12CFD842C8C1778F268076EF68E0CF4CE35B9FF3604B)
