---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-add-new-ability
title: 添加Ability
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 开发环境搭建 > 工程创建 > 模块管理 > 添加Ability
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:42+08:00
doc_updated_at: 2026-11-06
content_hash: sha256:dd1b10756c412724330eff3a8764ff83548f0e0c641976276a0057f77ff1edfc
---

Ability是应用/元服务所具备的能力的抽象，应用的一个Module可以包含一个或多个Ability，元服务仅包含一个Ability。应用/元服务先后提供了两种应用模型：

* Ability组件：包含UI界面，提供展示UI的能力，主要用于和用户交互。
* ExtensionAbility组件：提供特定场景的扩展能力，满足更多的使用场景。

## 在模块中添加Ability

1. 在工程目录选中对应的模块，单击鼠标右键，选择**新建 > Ability** 。
2. 设置**Ability名称**，单击**确认**完成创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/dTiWCcgVSuaWr3ulNAgPBw/zh-cn_image_0000002810167120.png?HW-CC-KV=V1&HW-CC-Date=20261217T232741Z&HW-CC-Expire=31536000000&HW-CC-Sign=022D6C96D66B34B5041E3F05E823F9328B1C90BB919B6C66442683A02D96ABD8 "单击放大")

## 在模块中添加Extension Ability

1. 在工程中选中对应的模块，单击鼠标右键，选择**新建> Extension Ability**，选择不同的场景类型 。
   * **Accessibility**：用于提供[辅助功能业务/无障碍](../doccenter-capabilities/accessibilitykit-overview.md)能力。
   * **InputMethod**：用于提供输入法功能业务的能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/YYbe0Cb2R5-dLTqywQyjvw/zh-cn_image_0000002810327108.png?HW-CC-KV=V1&HW-CC-Date=20261217T232741Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F76FD44FEC054F1259D5F2E967B7678498B20920C5B295B786A23C3A0FBADBA)
2. 设置**Ability名称**，单击**确认**完成Extension Ability创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/qFBfj3rXSzGlywGHpRBF0w/zh-cn_image_0000002838447053.png?HW-CC-KV=V1&HW-CC-Date=20261217T232741Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C5D043A1CF59754751D5E06FFEF8FCCAD4768BE4A7ED6830A1BBF6BB45CC0DF "单击放大")
