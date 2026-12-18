---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/data-sync-of-kv-store
title: 键值型数据库跨设备数据同步 (ArkTS)
breadcrumb: 指南 > 应用框架 > ArkData（方舟数据管理） > 同应用跨设备数据同步（分布式） > 键值型数据库跨设备数据同步 (ArkTS)
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:03+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:8cee012078198d3f8f192faa6aa87e781dc2a975417dcd7e35ea97e6c08b8851
---

## 场景介绍

键值型数据库适合不涉及过多数据关系和业务关系的业务数据存储，比SQL数据库存储拥有更好的读写性能，同时因其在分布式场景中降低了解决数据库版本兼容问题的复杂度，和数据端端同步过程中冲突解决的复杂度而被广泛使用。

## 基本概念

在使用键值型数据库跨设备数据端端同步前，请先了解以下概念。

### 单版本数据库

单版本是指数据在本地是以单个条目为单位的方式保存，当用户修改时，直接在这个条目上进行修改。在数据端端同步后多个设备全局只保留一份数据，多个设备的相同记录（主码相同）会按时间最新保留一条记录，数据不分设备，设备之间修改相同的key会覆盖。端端同步也以此为基础，按照它在本地被写入或更改的顺序将当前最新一次修改逐条同步至远端设备，常用于联系人、天气等应用存储场景。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/7mvFkF9yTkGh4Qtd9UjgNA/zh-cn_image_0000002810522998.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232702Z&HW-CC-Expire=31536000000&HW-CC-Sign=093894C853939A37059B527A5C2118DBA2C8C579F37D0C447782575083EE454B)

### 多设备协同数据库

多设备协同分布式数据库建立在单版本数据库之上，对应用程序存入的键值型数据中的Key前面拼接了本设备的DeviceID标识符，这样能保证每个设备产生的数据严格隔离。数据以设备的维度管理，不存在冲突；支持按照设备的维度查询数据。

底层按照设备的维度管理这些数据，多设备协同数据库支持以设备的维度查询分布式数据，但是不支持修改远端设备同步过来的数据。需要分开查询各设备数据的可以使用设备协同版本数据库。常用于图库缩略图存储场景。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/ONuP5rIXSOme6FqO6yGOig/zh-cn_image_0000002838482933.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232702Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5ACE0E525F261D7F1F2BD756F18DC663F46415B2AE2679136D7D0C01AF715CF)

## 端端同步方式

数据管理服务提供了两种同步方式：手动同步和自动同步。键值型数据库可选择其中一种方式实现同应用跨设备数据端端同步。

### 手动同步

由应用程序调用sync接口来触发，需要指定端端同步的设备列表和同步模式。同步模式分为PULL\_ONLY（将远端数据拉取到本端）、PUSH\_ONLY（将本端数据推送到远端）和PUSH\_PULL（将本端数据推送到远端同时也将远端数据拉取到本端）。带有Query参数的端端同步接口[sync](../harmonyos-references/js-apis-distributedkvstore.md#sync-1)，支持按条件过滤的方法进行端端同步，将符合条件的数据同步到远端。

### 自动同步

在跨设备Call调用实现的多端协同场景中，在应用程序更新数据后，由分布式数据库自动将本端数据推送到远端，同时也将远端数据拉取到本端来完成数据同步，应用不需要主动调用sync接口。

## 运作机制

底层通信组件完成设备发现和认证，会通知上层应用程序设备上线。收到设备上线的消息后数据管理服务可以在两个设备之间建立加密的数据传输通道，利用该通道在两个设备之间进行数据端端同步。

### 数据跨设备端端同步机制

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/aq7Tc5nwTFqpCSnZK3nuWg/zh-cn_image_0000002810363006.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232702Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EE6CE1E55CAE1AA834FF4C6990BADB5867F229BE88DCFA6D60F2F1E9E6CE6EF)

