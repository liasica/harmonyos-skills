---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/share-introduction
title: Share Kit简介
breadcrumb: 指南 > 应用服务 > Share Kit（分享服务） > Share Kit简介
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:49+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:4ea78799e089d760c165ed47790cfa51e8a7c1a8ed31edc0487fc53b94f8f14f
---

Share Kit（分享服务）为应用提供文本、图片、视频等内容跨应用、跨端分享能力。

应用把需要分享的内容和预览样式配置给Share Kit，Share Kit将根据不同的场景进行使用：

* 针对应用间分享的场景，根据分享的数据类型、数量等信息构建分享面板，为用户提供内容预览、推荐分享联系人、关联应用及操作界面，便于用户快速选择分享应用或操作，将内容分发到目标应用。
* 针对跨端分享的场景，根据分享的数据类型、数量等信息构建预览界面，用于跨端分享。

如果应用需要显示在分享面板，则需要构建数据处理能力并按照配置要求在应用配置文件中声明，社交类应用可以通过[意图框架](intents-introduction.md)接口捐献联系人信息，可以让用户一步分享到应用内的指定用户。

Share Kit提供的[SampleCode示例工程](https://gitcode.com/harmonyos_samples/share-kit_-sample-code_-clientdemo_-arkts)体现了系统分享接入模式、文本/图片等分享示例、碰一碰分享示例及卡片模板，可参考该工程进行应用的相关内容开发。

**图1** 手机分享面板效果图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/pQz9qfAySi6LRoXfUR9log/zh-cn_image_0000002826632883.png?HW-CC-KV=V1&HW-CC-Date=20261201T092049Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CB2A748DAEA0896E2B973F79A4A01CF6155F5855C0AF3CDE2B845A52A7498FB)

**图2** 手机碰一碰跨端发起华为分享效果图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/btF6mIaRQjqG5NfMtkOi4A/zh-cn_image_0000002826512941.gif?HW-CC-KV=V1&HW-CC-Date=20261201T092049Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8CD6B78F184C59805FA7A4031C59993E3CCBD63103E232E464ED8FF40FCC3F6)

**图3** 手机与PC/2in1设备碰一碰分享效果图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/hFabFsHjRQmhR774cTnDqQ/zh-cn_image_0000002798152946.gif?HW-CC-KV=V1&HW-CC-Date=20261201T092049Z&HW-CC-Expire=31536000000&HW-CC-Sign=62C80B5F33E96E74780D0FEA35FA84582876FC125B449FAE210B252E64AB95BC)

## 基本概念

* 宿主应用

  分享行为的发起者。通过调用分享接口，配置分享的内容、预览样式等信息后展示分享面板。
* 目标应用

  分享内容的接收者。需要在应用中构建数据处理能力并按照目标应用接入指南进行能力声明，使得包管理服务可以识别应用支持的能力。
* 内容区

  负责显示分享内容标题、预览、选择等信息，供用户选择。
* 推荐区

  对接华为分享和[意图框架](intents-introduction.md)，通过算法高效、精准推荐能够处理内容的设备和目标应用用户。
* 分享方式区

  通过HarmonyOS的包管理服务获取支持分享内容的目标应用。支持2种跳转方式：

  1. 跳转目标应用内UIAbility组件。
  2. 跳转目标应用提供的ExtensionAbility组件（以下称为“分享详情页”）。

  应用组件需通过在[module.json5配置文件](module-configuration-file.md)中配置UIAbility组件和ExtensionAbility组件的描述信息，以声明支持分享的能力。
* 操作区

  内容相关的操作，由系统提供的复制、保存、另存为、打印等能力。

## 运行机制

**图4** 分享运行机制

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/1sJTyo8mTpO_L3khX-Wt2Q/zh-cn_image_0000002797993018.png?HW-CC-KV=V1&HW-CC-Date=20261201T092049Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF57F649A28267670C4A2CD182B6780C15392B5F97CCEBF92FC75CFE40A4F6F0)

| 应用类型 | 相关逻辑 |
| --- | --- |
| 宿主应用 | 宿主应用需要对可分享的内容提供分享入口，在用户点击分享时，配置分享内容到分享，拉起系统分享面板。  - [通过分享面板发起分享](share-mobilephone-app-share.md)  - [碰一碰分享](knock-share-between-phones-overview.md) |
| 目标应用 | 1. 需要在应用中构建具有数据处理能力组件，包括以下两种分享方式。  - [应用内处理分享内容](share-interface-description.md)  - [分享详情页处理分享内容](share-sec-panel.md)  2. （可选）社交类应用可遵照[意图框架](intents-introduction.md)接入规范把最近分享行为联系人相关信息捐献到[意图框架](intents-introduction.md)，Share Kit可从[意图框架](intents-introduction.md)获取推荐信息，当用户选择推荐的联系人时，会把联系人信息随分享数据一起给到目标应用，目标应用可以根据联系人信息直接一步发送内容给指定用户。 |

## 约束与限制

| 能力 | 支持设备 |
| --- | --- |
| 系统分享 | 支持Phone、Tablet和PC/2in1设备，并在TV设备上支持部分功能（仅支持分享到周边设备，不支持系统操作及分享给其他应用）。 |
| 碰一碰分享 | 支持Phone和PC/2in1设备，并从6.1.0(23)版本开始支持Tablet设备。 |
| 隔空传送 | 支持Phone、Tablet和PC/2in1设备。 |

### 使用限制

* 宿主应用和目标应用定义数据类型须遵照[UDMF](unified-data-definition-overview.md)（统一数据管理框架）定义的[UTD](uniform-data-type-descriptors.md)（统一类型描述符）规范。目标应用需要在应用配置文件中，配置支持的类型。如支持全部图片类型，可声明为：general.image。
* 宿主应用单次分享可配置[SharedData](../harmonyos-references/share-system-share.md#shareddata)总量不能超过[Want字段的约束限制](../doccenter-references/api/js-apis-app-ability-want.md#约束限制)（包含Want数据本身），且分享条目总量不能超过500条。

## 模拟器支持情况

本Kit支持模拟器。

模拟器与真机存在通用差异，详情请参见“[模拟器与真机的差异](ide-emulator-specification.md)”。
