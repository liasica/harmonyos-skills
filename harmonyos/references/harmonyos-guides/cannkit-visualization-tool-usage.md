---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-visualization-tool-usage
title: 可视化工具
breadcrumb: 指南 > AI > CANN Kit（CANN异构计算框架服务） > 附录 > 可视化工具
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:28+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:802cc815b288241de6c2f9090c079468f176c37588ff518c3a250dd2d8bdf6d3
---

## 概述

[Netron](https://github.com/lutzroeder/netron/tags)是一个神经网络模型可视化工具，支持许多主流AI框架模型的可视化。[Netron](https://github.com/lutzroeder/netron/tags) 5.1.6版本开始支持.om模型可视化。如下图所示，使用Netron工具加载.om模型后，可以展示模型的拓扑结构、图、节点的信息等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/V-br-zMTRf2WyeXkXvsi7Q/zh-cn_image_0000002805986832.png?HW-CC-KV=V1&HW-CC-Date=20261215T145828Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B3EFB0E6A284473F91E1FC5A4255F0178CB7E9EB77E6DB9D1EE93A2CDF32D5E)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/wKIaI_9OT7Klokamb7Eo3A/zh-cn_image_0000002834466515.png?HW-CC-KV=V1&HW-CC-Date=20261215T145828Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD6D4E6C85C64D7D865ABB640DBE2EF32BF15EE70F50A5A88D82BC6AC074F2DF)
3. 查看子图节点的NODE PROPERTIES、ATTRIBUTES、INPUTS和OUTPUTS等信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/_L9cWPb1TwmE0QFyIME-WQ/zh-cn_image_0000002806146764.png?HW-CC-KV=V1&HW-CC-Date=20261215T145828Z&HW-CC-Expire=31536000000&HW-CC-Sign=722F1B7396EA122CB5642F864404C660D1FFBBFD03DA70240E05F41125692CD6)
4. 点击左上角箭头，返回主图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/Zja3MQrTRaCQK3V_Tw06LA/zh-cn_image_0000002834386525.png?HW-CC-KV=V1&HW-CC-Date=20261215T145828Z&HW-CC-Expire=31536000000&HW-CC-Sign=787DED61E4F44E8DD7651116CE6B1AF3F03E9D4B42C34C5D8D196BEA5FEF9DF0)
