---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/asset-js-sync
title: 同步（备份恢复）关键资产(ArkTS)
breadcrumb: 指南 > 系统 > 安全 > Asset Store Kit（关键资产存储服务） > Asset Store Kit开发指导(ArkTS) > 同步（备份恢复）关键资产(ArkTS)
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:49+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:823a367c507138362d712d28bda563299c36b4ae5096314071e97e7b1b8a56b0
---

## 新增支持同步的关键资产

新增密码demo\_pwd（别名demo\_alias），附属信息为demo\_label，支持同步的关键资产。

1. 引用头文件，定义工具函数。

   ```typescript
   import { asset } from '@kit.AssetStoreKit';
   import { util } from '@kit.ArkTS';
   import { BusinessError } from '@kit.BasicServicesKit';

   function stringToArray(str: string): Uint8Array {
     let textEncoder = new util.TextEncoder();
     return textEncoder.encodeInto(str);
   }
   ```
2. 参考如下示例代码，进行业务功能开发。

   ```typescript
   let attr: asset.AssetMap = new Map();
   attr.set(asset.Tag.SECRET, stringToArray('demo_pwd'));
   attr.set(asset.Tag.ALIAS, stringToArray('demo_alias'));
   attr.set(asset.Tag.DATA_LABEL_NORMAL_1, stringToArray('demo_label'));
   attr.set(asset.Tag.SYNC_TYPE, asset.SyncType.TRUSTED_DEVICE); // 需指定在可信设备间同步（如新旧设备间克隆）。
   try {
     asset.add(attr).then(() => {
       console.info(`Succeeded in adding Asset with sync.`);
       // ...
     }).catch((err: BusinessError) => {
       console.error(`Failed to add Asset with sync. Code is ${err.code}, message is ${err.message}`);
       // ...
     })
   } catch (error) {
     let err = error as BusinessError;
     console.error(`Failed to add Asset with sync. Code is ${err?.code}, message is ${err?.message}`);
     // ...
   }
   ```

## 接入备份恢复扩展能力

为触发应用数据备份恢复，需要[应用接入数据备份恢复](app-file-backup-extension.md)。

## 查询关键资产同步结果

### 接口介绍

从API版本20开始，系统提供异步接口[asset.querySyncResult()](../harmonyos-references/js-apis-asset.md#assetquerysyncresult20)以便开发者查询关键资产同步结果。

在查询关键资产同步结果时，关键资产属性的内容（AssetMap）参数如下表所示。

| 属性名称（Tag） | 属性内容（Value） | 是否必选 | 说明 |
| --- | --- | --- | --- |
| REQUIRE\_ATTR\_ENCRYPTED14+ | 类型为boolean。 | 可选 | 是否查询业务自定义附属信息被加密的关键资产同步结果。true表示查询业务自定义附属信息加密存储的关键资产同步结果，false表示查询业务自定义附属信息不加密存储的关键资产同步结果。默认值为false。 |
| GROUP\_ID18+ | 类型为Uint8Array，长度为7-127字节。 | 可选 | 待查询的关键资产所属群组，默认查询不属于任何群组的关键资产同步结果。 |

### 代码示例

1. 引用头文件，定义工具函数。

   ```typescript
   import { asset } from '@kit.AssetStoreKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   ```
2. 参考如下示例代码，进行业务功能开发。

   ```typescript
   let query: asset.AssetMap = new Map();
   asset.querySyncResult(query).then((res: asset.SyncResult) => {
     console.info(`Succeeded in querying sync result: ${JSON.stringify(res)}`);
     // ...
   }).catch((err: BusinessError) => {
     console.error(`Failed to query sync result of Asset. Code is ${err.code}, message is ${err.message}`);
     // ...
   });
   ```

## 约束和限制

在可信设备间同步过程中，新旧设备的关键资产均需处于可访问的状态，否则可能出现关键资产无法同步的情况。

* 仅设置密码时可访问的关键资产，如果新旧设备中任意一台设备未设置锁屏密码，则无法同步成功。
* 仅屏幕处于解锁状态时可访问的关键资产，如果新旧设备中任意一台设备的屏幕未处于解锁状态，则无法同步成功。
* 仅用户认证通过后可访问的关键资产，如果旧设备未设置锁屏密码，则无法同步成功。
