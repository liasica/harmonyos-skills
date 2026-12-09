---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/screentimeguard-remove-guard-strategy
title: 删除策略
breadcrumb: 指南 > 应用服务 > Screen Time Guard Kit（屏幕时间守护服务） > 守护策略管理 > 删除策略
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:53+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:245ae5a21fa92078eececc66e1edbc7e4da50984b107fb7ce635c3c4e408c60e
---

## 场景介绍

当管控应用希望删除现有的屏幕时间守护规则时，可以调用删除管控策略的接口。根据参数中传入的策略名删除对应的策略。一旦策略被删除，系统将不再根据该规则对用户的屏幕使用行为进行管控。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/blzvBt6RRYi2NYKnzKthrg/zh-cn_image_0000002801148432.png?HW-CC-KV=V1&HW-CC-Date=20261209T043853Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE62FE0A979EB423978F1878C37EBB40A06BB12A0B3E8A585C12D9F3F5156AA3)

流程说明：

1. 应用调用删除管控策略的接口，拉起健康使用设备查询本应用是否已申请权限，以及用户是否对本应用授权。
2. 若开发者没有权限或用户没有授权，则抛出相应错误码。若开发者有权限且用户已授权，则解析参数中传入的策略名称，判断策略是否存在。
3. 若策略不存在，则抛出相应错误码；若存在，则查询该策略是否正在执行。
4. 若策略在执行，则会先停止管控策略再删除。

## 接口说明

删除策略的关键接口如下表所示：

| 接口名 | 描述 |
| --- | --- |
| [removeGuardStrategy](../harmonyos-references/screentimeguard-guardservice.md#removeguardstrategy)(strategyName: string): Promise<void> | 删除管控策略。 |

## 开发前提

删除管控策略需要申请用户授权，请先参考[请求用户授权](screentimeguard-request-user-auth.md)章节完成用户授权。

## 开发步骤

1. 导入相关模块。

   ```typescript
   import { guardService } from '@kit.ScreenTimeGuardKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   ```
2. 调用removeGuardStrategy，删除管控策略。

   ```typescript
   private async removeStrategy(strategyName: string): Promise<void> {
     try {
       await guardService.removeGuardStrategy(strategyName);
     } catch (error) {
       let err: BusinessError = error as BusinessError;
       hilog.error(0x0000, 'GuardService',
         `removeGuardStrategy failed, errCode is ${err.code}, errMessage is ${err.message}`);
     }
   }
   ```
