---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-add-new-ability
title: 添加Ability
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 开发环境搭建 > 工程创建 > 模块管理 > 添加Ability
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:30+08:00
doc_updated_at: 2026-11-06
content_hash: sha256:3c8235aaa8d56853126505ef22a386364499730be3c16c4665f39ca3b94c8e0c
---

Ability是应用/元服务所具备的能力的抽象，应用的一个Module可以包含一个或多个Ability，元服务仅包含一个Ability。应用/元服务先后提供了两种应用模型：

* Ability组件：包含UI界面，提供展示UI的能力，主要用于和用户交互。
* ExtensionAbility组件：提供特定场景的扩展能力，满足更多的使用场景。

## 在模块中添加Ability

1. 在工程目录选中对应的模块，单击鼠标右键，选择**新建 > Ability** 。
2. 设置**Ability名称**，单击**确认**完成创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/a997xFzWQoOkDFskSJGmEA/zh-cn_image_0000002791841142.png?HW-CC-KV=V1&HW-CC-Date=20261201T092130Z&HW-CC-Expire=31536000000&HW-CC-Sign=A76AFB42813147C642C7C48B6F6069435C8C56D279A5ABF4EFE4811AD26C167B "点击放大")

## 在模块中添加Extension Ability

1. 在工程中选中对应的模块，单击鼠标右键，选择**新建> Extension Ability**，选择不同的场景类型 。
   * **Accessibility**：用于提供[辅助功能业务/无障碍](../doccenter-capabilities/accessibilitykit-overview.md)能力。
   * **InputMethod**：用于提供输入法功能业务的能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/FOUdUys2R52X9nD0Y4IvAA/zh-cn_image_0000002820721083.png?HW-CC-KV=V1&HW-CC-Date=20261201T092130Z&HW-CC-Expire=31536000000&HW-CC-Sign=88F298C2715347E4A085FEB81CC904EFF197433AB3109EF7CD21DB8450CE9D44 "点击放大")
2. 设置**Ability名称**，单击**确认**完成Extension Ability创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/nkdwK2-zRpqO5ztPyjt_-w/zh-cn_image_0000002792001116.png?HW-CC-KV=V1&HW-CC-Date=20261201T092130Z&HW-CC-Expire=31536000000&HW-CC-Sign=93DF230B13CB3501EAA96C7B08E7478228230137E54F74996CD31DC0AD0BF2DA "点击放大")