如图所示，通过put、delete接口触发自动端端同步，将分布式数据通过通信适配层发送给对端设备，实现分布式数据的自动端端同步。

手动同步则是手动调用sync接口触发端端同步，将分布式数据通过通信适配层发送给对端设备。

### 数据变化通知机制

增、删、改数据时，会给订阅者发送数据变化的通知。主要分为本地数据变化通知和分布式数据变化通知。

* **本地数据变化通知**：本地设备的应用内订阅数据变化通知，数据库增删改数据时，会收到通知。
* **分布式数据变化通知**：同一应用订阅组网内其他设备数据变化的通知，其他设备增删改数据时，本设备会收到通知。

## 约束限制

* 设备协同数据库，针对每条记录，Key的长度≤896 Byte，Value的长度<4 MB。
* 单版本数据库，针对每条记录，Key的长度≤1 KB，Value的长度<4 MB。
* 键值型数据库不支持应用程序自定义冲突解决策略。
* 每个应用程序可以同时打开最多16个键值型分布式数据库。
* 单个数据库可以注册最多8个订阅数据变化的回调。

## 接口说明

以下是单版本键值型分布式数据库跨设备数据端端同步功能的相关接口，更多接口及使用方式请见[分布式键值数据库](../harmonyos-references/js-apis-distributedkvstore.md)。

| 接口名称 | 描述 |
| --- | --- |
| createKVManager(config: KVManagerConfig): KVManager | 创建一个KVManager对象实例，用于管理数据库对象。 |
| getKVStore<T>(storeId: string, options: Options, callback: AsyncCallback<T>): void | 指定options和storeId，创建并得到指定类型的KVStore数据库。 |
| put(key: string, value: Uint8Array | string | number | boolean, callback: AsyncCallback<void>): void | 插入和更新数据。 |
| on(event: 'dataChange', type: SubscribeType, listener: Callback<ChangeNotification>): void | 订阅数据库中数据的变化。 |
| get(key: string, callback: AsyncCallback<boolean | string | number | Uint8Array>): void | 查询指定Key键的值。 |
| sync(deviceIds: string[], mode: SyncMode, delayMs?: number): void | 在手动模式下，触发数据库端端同步。 |

## 开发步骤

此处以单版本键值型数据库跨设备数据端端同步的开发为例。以下是具体的开发流程和开发步骤。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/HhhqhmbCTdKpfok-Ix-Wgw/zh-cn_image_0000002838522905.png?HW-CC-KV=V1&HW-CC-Date=20261218T232702Z&HW-CC-Expire=31536000000&HW-CC-Sign=044F797CFFAFA1E6C95225CD63BE05AC2DADBC7C1947FD54EC50910EFB7C8D50)

**说明** 

