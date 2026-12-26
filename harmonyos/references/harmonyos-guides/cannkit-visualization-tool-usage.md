---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-visualization-tool-usage
title: 可视化工具
breadcrumb: 指南 > AI > CANN Kit（CANN异构计算框架服务） > 附录 > 可视化工具
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:15+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:410d88df0c864d3f01dbf062e4f16e75729636a3664f6964f7945b4ab88f67f5
---

## 概述

[Netron](https://github.com/lutzroeder/netron/tags)是一个神经网络模型可视化工具，支持许多主流AI框架模型的可视化。[Netron](https://github.com/lutzroeder/netron/tags) 5.1.6版本开始支持.om模型可视化。如下图所示，使用Netron工具加载.om模型后，可以展示模型的拓扑结构、图、节点的信息等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/fQlD4wgcQ7qE6tm1ozGPkQ/zh-cn_image_0000002815579428.png?HW-CC-KV=V1&HW-CC-Date=20261226T232915Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2F5B738C6FE6B1D69824F73513A58648E1B7F728AE4997FF7AE9113E2ED96C7)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/eqSdm_jXQQuUQs-Z-WpJnQ/zh-cn_image_0000002843859171.png?HW-CC-KV=V1&HW-CC-Date=20261226T232915Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D26CCBB960628EEB7842BB429FAED252106506CBB2DDBABF92154BA7A076885)
3. 查看子图节点的NODE PROPERTIES、ATTRIBUTES、INPUTS和OUTPUTS等信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/jXkw6sSmQ8CJiMUoF_XAbg/zh-cn_image_0000002843779191.png?HW-CC-KV=V1&HW-CC-Date=20261226T232915Z&HW-CC-Expire=31536000000&HW-CC-Sign=67FE6C9078CCA5192935E6A6F434F461E6C23DC8FEDF48476893BF3623AC4C84)
4. 点击左上角箭头，返回主图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/1mUupLI0RMO4RKS2pZyIXQ/zh-cn_image_0000002815739400.png?HW-CC-KV=V1&HW-CC-Date=20261226T232915Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BEFAFF26287B57D3A5ACDEDA88955DA39961A78585FEC327EFC6391169D6471)
