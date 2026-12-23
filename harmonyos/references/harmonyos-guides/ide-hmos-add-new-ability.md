---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-add-new-ability
title: 添加Ability
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 开发环境搭建 > 工程创建 > 模块管理 > 添加Ability
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:52+08:00
doc_updated_at: 2026-11-06
content_hash: sha256:62f6b5898d2bd4be49b0ca3f2a6b1b47c0266730db83ef7cec4c294f30b1d198
---

Ability是应用/元服务所具备的能力的抽象，应用的一个Module可以包含一个或多个Ability，元服务仅包含一个Ability。应用/元服务先后提供了两种应用模型：

* Ability组件：包含UI界面，提供展示UI的能力，主要用于和用户交互。
* ExtensionAbility组件：提供特定场景的扩展能力，满足更多的使用场景。

## 在模块中添加Ability

1. 在工程目录选中对应的模块，单击鼠标右键，选择**新建 > Ability** 。
2. 设置**Ability名称**，单击**确认**完成创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/VpvUW4wRSEmvwSIs7_Gtfw/zh-cn_image_0000002810167120.png?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=5230A6AB97245E957FE90F5FD4E26A4291C8E378E518454642C00476E7D219B5 "单击放大")

## 在模块中添加Extension Ability

1. 在工程中选中对应的模块，单击鼠标右键，选择**新建> Extension Ability**，选择不同的场景类型 。
   * **Accessibility**：用于提供[辅助功能业务/无障碍](../doccenter-capabilities/accessibilitykit-overview.md)能力。
   * **InputMethod**：用于提供输入法功能业务的能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/EcawMgYfS6S75s2hd4v2xA/zh-cn_image_0000002810327108.png?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=66E398CC101D451B70A6089D8A9C9C23350F8F072C091F56BE28CE7629C9B1F6)
2. 设置**Ability名称**，单击**确认**完成Extension Ability创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/rcho4lsyS9eHZPy0mQkhZg/zh-cn_image_0000002838447053.png?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE1A9E4FFA8600A65283A20F8F786C4B61F1E3BA2AC9089BEE180C0C4C37C324 "单击放大")
