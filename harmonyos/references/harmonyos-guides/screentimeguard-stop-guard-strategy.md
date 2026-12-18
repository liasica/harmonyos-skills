---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/screentimeguard-stop-guard-strategy
title: 停止策略
breadcrumb: 指南 > 应用服务 > Screen Time Guard Kit（屏幕时间守护服务） > 守护策略管理 > 停止策略
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:51+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:541781a2a9e7a59412ff27c6959dc2e195b44d58096f80b0724528abbe2a454f
---

## 场景介绍

当管控应用希望停止某个管控策略时，可以调用停止管控策略的接口。根据参数中传入的策略名，管控应用可以停止对应管控策略。一旦策略被停止，系统将不再依据该规则对用户的屏幕使用行为进行管控。

例如，在用户主动取消某项屏幕使用限制或在特定条件下临时关闭策略时，可通过调用此接口实现。该功能适用于需要动态调整策略的场景，帮助开发者灵活控制用户屏幕使用时长，提升用户体验。

## 用户体验设计

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/CHtIE6hsRhWYZJwFK8oaKg/zh-cn_image_0000002810365170.png?HW-CC-KV=V1&HW-CC-Date=20261218T232851Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC607A85AB016D3E67D15F5ABA698E4C565B7CD871BC1D42A677870132D2E920)

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/-YuK8LH7RTGOOIWvKY8vHA/zh-cn_image_0000002838525069.png?HW-CC-KV=V1&HW-CC-Date=20261218T232851Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F985EDFDD5F2DAA3A3F42C8B5A935E6F074BA589A30599BDE33F6A31ECF698F)

流程说明：

1. 应用继承TimeGuardExtensionAbility，实现onStop方法，此步非必需。
2. 应用调用停止管控策略的接口，会拉起健康使用设备查询本应用是否已申请权限、用户是否已给本应用授权。
3. 若开发者没有权限或用户没有授权，则抛出相应错误码。若开发者有权限且用户已授权，则解析参数中传入的策略名称，判断策略是否存在。
4. 若策略不存在，则抛出相应错误码；若存在，则查询该策略是否正在执行。
5. 若停止策略时正在执行策略，则策略会正常停止，健康使用设备会记录策略停止状态；若停止策略时策略并未执行，该接口将抛出策略未在执行中的错误码。
6. 策略生效期间停止策略，会拉起extension进程，执行TimeGuardExtensionAbility的onStop回调。在非策略生效期间停止策略，不会触发onStop回调。
7. 停止该策略后，若该应用不存在任何启动状态的策略，则该应用被设置为可卸载。
8. 停止该策略后，若设备中不存在任何启动状态的策略，则系统时间设置为可修改。

## 接口说明

停止策略的关键接口如下表所示：

| 接口名 | 描述 |
| --- | --- |
| [stopGuardStrategy](../harmonyos-references/screentimeguard-guardservice.md#stopguardstrategy)(strategyName: string): Promise<void> | 根据策略名称，停止其管控策略。 |
| [onStop](../harmonyos-references/screentimeguard-timeguardextensionability.md#onstop)(strategyName: string): Promise<void> | 在策略结束时执行特定逻辑。 |

## 开发前提

停止管控策略需要申请用户授权，请先参考[请求用户授权](screentimeguard-request-user-auth.md)章节完成用户授权。

## 停止管控策略

1. 导入相关模块。

   ```typescript
   import { guardService } from '@kit.ScreenTimeGuardKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   ```
2. 调用stopGuardStrategy，停止管控策略。

   ```typescript
   private async stopStrategy(strategyName: string): Promise<void> {
     try {
       await guardService.stopGuardStrategy(strategyName);
       // ...
     } catch (error) {
       let err: BusinessError = error as BusinessError;
       hilog.error(0x0000, 'GuardService',
         `stopGuardStrategy failed, errCode is ${err.code}, errMessage is ${err.message}`);
     }
   }
   ```

## 接收管控策略失效回调（可选）

开发者若需要在策略失效时执行特定逻辑（如发送通知提醒用户），可以通过接收策略失效时的回调来实现。

1. 导入相关模块。

   ```typescript
   import { TimeGuardExtensionAbility } from '@kit.ScreenTimeGuardKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   ```
2. 继承TimeGuardExtensionAbility，重写onStop回调。

   ```typescript
   export default class TimeGuardExtAbility extends TimeGuardExtensionAbility {
     // ...

     async onStop(strategyName: string): Promise<void> {
       hilog.info(0x0000, 'TimeGuardExtensionAbility', `Strategy-${strategyName} onStop`);
     }
     
     // ...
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
