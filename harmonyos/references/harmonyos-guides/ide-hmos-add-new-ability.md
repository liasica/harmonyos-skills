---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-add-new-ability
title: 添加Ability
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 开发环境搭建 > 工程创建 > 模块管理 > 添加Ability
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:30+08:00
doc_updated_at: 2026-11-06
content_hash: sha256:13425c3148e76ac0c50c2aff9d5807c9a70474cd24c294db3f24aa43d49c1b24
---

Ability是应用/元服务所具备的能力的抽象，应用的一个Module可以包含一个或多个Ability，元服务仅包含一个Ability。应用/元服务先后提供了两种应用模型：

* Ability组件：包含UI界面，提供展示UI的能力，主要用于和用户交互。
* ExtensionAbility组件：提供特定场景的扩展能力，满足更多的使用场景。

## 在模块中添加Ability

1. 在工程目录选中对应的模块，单击鼠标右键，选择**新建 > Ability** 。
2. 设置**Ability名称**，单击**确认**完成创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/JQIsZoCSQwWoGAEzyjAkuQ/zh-cn_image_0000002798591290.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=33B15A8A0171EB03AA3D7BBD8994A59E73F562384243ED0DA7D7AC971BC6ABA3 "单击放大")

## 在模块中添加Extension Ability

1. 在工程中选中对应的模块，单击鼠标右键，选择**新建> Extension Ability**，选择不同的场景类型 。
   * **Accessibility**：用于提供[辅助功能业务/无障碍](../doccenter-capabilities/accessibilitykit-overview.md)能力。
   * **InputMethod**：用于提供输入法功能业务的能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/au4qDoyRQUKlJAUTNkSl2g/zh-cn_image_0000002827191133.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=50B1733A03A23CB7A65FC443B52056CEAA902E5EC45DAF1370711EE269FCCFE7 "单击放大")
2. 设置**Ability名称**，单击**确认**完成Extension Ability创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/nPIYKwLNQQCNCoFcVsMKVw/zh-cn_image_0000002798751208.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=895FF30B36666FBCED98E5457CE2092369DEB521CAB599E005705FBAF89FD455 "单击放大")
