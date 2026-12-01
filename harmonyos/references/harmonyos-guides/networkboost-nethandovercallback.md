---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/networkboost-nethandovercallback
title: 连接迁移通知
breadcrumb: 指南 > 系统 > 网络 > Network Boost Kit（网络加速服务） > 连接迁移（多网切换） > 连接迁移通知
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:52+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:896ed3b6d36452a752911dc74d13cd812963906604141cb4671ef9d1fbd4ba6d
---

## 场景介绍

在弱网环境下，系统发起多网迁移（WiFi<->蜂窝，主卡<->副卡等）的过程中，给应用提供连接迁移开始和完成通知，应用根据连接迁移通知的建议进行重建，快速恢复业务，给用户带来平滑、高速、低时延的上网体验。

## 接口说明

具体API说明详见[接口文档](../harmonyos-references/networkboost-nethandover.md#nethandoveronhandoverchange)。

| 接口名 | 描述 |
| --- | --- |
| on(type: 'handoverChange', callback: Callback<HandoverInfo>): void | 订阅连接迁移。 |
| off(type: 'handoverChange', callback?: Callback<HandoverInfo>): void | 取消订阅连接迁移。 |

## 开发步骤

1. 导入Network Boost Kit模块。

   ```typescript
   import { netHandover } from '@kit.NetworkBoostKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   ```
2. 通过订阅的方式监听连接迁移信息。

   ```typescript
   try {
     netHandover.on('handoverChange', (info: netHandover.HandoverInfo) => {
       if (info.handoverStart) {
         // 连接迁移开始回调，应用按照HandoverStart的建议调整数传策略
         console.info('handover start');
       } else if (info.handoverComplete) {
         // 连接迁移完成回调，应用按照HandoverComplete的建议进行调速和重建恢复
         console.info('handover complete');
       }
     });
     // ...
   } catch (err) {
     console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
     // ...
   }
   ```
3. 当应用业务流程结束，取消订阅连接迁移变化信息。

   ```typescript
   try {
     netHandover.off('handoverChange');
     // ...
   } catch (err) {
     const error: BusinessError = err as BusinessError;
     console.error(`Failed to unregister handoverChange callback, code is ${error.code}, message is ${error.message}`);
     // ...
   }
   ```
