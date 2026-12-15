---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-add-new-ability
title: 添加Ability
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 开发环境搭建 > 工程创建 > 模块管理 > 添加Ability
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:58+08:00
doc_updated_at: 2026-11-06
content_hash: sha256:1f2137871227a2503941ff707ad9ce570629d2d3574c2fd3b73368601b8010ac
---

Ability是应用/元服务所具备的能力的抽象，应用的一个Module可以包含一个或多个Ability，元服务仅包含一个Ability。应用/元服务先后提供了两种应用模型：

* Ability组件：包含UI界面，提供展示UI的能力，主要用于和用户交互。
* ExtensionAbility组件：提供特定场景的扩展能力，满足更多的使用场景。

## 在模块中添加Ability

1. 在工程目录选中对应的模块，单击鼠标右键，选择**新建 > Ability** 。
2. 设置**Ability名称**，单击**确认**完成创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/C3PdhDIGRxmNXHDcC598BA/zh-cn_image_0000002798591290.png?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=8588C7C1C28828D26E9D5B8981418537A6DC1F34140F164C6AA34D6FAB187C07 "单击放大")

## 在模块中添加Extension Ability

1. 在工程中选中对应的模块，单击鼠标右键，选择**新建> Extension Ability**，选择不同的场景类型 。
   * **Accessibility**：用于提供[辅助功能业务/无障碍](../doccenter-capabilities/accessibilitykit-overview.md)能力。
   * **InputMethod**：用于提供输入法功能业务的能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/dQSUedPaS7q0ak7ayGV9OQ/zh-cn_image_0000002827191133.png?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADBE7B1F8EF57FAB6DC21411F59B30468165BF9E8A96A962FE97315289982036 "单击放大")
2. 设置**Ability名称**，单击**确认**完成Extension Ability创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/CHdnFiZXStO4ydl4xWhedg/zh-cn_image_0000002798751208.png?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=36212DF8D40386BBC0C8976147786816F6338F2A0972B1BEC9ADF8B6F9ACC3C9 "单击放大")
