---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-add-new-ability
title: 添加Ability
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 添加Ability
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:27+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:96fff62b6600cfebc6df14ec5ac1bcc34cc8582fc1b932435537c3d25a63a574
---

Ability是应用/元服务所具备的能力的抽象，应用的一个Module可以包含一个或多个Ability，元服务仅包含一个Ability。应用/元服务先后提供了两种应用模型：

* FA（Feature Ability）模型： API 7开始支持的模型，已经不再主推。
* Stage模型：HarmonyOS 3.1 Developer Preview版本开始新增的模型，是目前主推且会长期演进的模型。在该模型中，由于提供了AbilityStage、WindowStage等类作为应用组件和Windows窗口的“舞台”，因此称这种应用模型为Stage模型。

  Stage模型包含两种Ability组件类型：

  + UIAbility组件：包含UI界面，提供展示UI的能力，主要用于和用户交互。详细介绍请参见[UIAbility组件概述](uiability-overview.md)。
  + ExtensionAbility组件：提供特定场景的扩展能力，满足更多的使用场景。详细介绍请参见[ExtensionAbility概述](extensionability-overview.md)。元服务暂不支持使用ExtensionAbility组件。

## Stage模型添加Ability

### 在模块中添加UIAbility

1. 选中对应的模块，单击鼠标右键，选择**New > Ability**。
2. 设置Ability名称，选择是否在设备主屏幕上显示该功能的启动图标，单击**Finish**完成Ability创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/r_5HdUhVR4C6pszXajugLQ/zh-cn_image_0000002792864004.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F6E90B82A49364CF10E0D63AEEE485C6EB3257FB78E30584C050D9BDC1E1F54)

### 在模块中添加Extension Ability

从DevEco Studio 6.1.0 Beta2版本开始，支持在API 23及以上Car设备工程的模块中添加RemoteNotificationAbility。

从26.0.0版本开始，支持在API 26.0.0及以上工程的模块中添加Agent、AgentUI。

1. 在工程中选中对应的模块，单击鼠标右键，选择**New > Extension Ability**，选择不同的场景类型 。当前仅Application工程支持创建Extension Ability。
   * 若创建的模块类型为HAP，支持创建如下Extension Ability：
     + **EmbeddedUIExtensionAbility**：用于提供[跨进程界面嵌入](embeddeduiextensionability.md)的能力。
     + **Backup****Ability**：用于提供[备份及恢复应用数据](app-file-backup-overview.md)的能力。
     + **WorkScheduler**：用于提供[延迟任务](work-scheduler.md)的相关能力。
     + **RemoteNotificationAbility**：用于提供获取场景化消息数据和生命周期销毁的回调的通知能力，当前仅支持在Phone、Tablet、2in1、Car设备中使用。
     + **Driver**：用于提供[驱动相关扩展框架](driverextensionability.md)。仅在当前工程的设备类型只含有2in1设备时，支持创建该类型。
     + **Agent：**用于提供[智能体扩展](agent-extension-ability.md)的能力。
     + **A****gentUI****：**用于提供[接入端侧Agent UI界面显示](../harmonyos-references/js-apis-agent-agentuiextensionability.md)的能力。
   * 若创建的模块类型为HAR或HSP，支持创建以下两种Extension Ability：
     + **EmbeddedUIExtensionAbility**：用于提供[跨进程界面嵌入](embeddeduiextensionability.md)的能力。
     + **WorkScheduler**：用于提供[延迟任务](work-scheduler.md)的相关能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/EkBx_PCwS_OuOfxvGxP9Ow/zh-cn_image_0000002793023964.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEED7CC947BB9091D0A9680507AA59CDEF39C868B6E64398C1F55509FB28E4A8)
2. 设置Ability名称，单击Finish完成Extension Ability创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/bupXK8mJTzWSZfYmrC0Kdg/zh-cn_image_0000002821743907.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=241DCE69586BAE4E40F5E91ECFEB61D9BC8E320CB6CD8DA42E3BAD115C604459)

## FA模型添加Ability

### 创建Particle Ability

1. 选中对应的模块，单击鼠标右键，选择**New > Ability** ，然后选择对应的Data Ability/Service Ability模板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/OY8DGvmiQUKb0B9v5qP9dw/zh-cn_image_0000002821823911.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=14D76CC632ECBBD3613866CDD3EC281052D84D29B7514A53B62E4174FB315181)
2. 根据选择的Ability模板，设置Ability的基本信息。
   * **Ability name**：Ability类名称，由大小写字母、数字和下划线组成。
   * **Language**：该Ability使用的开发语言。
3. 单击**Finish**完成Ability的创建，可以在工程目录对应的模块中查看和编辑Ability。

### 创建Feature Ability

1. 选中对应的模块，单击鼠标右键，选择**New > Ability** ，然后选择对应的Page Ability模板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/NgmASI_JTe2Rqea-EwV4XA/zh-cn_image_0000002821823909.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEBCEFA4A4B5D46BE2677433AAAFBF68A47B7F7AFA27E8B1D880F01B2F5853F7)
2. 根据选择的Ability模板，设置Ability的基本信息。
   * **Ability name**：Ability类名称，由大小写字母、数字和下划线组成。
   * **Launcher ability**：表示该Ability在终端桌面上是否有启动图标，一个HAP可以有多个启动图标，来启动不同的FA。
   * **Language**：该Ability使用的开发语言。
3. 单击**Finish**完成Ability的创建，可以在工程目录对应的模块中查看和编辑Ability。