数据只允许向数据安全标签不高于对端设备安全等级的设备同步数据，具体规则可见[跨设备同步访问控制机制](access-control-by-device-and-data-level.md#跨设备同步访问控制机制)。

1. 导入模块获取context，此处以Stage模型为例，FA模型context的获取请见[context](../lite-wearable-guides/application-context-fa.md)。

   ```typescript
   import { distributedKVStore } from '@kit.ArkData';
   import { BusinessError } from '@kit.BasicServicesKit';
   import { distributedDeviceManager } from '@kit.DistributedServiceKit';
   import EntryAbility from '../entryability/EntryAbility';
   import Logger from '../common/Logger';

   let kvManager: distributedKVStore.KVManager | undefined = undefined;
   let kvStore: distributedKVStore.SingleKVStore | undefined = undefined;
   let appId: string = 'com.example.kvstoresamples';
   let storeId: string = 'storeId';
   // 获取context
   const context = EntryAbility.getContext();
   ```
2. 请求权限。

   1. 需要申请ohos.permission.DISTRIBUTED\_DATASYNC权限，配置方式请参见[声明权限](declare-permissions.md)。
   2. 同时需要在应用首次启动时弹窗向用户申请授权，使用方式请参见[向用户申请授权](request-user-authorization.md)。
3. 根据配置调用createKVManager()方法构造分布式数据库管理类实例。

   1. 根据应用上下文创建kvManagerConfig对象。
   2. 创建分布式数据库管理器实例。

   ```typescript
   public createKvManager = (() => {
     Logger.info('CreateKvManager start');
     if (typeof (kvManager) === 'undefined') {
       const kvManagerConfig: distributedKVStore.KVManagerConfig = {
         bundleName: appId,
         context: context
       };
       try {
         // 创建KVManager实例
         kvManager = distributedKVStore.createKVManager(kvManagerConfig);
         Logger.info('Succeeded in creating KVManager.');
       } catch (err) {
         Logger.error(`Failed to create KVManager. Code:${err.code},message:${err.message}`);
       }
     } else {
       Logger.info ('KVManager has created');
     }
   })
   ```
4. 调用getKVStore()方法获取并得到指定类型的键值型数据库。

   1. 声明需要创建的分布式数据库ID描述（例如示例代码中的'storeId'）。
   2. 创建分布式数据库，建议关闭自动端端同步功能（autoSync:false），方便后续对端端同步功能进行验证，需要端端同步时主动调用sync接口。

   ```typescript
   public getKvStore = (() => {
     Logger.info('GetKvStore start');
     if (kvManager === undefined) {
       Logger.info('KvManager not initialized');
       return;
     }
     try {
       let child1 = new distributedKVStore.FieldNode('id');
       child1.type = distributedKVStore.ValueType.INTEGER;
       child1.nullable = false;
       child1.default = '1';
       let child2 = new distributedKVStore.FieldNode('name');
       child2.type = distributedKVStore.ValueType.STRING;
       child2.nullable = false;
       child2.default = 'zhangsan';

       let schema = new distributedKVStore.Schema();
       schema.root.appendChild(child1);
       schema.root.appendChild(child2);
       schema.indexes = ['$.id', '$.name'];
       // 0表示COMPATIBLE模式，1表示STRICT模式。
       schema.mode = 1;
       // 支持在检查Value时，跳过skip指定的字节数，且取值范围为[0,4M-2]。
       schema.skip = 0;

       const options: distributedKVStore.Options = {
         createIfMissing: true,
         // 设置数据库加密
         encrypt: true,
         backup: false,
         autoSync: false,
         // kvStoreType不填时，默认创建多设备协同数据库
         kvStoreType: distributedKVStore.KVStoreType.SINGLE_VERSION,
         // 多设备协同数据库：kvStoreType: distributedKVStore.KVStoreType.DEVICE_COLLABORATION,
         schema: schema,
         // schema未定义可以不填，定义方法请参考上方schema示例。
         securityLevel: distributedKVStore.SecurityLevel.S3
       };
       kvManager.getKVStore<distributedKVStore.SingleKVStore>(storeId, options,
         (err, store: distributedKVStore.SingleKVStore) => {
           if (err) {
             Logger.error(`Failed to get KVStore: Code:${err.code},message:${err.message}`);
             return;
           }
           Logger.info('Succeeded in getting KVStore.');
           kvStore = store;
           // 请确保获取到键值数据库实例后，再进行相关数据操作
         });
     } catch (e) {
       let error = e as BusinessError;
       Logger.error(`An unexpected error occurred. Code:${error.code},message:${error.message}`);
     }
   })
   ```
5. 调用on()方法订阅分布式数据变化，如需关闭订阅分布式数据变化，调用[off('dataChange')](../harmonyos-references/js-apis-distributedkvstore.md#offdatachange)关闭。

   ```typescript
   public on = (() =>{
     Logger.info('On start');
     if(kvStore === undefined) {
       Logger.info('On: kvStore not initialized');
       return;
     }
     try {
       kvStore.on('dataChange', distributedKVStore.SubscribeType.SUBSCRIBE_TYPE_ALL, (data) => {
         Logger.info(`dataChange callback call data: ${data}`);
       });
     } catch (e) {
       let error = e as BusinessError;
       Logger.error(`An unexpected error occurred. code:${error.code},message:${error.message}`);
     }
   })
   ```
6. 调用put()方法将数据写入分布式数据库。

   1. 构造需要写入分布式数据库的Key（键）和Value（值）。
   2. 将键值数据写入分布式数据库。

   ```typescript
   public put = (() => {
     Logger.info('Put start');
     if (kvStore === undefined) {
       Logger.info('Put: kvStore not initialized');
       return;
     }
     const KEY_TEST_STRING_ELEMENT = 'key_test_string';
     // 如果未定义Schema则Value可以传其他符合要求的值。
     const VALUE_TEST_STRING_ELEMENT = '{"id":0, "name":"lisi"}';
     try {
       kvStore.put(KEY_TEST_STRING_ELEMENT, VALUE_TEST_STRING_ELEMENT, (err) => {
         if (err !== undefined) {
           Logger.error(`Failed to put data. Code:${err.code},message:${err.message}`);
           return;
         }
         Logger.info('Succeeded in putting data.');
       });
     } catch (e) {
       let error = e as BusinessError;
       Logger.error(`An unexpected error occurred. Code:${error.code},message:${error.message}`);
     }
   })
   ```
7. 调用get()方法查询分布式数据库数据。

   1. 构造需要从单版本分布式数据库中查询的Key（键）。
   2. 从单版本分布式数据库中获取数据。

   ```typescript
   public get = (() => {
     Logger.info('Get start');
     if (kvStore === undefined) {
       Logger.info('Get: kvStore not initialized');
       return;
     }
     const KEY_TEST_STRING_ELEMENT = 'key_test_string';
     try {
       kvStore.get(KEY_TEST_STRING_ELEMENT, (err, data) => {
         if (err != undefined) {
           Logger.error(`Failed to get data. Code:${err.code},message:${err.message}`);
           return;
         }
         Logger.info(`Succeeded in getting data. Data:${data}`);
       });
     } catch (e) {
       let error = e as BusinessError;
       Logger.error(`Failed to get data. Code:${error.code},message:${error.message}`);
     }
   })
   ```
8. 调用sync()方法同步数据到其他设备。

   选择同一组网环境下的设备以及同步模式（需用户在应用首次启动的弹窗中确认选择同步模式），进行数据端端同步。

   **说明** 

   在手动端端同步的方式下，其中的deviceIds通过调用[devManager.getAvailableDeviceListSync](../harmonyos-references/js-apis-distributeddevicemanager.md#getavailabledevicelistsync)方法得到。

   ```typescript
   public sync = (() =>{
     Logger.info('Sync start');
     if(kvStore === undefined) {
       Logger.info('Sync: kvStore not initialized');
       return;
     }
     let devManager: distributedDeviceManager.DeviceManager;
     try {
       // create deviceManager
       devManager = distributedDeviceManager.createDeviceManager(context.applicationInfo.name);
       // deviceIds由deviceManager调用getAvailableDeviceListSync方法得到
       let deviceIds: string[] = [];
       if (devManager != null) {
         let devices = devManager.getAvailableDeviceListSync();
         for (let i = 0; i < devices.length; i++) {
           deviceIds[i] = devices[i].networkId as string;
         }
       }
       if (deviceIds.length === 0) {
         Logger.info('Sync failed networkId is empty.');
         return;
       }
       try {
         // 1000表示最大延迟时间为1000ms
         kvStore.sync(deviceIds, distributedKVStore.SyncMode.PUSH_PULL, 1000);
       } catch (e) {
         let error = e as BusinessError;
         Logger.error(`An unexpected error occurred. Code:${error.code},message:${error.message}`);
       }
     } catch (err) {
       let error = err as BusinessError;
       Logger.error('createDeviceManager errCode:' + error.code + ',errMessage:' + error.message);
     }
   })
   ```
