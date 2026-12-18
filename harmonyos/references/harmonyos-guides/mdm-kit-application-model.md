---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/mdm-kit-application-model
title: 应用模型
breadcrumb: 指南 > 系统 > 基础功能 > MDM Kit（企业设备管理服务） > 应用模型
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:55+08:00
doc_updated_at: 2026-12-15
content_hash: sha256:cd2dae4ce913532ea39d9a920fa39154b051925d6a4bebd0bbf6abe0b0f3ec52
---

## 概述

应用模型是系统为开发者提供的应用程序所需能力的抽象提炼，它提供了应用程序必需的组件和运行机制。借助应用模型，开发者可以基于一套统一的模型进行应用开发，使应用开发更简单、高效。

## Admin组件的基础概念

[企业设备管理扩展能力](mdm-kit-term.md#enterpriseadminextensionability企业设备管理扩展能力)组件，是[MDM应用](mdm-kit-term.md#mdm应用)的必备组件。开发MDM应用时，需要定义一个[EnterpriseAdminExtensionAbility](../harmonyos-references/js-apis-enterpriseadminextensionability.md)类型的[ExtensionAbility](../harmonyos-references/js-apis-app-ability-extensionability.md)组件用于激活MDM应用，该组件被激活后将作为独立的后台进程存在。

### 进程模型

MDM应用进程模型继承于普通应用[进程模型](process-model-overview.md)，在普通应用模型基础上MDM应用会多一个独立的EnterpriseAdmin进程，MDM应用的Admin组件被激活后，EnterpriseAdmin进程会被创建，EnterpriseAdmin进程作为设备管理应用的后台进程，用于接收MDM应用的激活、解除激活等事件的回调。EnterpriseAdmin进程的生命周期不受到主进程的影响，由系统管理其生命周期。Admin组件的激活方式不同，EnterpriseAdmin进程的生命周期的[管理方式](mdm-kit-application-model.md#admin组件激活规格的差异)也不同。

**图1** MDM应用进程模型

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/wGXCMGpHQOW8lGAf-B7TKg/zh-cn_image_0000002810524332.png?HW-CC-KV=V1&HW-CC-Date=20261218T232755Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A3EA847184EBDBAADD2517C097BFA25CA2828AA8FABB52F6FA8A609984FFC68)

### EnterpriseAdmin进程的生命周期

Admin组件被激活后有独立的进程，支持系统状态变更回调。与应用的主进程分属不同的进程，进程的启停由[EDM](mdm-kit-term.md#enterprise-device-manager-edm企业设备管理)服务管理，应用处于后台时Admin进程也可以运行。

**图2** MDM应用处于前台并且已经激活时

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/dbWMGuOXQZqEKqUT37MXvQ/zh-cn_image_0000002838484265.png?HW-CC-KV=V1&HW-CC-Date=20261218T232755Z&HW-CC-Expire=31536000000&HW-CC-Sign=43AE830AC9EAED51A72AD9CF15EFDD371F8C169C4B6AF179FDCFAC39BF084155)

**图3** 存在MDM应用的前台进程和EnterpriseAdmin进程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/TprlToeBSvWR-lwDU7AOKA/zh-cn_image_0000002810364338.png?HW-CC-KV=V1&HW-CC-Date=20261218T232755Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE36833947444968C20E55845CEBFFEBFCA2E8BD5D22A105B2F9293C333759A4)

**图4** 应用主进程停止时，EnterpriseAdmin进程仍然运行

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/l_GBz8cuQkO31j-au0wLEQ/zh-cn_image_0000002838524235.png?HW-CC-KV=V1&HW-CC-Date=20261218T232755Z&HW-CC-Expire=31536000000&HW-CC-Sign=36ACE32733915F879E5615DD00D107507481BC80942034BCB1AC066BEF6433A8)

**图5** EnterpriseAdmin进程支持系统事件回调

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/gLCrH-G6Rk-aQ01M9vOKkA/zh-cn_image_0000002810524334.png?HW-CC-KV=V1&HW-CC-Date=20261218T232755Z&HW-CC-Expire=31536000000&HW-CC-Sign=605D1CA552282F683770107DB0293DD821A80ACE19997C1CE5AC6C9AD8F01AC7)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/JZeFveeRSomomYzu3ictEw/zh-cn_image_0000002838484267.png?HW-CC-KV=V1&HW-CC-Date=20261218T232755Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8BEA87E1CD12F1240DC9BD815C7D3382607340D7FA699ADDEA0D3410D7A9984)
