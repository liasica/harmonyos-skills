---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/screentimeguard-switch-state-change-callback
title: 健康使用设备授权列表页中应用授权开关打开/关闭时触发回调
breadcrumb: 指南 > 应用服务 > Screen Time Guard Kit（屏幕时间守护服务） > 用户授权管理 > 健康使用设备授权列表页中应用授权开关打开/关闭时触发回调
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:48+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:9506a7f60e5265b81799f8fe6b1d04a2dc11e354ef0a18ec14b19110d2fe7d79
---

## 场景介绍

当用户通过健康使用设备的授权列表页开启或关闭应用的授权开关时，系统会执行[TimeGuardExtensionAbility](../harmonyos-references/screentimeguard-timeguardextensionability.md)中的回调方法，以此支持管控应用感知用户授权状态的变化。

**说明** 

1. 健康使用设备授权列表页（访问入口为：设置-健康使用设备-右上角四点设置![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/vZxwV4zuSNSVGwf9rLji5w/zh-cn_image_0000002826632873.png?HW-CC-KV=V1&HW-CC-Date=20261201T092048Z&HW-CC-Expire=31536000000&HW-CC-Sign=91294B6D3632D428000B91D1233FB6EFE3D1303E15FE138E14EF14A0D2010B96)-可访问健康使用设备的应用），用于统一管理所有管控应用的用户授权。
2. 若用户已设置健康使用设备的密码，则在此页面取消应用授权时需要输入相应的密码。
3. 管控应用调用Screen Time Guard Kit接口获取授权或者取消授权时，不会触发onUserAuthSwitchOn/onUserAuthSwitchOff回调方法。只有在健康使用设备授权列表页操作授权开关时才会触发。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/MKuYYnYpRpqxAaonnCIWUA/zh-cn_image_0000002826512931.png?HW-CC-KV=V1&HW-CC-Date=20261201T092048Z&HW-CC-Expire=31536000000&HW-CC-Sign=578802EABC12219E88FFE2BEAFF6FC67BFF9D9DA152C2EBF4D2835875DE6AAD4)

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/-hTqSETHRGC1I3gpHH4vOg/zh-cn_image_0000002798152936.png?HW-CC-KV=V1&HW-CC-Date=20261201T092048Z&HW-CC-Expire=31536000000&HW-CC-Sign=F32CC2D4A2EDD2647A31A372933C3E057FB91E05695DD6D9BDF70246468F79FC)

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
