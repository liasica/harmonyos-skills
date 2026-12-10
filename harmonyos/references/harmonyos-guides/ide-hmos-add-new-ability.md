---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-add-new-ability
title: 添加Ability
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 开发环境搭建 > 工程创建 > 模块管理 > 添加Ability
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:58+08:00
doc_updated_at: 2026-11-06
content_hash: sha256:07414d42b46bd83bc101930e6b1ed338e2bc4f87dc1dae8770a7d5493276d906
---

Ability是应用/元服务所具备的能力的抽象，应用的一个Module可以包含一个或多个Ability，元服务仅包含一个Ability。应用/元服务先后提供了两种应用模型：

* Ability组件：包含UI界面，提供展示UI的能力，主要用于和用户交互。
* ExtensionAbility组件：提供特定场景的扩展能力，满足更多的使用场景。

## 在模块中添加Ability

1. 在工程目录选中对应的模块，单击鼠标右键，选择**新建 > Ability** 。
2. 设置**Ability名称**，单击**确认**完成创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/uGFc0N5hSPKOO_DNd9qHPg/zh-cn_image_0000002798591290.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=93E07F1597F8AD992DD98B8BD103267AA12CCC867053345EBAFE62899ED22148 "单击放大")

## 在模块中添加Extension Ability

1. 在工程中选中对应的模块，单击鼠标右键，选择**新建> Extension Ability**，选择不同的场景类型 。
   * **Accessibility**：用于提供[辅助功能业务/无障碍](../doccenter-capabilities/accessibilitykit-overview.md)能力。
   * **InputMethod**：用于提供输入法功能业务的能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/ytbatMT-SMiVRr-GyfIi2w/zh-cn_image_0000002827191133.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FAB501CE8789CB2113B08E18C0ADC26BE76BCBC37F4002CA8EA6A6D83332503 "单击放大")
2. 设置**Ability名称**，单击**确认**完成Extension Ability创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/vMluwTmTS1auz0atR_9_2A/zh-cn_image_0000002798751208.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7C840B8ED17E087D83A16A9C4458D8EA6DA58170610CEE204739A1038CF55D2 "单击放大")
