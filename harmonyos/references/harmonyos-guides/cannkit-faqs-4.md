---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-faqs-4
title: 如何处理ATC离线模型输出算子类型错误？
breadcrumb: 指南 > AI > CANN Kit（CANN异构计算框架服务） > CANN Kit常见问题 > 如何处理ATC离线模型输出算子类型错误？
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:15+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:9354f4cad442b3728dd63aebd4e5def9b50c21f872cd16c7ce276d1097f45187
---

Caffe网络中具有相同类型名但计算功能不同的层。比如DetectionOutput层，需要使用算子映射指明为FSRDetectionOutput、SSDDetectionOutput等检测算子类型，否则ATC生成离线模型会执行失败。为了避免出现错误，以下两种方案二选一即可。

* 方案1：可以在ATC命令中加入--op\_name\_map参数，参考[ATC参数](cannkit-overall-parameter.md)中op\_name\_map参数设置。
* 方案2：可以在原始网络proto模型文件中将输出算子类型指定为SSDDetectionOutput等算子类型，如下图所示。

  **图1** 输出算子类型修改前（左）和修改后（右）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/KA_M35RZRtOhmbzUb61c3A/zh-cn_image_0000002815739388.png?HW-CC-KV=V1&HW-CC-Date=20261226T232915Z&HW-CC-Expire=31536000000&HW-CC-Sign=10FDEC8E5772F99DE99B9354E2E84411A24184C4FA330E4782F50E0BA135FD69)
