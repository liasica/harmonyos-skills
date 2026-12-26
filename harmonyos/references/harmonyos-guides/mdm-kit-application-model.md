---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/mdm-kit-application-model
title: 应用模型
breadcrumb: 指南 > 系统 > 基础功能 > MDM Kit（企业设备管理服务） > 应用模型
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:22+08:00
doc_updated_at: 2026-12-15
content_hash: sha256:5d607f795c6e194df1230eee7903eb353ee07fb314585ccaed73b3e31c9f3f3f
---

## 概述

应用模型是系统为开发者提供的应用程序所需能力的抽象提炼，它提供了应用程序必需的组件和运行机制。借助应用模型，开发者可以基于一套统一的模型进行应用开发，使应用开发更简单、高效。

## Admin组件的基础概念

[企业设备管理扩展能力](mdm-kit-term.md#enterpriseadminextensionability企业设备管理扩展能力)组件，是[MDM应用](mdm-kit-term.md#mdm应用)的必备组件。开发MDM应用时，需要定义一个[EnterpriseAdminExtensionAbility](../harmonyos-references/js-apis-enterpriseadminextensionability.md)类型的[ExtensionAbility](../harmonyos-references/js-apis-app-ability-extensionability.md)组件用于激活MDM应用，该组件被激活后将作为独立的后台进程存在。

### 进程模型

MDM应用进程模型继承于普通应用[进程模型](process-model-overview.md)，在普通应用模型基础上MDM应用会多一个独立的EnterpriseAdmin进程，MDM应用的Admin组件被激活后，EnterpriseAdmin进程会被创建，EnterpriseAdmin进程作为设备管理应用的后台进程，用于接收MDM应用的激活、解除激活等事件的回调。EnterpriseAdmin进程的生命周期不受到主进程的影响，由系统管理其生命周期。Admin组件的激活方式不同，EnterpriseAdmin进程的生命周期的[管理方式](mdm-kit-application-model.md#admin组件激活规格的差异)也不同。

**图1** MDM应用进程模型

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/7RQjKO_KT7GiCcTe-UwSaQ/zh-cn_image_0000002815738434.png?HW-CC-KV=V1&HW-CC-Date=20261226T232822Z&HW-CC-Expire=31536000000&HW-CC-Sign=82FB7CCC4A9AA02B09492CA38B23B477DC7F3120A0F3A351596FE82A25C3DDFD)

### EnterpriseAdmin进程的生命周期

Admin组件被激活后有独立的进程，支持系统状态变更回调。与应用的主进程分属不同的进程，进程的启停由[EDM](mdm-kit-term.md#enterprise-device-manager-edm企业设备管理)服务管理，应用处于后台时Admin进程也可以运行。

**图2** MDM应用处于前台并且已经激活时

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/53E9j6gfSca7igMzpLTQHA/zh-cn_image_0000002815578464.png?HW-CC-KV=V1&HW-CC-Date=20261226T232822Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3D6A3631E3A043C9CC0DEAF6F4CC146369601E33F275795D8AFD36974DA0539)

**图3** 存在MDM应用的前台进程和EnterpriseAdmin进程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/PlR4p_vRTG2hHQnXLkHQBg/zh-cn_image_0000002843858207.png?HW-CC-KV=V1&HW-CC-Date=20261226T232822Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD749D521D1EC218716653120A5C76ADBD97D507D98F7FFB09D1F37066D0C264)

**图4** 应用主进程停止时，EnterpriseAdmin进程仍然运行

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/0kZ-XXhbSaimkvKVq0LqvQ/zh-cn_image_0000002843778227.png?HW-CC-KV=V1&HW-CC-Date=20261226T232822Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8FEA8CCFF0A5DEFC8289E7D263B31EFAC215B079FB80C7DD5E78D1261AE1A35)

**图5** EnterpriseAdmin进程支持系统事件回调

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/j4DAWh_ZRtKmPF6sWZOGPg/zh-cn_image_0000002815738436.png?HW-CC-KV=V1&HW-CC-Date=20261226T232822Z&HW-CC-Expire=31536000000&HW-CC-Sign=52269A34309D01DD2F3180030A02D997C7A7520D137163AAFD171F985D3D2633)

