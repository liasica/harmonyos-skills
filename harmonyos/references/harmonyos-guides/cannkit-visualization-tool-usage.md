---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-visualization-tool-usage
title: 可视化工具
breadcrumb: 指南 > AI > CANN Kit（CANN异构计算框架服务） > 附录 > 可视化工具
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:59+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:45eaea1a88ac583ba78886fb376260991e52acf5c62a49b277a17442884e3025
---

## 概述

[Netron](https://github.com/lutzroeder/netron/tags)是一个神经网络模型可视化工具，支持许多主流AI框架模型的可视化。[Netron](https://github.com/lutzroeder/netron/tags) 5.1.6版本开始支持.om模型可视化。如下图所示，使用Netron工具加载.om模型后，可以展示模型的拓扑结构、图、节点的信息等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/Y2Wfej0fRbu8Q0R8n4q5-w/zh-cn_image_0000002829748359.png?HW-CC-KV=V1&HW-CC-Date=20261209T043859Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B6DA74BF34CAAE00202D6FA3164C64C30157F1F42BEDB7A7E638B25D593C1CB)

## 功能描述

* 支持加载.om模型。
* 支持展示拓扑结构和数据流shape。
* 支持查看模型的format、input和output等参数。
* 支持查看编译后模型的子图和算子设备信息。
* 支持查看节点的NODE PROPERTIES、ATTRIBUTES、INPUTS和OUTPUTS等信息。
* 支持保存可视化结果导出为图片。

## 使用可视化工具

### 安装工具

1. 下载最新的[Netron](https://github.com/lutzroeder/netron/tags)。
2. 安装Netron。

   * macOS: 下载.dmg文件或者执行brew cask install netron。
   * Linux: 下载.AppImage文件或者执行snap install netron。
   * Windows: 下载.exe文件或者执行winget install netron。
   * Python服务器：执行pip install netron安装Netron，然后通过netron [FILE]或netron.start('[FILE]')加载模型。
   * 浏览器：无需安装，直接打开网页端[Netron](https://netron.app/)可使用。
3. 安装完成后，将模型拖入窗口即可打开。

### 查看子图

对于编译后有子图的模型，可按照如下操作查看。

1. 将编译后的模型拖入[Netron](https://netron.app/)工具，即可打开。
2. 点击子图节点，在右侧查找"ATTRIBUTES->subgraph"，点击"subgraph"的属性值。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/5EgeLfFDTW2D07Gg_qpcEw/zh-cn_image_0000002801308502.png?HW-CC-KV=V1&HW-CC-Date=20261209T043859Z&HW-CC-Expire=31536000000&HW-CC-Sign=2758C1E65BEBCD9E3EF723D26A8AEF3D0B59FDFAFAD602128A0D7A8DE72C0FCE)
3. 查看子图节点的NODE PROPERTIES、ATTRIBUTES、INPUTS和OUTPUTS等信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/Aym-MtmCSHuVcTpXy0R8Bw/zh-cn_image_0000002801148562.png?HW-CC-KV=V1&HW-CC-Date=20261209T043859Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1E2F4D18C67C72B0142A438CE256E875757862F21BB4F3B53CBF51ED983563A)
4. 点击左上角箭头，返回主图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/FDk7cOcpRVGiGYiSuDGjMw/zh-cn_image_0000002829708417.png?HW-CC-KV=V1&HW-CC-Date=20261209T043859Z&HW-CC-Expire=31536000000&HW-CC-Sign=01DF6EA7CBD27861D16C9EEDB9B58A1FF58D2EEE3BCD0D19DCD1A53C49B661F6)
