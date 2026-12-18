---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/screentimeguard-switch-state-change-callback
title: 健康使用设备授权列表页中应用授权开关打开/关闭时触发回调
breadcrumb: 指南 > 应用服务 > Screen Time Guard Kit（屏幕时间守护服务） > 用户授权管理 > 健康使用设备授权列表页中应用授权开关打开/关闭时触发回调
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:51+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:74e31a01322519998921b25ba9af9567149cc141c08b1ec61dcd29cef1195cbd
---

## 场景介绍

当用户通过健康使用设备的授权列表页开启或关闭应用的授权开关时，系统会执行[TimeGuardExtensionAbility](../harmonyos-references/screentimeguard-timeguardextensionability.md)中的回调方法，以此支持管控应用感知用户授权状态的变化。

**说明** 

1. 健康使用设备授权列表页（访问入口为：设置-健康使用设备-右上角四点设置![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/HA37DcFcTYybjxtXWdkyEQ/zh-cn_image_0000002810365164.png?HW-CC-KV=V1&HW-CC-Date=20261218T232851Z&HW-CC-Expire=31536000000&HW-CC-Sign=A06453C95C7ADA9564102C3C575D563014C5F0B650AC008AAC0BDC7EDFCD203C)-可访问健康使用设备的应用），用于统一管理所有管控应用的用户授权。
2. 若用户已设置健康使用设备的密码，则在此页面取消应用授权时需要输入相应的密码。
3. 管控应用调用Screen Time Guard Kit接口获取授权或者取消授权时，不会触发onUserAuthSwitchOn/onUserAuthSwitchOff回调方法。只有在健康使用设备授权列表页操作授权开关时才会触发。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/L-02FOW5QQyNxZqrfdlINw/zh-cn_image_0000002838525063.png?HW-CC-KV=V1&HW-CC-Date=20261218T232851Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC9D828AA7FFA985C6E1DC47E2E26EB6CA272776C0997DBBFFE5366D7526098E)

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/TANM-mCbTgeeVkeu6KZ25g/zh-cn_image_0000002810525160.png?HW-CC-KV=V1&HW-CC-Date=20261218T232851Z&HW-CC-Expire=31536000000&HW-CC-Sign=C95194A698C0C37156352E120DE7FC5784BC135EE41F1C91E9917B8545149399)

流程说明（以关闭授权开关为例）：

1. 应用继承TimeGuardExtensionAbility，实现onUserAuthSwitchOn、onUserAuthSwitchOff方法，以监听用户授权状态。
2. 用户在健康使用设备的授权列表页中关闭授权开关后会拉起extension进程，执行TimeGuardExtensionAbility的onUserAuthSwitchOff回调。
3. onUserAuthSwitchOff回调执行，应用可以在该回调中执行特定逻辑。

## 接口说明

授权开关打开/关闭时的回调关键接口如下表所示：

| 接口名 | 描述 |
| --- | --- |
| [onUserAuthSwitchOn](../harmonyos-references/screentimeguard-timeguardextensionability.md#onuserauthswitchon)(): Promise<void> | 当用户授予授权时执行特定逻辑。 |
| [onUserAuthSwitchOff](../harmonyos-references/screentimeguard-timeguardextensionability.md#onuserauthswitchoff)(): Promise<void> | 当用户撤销授权时执行特定逻辑。 |

**说明** 

1. TimeGuardExtensionAbility与应用运行在不同进程，但共用沙箱。
2. TimeGuardExtensionAbility与应用无法直接传递数据，如需传递数据可以通过[用户首选项](../harmonyos-references/js-apis-data-preferences.md)/[数据库](../harmonyos-references/js-apis-data-relationalstore.md)等数据持久化手段进行传递，或者通过[公共事件模块](../harmonyos-references/js-apis-commoneventmanager.md)传递。

## 开发步骤

1. 导入相关模块。

   ```typescript
   import { TimeGuardExtensionAbility } from '@kit.ScreenTimeGuardKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   ```
2. 继承TimeGuardExtensionAbility，重写onUserAuthSwitchOn和onUserAuthSwitchOff回调。

   ```typescript
   export default class TimeGuardExtAbility extends TimeGuardExtensionAbility {
     // ...
     
     async onUserAuthSwitchOn(): Promise<void> {
       hilog.info(0x0000, 'TimeGuardExtensionAbility', 'onUserAuthSwitchOn');
     }

     async onUserAuthSwitchOff(): Promise<void> {
       hilog.info(0x0000, 'TimeGuardExtensionAbility', 'onUserAuthSwitchOff');
     }
   }
   ```
3. 在工程中entry模块的module.json5文件中的"extensionAbilities"节点添加如下代码。

   ```json5
   "extensionAbilities": [
     {
       "name": "TimeGuardExtAbility",
       "type": "screenTimeGuard",
       "srcEntry": "./ets/timeguardextability/TimeGuardExtAbility.ets",
       "exported": false,
       "skills": [
         {
           "actions": [
             "action.ohos.timeGuard.listener"
           ]
         }
       ],
     }
   ],
   ```
