---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/screentimeguard-start-app-picker
title: 拉起应用选择页
breadcrumb: 指南 > 应用服务 > Screen Time Guard Kit（屏幕时间守护服务） > 应用选择页 > 拉起应用选择页
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:42+08:00
doc_updated_at: 2026-09-23
content_hash: sha256:34509ce5be875ae9170421d6a39734c1e9b7819fdd8151bd68c40785141c681f
---

## 场景介绍

在需要为指定应用设置管控规则的场景下，管控应用通过调用拉起应用选择页的接口拉起选择页后，使得用户能够选择目标应用。在用户选择完毕并点击完成按钮后，接口会返回选中应用的token。管控应用获取到目标应用的token后，可以根据token为选定应用设置管控规则。

## 用户体验设计

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/-_ddbCPyRqKxfAB2LfHIsw/zh-cn_image_0000002840746157.png?HW-CC-KV=V1&HW-CC-Date=20261225T000042Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EFC1DC318B8F9CE80DF04E4C409155F9E70F82549F2C7ACDBBC3E2FA5F100C2)

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/yTrQswfvSlq8wQOdoeopSQ/zh-cn_image_0000002840626167.png?HW-CC-KV=V1&HW-CC-Date=20261225T000042Z&HW-CC-Expire=31536000000&HW-CC-Sign=C97E64D0F2F6E2AFC1A5D9664484E30F2055E03D0ABBBDDBD0379CDFFACADB80)

流程说明：

1. 应用调用拉起应用选择页的接口，拉起健康使用设备查询开发者是否已申请权限，以及用户是否授权。
2. 若开发者没有权限或用户没有授权，则抛出相应错误码。若开发者有权限且用户已授权，应用将拉起应用选择列表，并根据传入应用token信息预勾选对应应用。
3. 应用选择页将用户选中的应用列表转化为token列表返回给调用接口的应用。

## 接口说明

拉起应用选择页关键接口如下表所示：

| 接口名 | 描述 |
| --- | --- |
| [startAppPicker](../harmonyos-references/screentimeguard-app-picker.md#startapppicker)(context: [common.Context](../harmonyos-references/js-apis-inner-application-context.md), appSelection: [guardService.AppInfo](../harmonyos-references/screentimeguard-guardservice.md#appinfo)): Promise<string[]> | 拉起应用选择页。 |

**说明** 

1. 为保证系统基础功能正常，电话、时钟、联系人、设置、未成年人模式等不会出现在应用选择列表中。
2. 为确保管控逻辑清晰，管控发起应用本身和已授权的管控应用不会出现在应用选择列表中。

## 开发前提

拉起应用选择页需要申请用户授权，请先参考[请求用户授权](screentimeguard-request-user-auth.md)章节完成用户授权。

## 开发步骤

1. 导入相关模块。

   ```typescript
   import { appPicker } from '@kit.ScreenTimeGuardKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   ```
2. 调用startAppPicker，拉起应用选择页。

   ```typescript
   private async getAppTokens(selectedAppTokens: string[]): Promise<string[]> {
     try {
       let newSelectedAppTokens: string[] =
         await appPicker.startAppPicker(this.getUIContext().getHostContext(), { appTokens: selectedAppTokens });
       return newSelectedAppTokens;
     } catch(error) {
       let err: BusinessError = error as BusinessError;
       hilog.error(0x0000, 'GuardService',
         `startAppPicker fail, errCode is ${err.code}, errMessage is ${err.message}`);
       return selectedAppTokens;
     }
   }
   ```
