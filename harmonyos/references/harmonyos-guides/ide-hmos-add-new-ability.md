---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-add-new-ability
title: 添加Ability
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 开发环境搭建 > 工程创建 > 模块管理 > 添加Ability
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:47+08:00
doc_updated_at: 2026-11-06
content_hash: sha256:a045ba059831a674e4fc3be94006e7b2ac933f754ea059e01806eb917bee3766
---

Ability是应用/元服务所具备的能力的抽象，应用的一个Module可以包含一个或多个Ability，元服务仅包含一个Ability。应用/元服务先后提供了两种应用模型：

* Ability组件：包含UI界面，提供展示UI的能力，主要用于和用户交互。
* ExtensionAbility组件：提供特定场景的扩展能力，满足更多的使用场景。

## 在模块中添加Ability

1. 在工程目录选中对应的模块，单击鼠标右键，选择**新建 > Ability** 。
2. 设置**Ability名称**，单击**确认**完成创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/nKyavaXGSdGgbSVxruXCmw/zh-cn_image_0000002810167120.png?HW-CC-KV=V1&HW-CC-Date=20261230T011646Z&HW-CC-Expire=31536000000&HW-CC-Sign=7147A2CE8D56FA5ABAF4E84AFC9E2E8DA14A89A714D5835ECD6A4A2DA7FF7C07 "单击放大")

## 在模块中添加Extension Ability

1. 在工程中选中对应的模块，单击鼠标右键，选择**新建> Extension Ability**，选择不同的场景类型 。
   * **Accessibility**：用于提供[辅助功能业务/无障碍](../doccenter-capabilities/accessibilitykit-overview.md)能力。
   * **InputMethod**：用于提供输入法功能业务的能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/TRdCyct_QTyBLO7pagwx6Q/zh-cn_image_0000002810327108.png?HW-CC-KV=V1&HW-CC-Date=20261230T011646Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EEA4A7BF90C2226100AA84B0F1F2BE597BF299E88C74C2361C3DB708A0ECA61)
2. 设置**Ability名称**，单击**确认**完成Extension Ability创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/OOcanj8zQwitON_7Yz5pkw/zh-cn_image_0000002838447053.png?HW-CC-KV=V1&HW-CC-Date=20261230T011646Z&HW-CC-Expire=31536000000&HW-CC-Sign=99EA3CC788777DB08678F2D3F594EE44B526A54CC218B509D3646A7CEDFBE42C "单击放大")