* onAdminEnabled：当MDM应用的Admin组件被激活时的事件回调。
* onAdminDisabled：当MDM应用的Admin组件被解除激活时的事件回调。
* onAppStart：应用启动的事件回调，回调的参数中包含应用包名。需要通过[adminManager.subscribeManagedEventSync](../harmonyos-references/js-apis-enterprise-adminmanager.md#adminmanagersubscribemanagedeventsync)接口注册MANAGED\_EVENT\_APP\_START事件才能收到此回调。
* onAppStop：应用停止的事件回调，回调的参数中包含应用包名。需要通过[adminManager.subscribeManagedEventSync](../harmonyos-references/js-apis-enterprise-adminmanager.md#adminmanagersubscribemanagedeventsync)接口注册MANAGED\_EVENT\_APP\_STOP事件才能收到此回调。
* onBundleAdded：应用安装事件回调，回调的参数中包含应用包名和用户ID。需要通过[adminManager.subscribeManagedEventSync](../harmonyos-references/js-apis-enterprise-adminmanager.md#adminmanagersubscribemanagedeventsync)接口注册MANAGED\_EVENT\_BUNDLE\_ADDED事件才能收到此回调。
* onBundleRemoved：应用卸载事件回调，回调的参数中包含应用包名和用户ID。需要通过[adminManager.subscribeManagedEventSync](../harmonyos-references/js-apis-enterprise-adminmanager.md#adminmanagersubscribemanagedeventsync)接口注册MANAGED\_EVENT\_BUNDLE\_REMOVED事件才能收到此回调。
* 更多事件回调请参考[ManagedEvent](../harmonyos-references/js-apis-enterprise-adminmanager.md#managedevent)。

### Admin组件激活规格的差异

Admin组件有不同的激活方式，可以通过不同的接口，例如[adminManager.enableDeviceAdmin](../harmonyos-references/js-apis-enterprise-adminmanager.md#adminmanagerenabledeviceadmin23)，[adminManager.startAdminProvision](../harmonyos-references/js-apis-enterprise-adminmanager.md#adminmanagerstartadminprovision15)，激活后所具备的能力也有不同。详情如下表所示：

| 特性 | SDA | DA | BDA |
| --- | --- | --- | --- |
| 防卸载能力 | 禁止用户卸载 | 默认情况下用户可以卸载 | 禁止卸载 |
| MDM管控接口调用权限 | 支持所有public管控接口 | 支持所有public管控接口 | 支持申请ohos.permission.PERSONAL\_MANAGE\_RESTRICTIONS权限可调用的接口 |
| 角色支持数量 | 最多1个 | 最多10个 | 无数量限制 |

**说明** 

1. BDA与其他Admin角色不能同时存在。
2. SDA和DA同时存在的数量加起来最多10个。SDA具备管理其他DA应用的能力（激活/解除激活），而DA仅能对设备进行管控，无法管理其他DA应用。当MDM应用激活为SDA时，具备管控其他DA的能力，可以通过调用[adminManager.enableDeviceAdmin](../harmonyos-references/js-apis-enterprise-adminmanager.md#adminmanagerenabledeviceadmin23)接口激活其他DA应用，或调用[adminManager.disableDeviceAdmin](../harmonyos-references/js-apis-enterprise-adminmanager.md#adminmanagerdisabledeviceadmin23)接口解除激活其他DA应用。

## 管控接口授权原理

MDM应用的Admin组件需经企业授权方可生效。具体而言，企业需要通过调用MDM Kit接口进行Admin组件的激活。在此操作之前，该组件仅处于声明状态，不具备实际能力，Admin组件激活之后，在MDM应用的任意进程，都可以调用MDM管控接口。

### 管控接口权限校验机制

MDM管控接口使用[ACL授权](app-permission-mgmt-overview.md#权限机制中的基本概念)进行访问权限校验，同时会校验Admin组件的激活状态与激活类型。MDM应用调用MDM管控接口时须同时具备上述三个条件，否则调用会报错[9200001](../harmonyos-references/errorcode-enterprisedevicemanager.md#section9200001-应用没有激活成设备管理器)、[201](../harmonyos-references/errorcode-universal.md#section201-权限校验失败)或[9200002](../harmonyos-references/errorcode-enterprisedevicemanager.md#section9200002-设备管理器权限不够)。

**图6** EDM服务校验逻辑

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/6Ktx-LYnQ-CaViYN6efK4A/zh-cn_image_0000002815578466.png?HW-CC-KV=V1&HW-CC-Date=20261226T232822Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B7B4564CABE55232541C93793465AD3CC0CA447C5787083AB5A6EB51069C1F4)
