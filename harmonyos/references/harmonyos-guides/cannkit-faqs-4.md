---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-faqs-4
title: 如何处理ATC离线模型输出算子类型错误？
breadcrumb: 指南 > AI > CANN Kit（CANN异构计算框架服务） > CANN Kit常见问题 > 如何处理ATC离线模型输出算子类型错误？
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:28+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:5ac86f2aacfe7585456c0d83bdda5b18d8fdcfd31c5e324a2492abe1a959b879
---

Caffe网络中具有相同类型名但计算功能不同的层。比如DetectionOutput层，需要使用算子映射指明为FSRDetectionOutput、SSDDetectionOutput等检测算子类型，否则ATC生成离线模型会执行失败。为了避免出现错误，以下两种方案二选一即可。

* 方案1：可以在ATC命令中加入--op\_name\_map参数，参考[ATC参数](cannkit-overall-parameter.md)中op\_name\_map参数设置。
* 方案2：可以在原始网络proto模型文件中将输出算子类型指定为SSDDetectionOutput等算子类型，如下图所示。

  **图1** 输出算子类型修改前（左）和修改后（右）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/Kdrvk0t5R468lWtBclWX9w/zh-cn_image_0000002834386513.png?HW-CC-KV=V1&HW-CC-Date=20261215T145828Z&HW-CC-Expire=31536000000&HW-CC-Sign=E77067E1C96480FB9DC2E285E4D6D53EF5CF926DC164E0C61759D71D5AC87796)
