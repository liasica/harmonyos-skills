---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-visualization-tool-usage
title: 可视化工具
breadcrumb: 指南 > AI > CANN Kit（CANN异构计算框架服务） > 附录 > 可视化工具
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:49+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:ae8ad500c448598253f45c704198bfd5642f149d7affa64f7af67335a6f355da
---

## 概述

[Netron](https://github.com/lutzroeder/netron/tags)是一个神经网络模型可视化工具，支持许多主流AI框架模型的可视化。[Netron](https://github.com/lutzroeder/netron/tags) 5.1.6版本开始支持.om模型可视化。如下图所示，使用Netron工具加载.om模型后，可以展示模型的拓扑结构、图、节点的信息等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/XSiItcTIRTCrYTryrLTuVg/zh-cn_image_0000002812586446.png?HW-CC-KV=V1&HW-CC-Date=20261225T000048Z&HW-CC-Expire=31536000000&HW-CC-Sign=E29C45DEF53EB5CE3DBD9CBA3940EF49874028511E025C65B198EE5C085F2A87)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/YKcxAIGFTyWKwpNG1ELiyw/zh-cn_image_0000002812746452.png?HW-CC-KV=V1&HW-CC-Date=20261225T000048Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D94FEAEE958EAB5F4147120445B38184D3C1C0A9705A9F30DCE5D431E7C3C78)
3. 查看子图节点的NODE PROPERTIES、ATTRIBUTES、INPUTS和OUTPUTS等信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/SohzrCuXQjarqI1H0lrjnw/zh-cn_image_0000002840746293.png?HW-CC-KV=V1&HW-CC-Date=20261225T000048Z&HW-CC-Expire=31536000000&HW-CC-Sign=121BCB7F3028756A8E821EBF2AC32806414102544186942371960EC5B2C92DC1)
4. 点击左上角箭头，返回主图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/9c6gzzq_SDmX6AjQql9TdA/zh-cn_image_0000002840626303.png?HW-CC-KV=V1&HW-CC-Date=20261225T000048Z&HW-CC-Expire=31536000000&HW-CC-Sign=D444AD48B9BDA01894631E597CF5D1A3B67A3793B071D89499005C0F10106F22)
