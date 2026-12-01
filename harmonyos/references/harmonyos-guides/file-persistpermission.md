---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/file-persistpermission
title: 授权持久化
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 用户文件 > 选择与保存用户文件 > 授权持久化
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:31+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:c68fd84fbfad520f1311de02a70f3c054edf3ad4306af2aa690b5c0df0a1780d
---

## 场景介绍

应用可以通过Picker[选择文件](select-user-file.md)或[保存文件](save-user-file.md)获取到临时授权，临时授权在应用退出后或者设备重启后会清除。如果应用重启或者设备重启后需要直接访问之前已访问过的文件，则需要对文件进行持久化授权。

## 通过Picker获取临时授权并进行授权持久化

通过Picker选择文件或文件夹进行临时授权，该方式获取到的URI只具有**临时读写权限**。应用后续可按需通过文件分享接口（[ohos.fileshare](../harmonyos-references/js-apis-fileshare.md)）进行持久化授权。

1. 应用仅临时需要访问公共目录的数据，例如：通讯类应用需要发送用户的文件或者图片。应用调用Picker的([select](../harmonyos-references/js-apis-file-picker.md#select-3))接口选择需要发送的文件或者图片，此时应用获取到的是该文件的临时访问权限，应用重启或者设备重启后，再次访问该文件则仍需使用Picker进行文件选择。
2. 应用如果需要长期访问某个文件或目录时，可以通过Picker选择文件或文件夹进行临时授权，然后利用persistPermission接口（[ohos.fileshare.persistPermission](../harmonyos-references/js-apis-fileshare.md#filesharepersistpermission11)）对授权进行持久化（在授权方同意被持久化的情况下，例如使用Picker选择文件场景，Picker会将权限授予当前应用，即可进行授权持久化），例如：文档编辑类应用本次编辑完一个用户文件，期望在历史记录中可以直接选中打开，无需再拉起Picker进行选择授权。

   可使用canIUse()，确认设备是否具有以下系统能力：SystemCapability.FileManagement.AppFileService.FolderAuthorization。

   ```ts
   if (!canIUse('SystemCapability.FileManagement.AppFileService.FolderAuthorization')) {
       console.error('this api is not supported on this device');
       return;
   }
   ```

   **需要权限**

   ohos.permission.FILE\_ACCESS\_PERSIST，具体参考[访问控制-申请应用权限](determine-application-mode.md)。

   **示例：**

   ```typescript
   import { BusinessError } from '@kit.BasicServicesKit';
   import { picker, fileShare } from '@kit.CoreFileKit';
   import { common } from '@kit.AbilityKit';
   import { preferences } from '@kit.ArkData';

   export async function persistPermissionExample(context: common.UIAbilityContext): Promise<void> {
     try {
       // ...
       let store = await preferences.getPreferences(context, { name: 'persist_permission' });
       let documentSelectOptions = new picker.DocumentSelectOptions();
       let documentPicker = new picker.DocumentViewPicker();
       let uris = await documentPicker.select(documentSelectOptions);
       if (uris.length === 0) {
         console.info('No URI selected');
         return;
       }
       // 可以组合授予多个权限，例如读写权限可使用fileShare.OperationMode.READ_MODE | fileShare.OperationMode.WRITE_MODE。
       // 注意：只能对已获取到的临时权限进行持久化授权操作，否则会报错。
       let policyInfo: fileShare.PolicyInfo = {
         uri: uris[0],
         operationMode: fileShare.OperationMode.READ_MODE,
       };
       let policies: fileShare.PolicyInfo[] = [policyInfo];
       await fileShare.persistPermission(policies);
       // 此示例保存最近一次成功持久化授权的URI，供激活和撤销操作使用。
       await store.put('uri', uris[0]);
       await store.flush();
       console.info('persistPermission successfully');
     } catch (error) {
       let err = error as BusinessError<Array<fileShare.PolicyErrorResult>>;
       console.error(`persistPermission failed with err, Error code: ${err.code}, message: ${err.message}`);
       if (err.code === 13900001 && err.data) {
         for (let i = 0; i < err.data.length; i++) {
           console.error('error code : ' + JSON.stringify(err.data[i].code));
           console.error('error uri : ' + JSON.stringify(err.data[i].uri));
           console.error('error reason : ' + JSON.stringify(err.data[i].message));
         }
       }
     }
   }
   ```

   **注意** 

   1. 持久化授权文件信息建议应用在本地存储数据，供后续按需激活持久化文件。
   2. 持久化授权的数据存储在系统的数据库中，应用或者设备重启后需要激活已持久化的授权才可以正常使用[激活持久化授权](file-persistpermission.md#激活已经持久化的权限访问文件或目录)。
   3. 持久化权限接口可以使用canIUse()进行校验能力是否可用，且需要申请对应的权限。
   4. 应用在卸载时会将之前的授权数据全部清除，重新安装后需要重新授权。
   5. 只能对已获取到的临时权限进行持久化授权操作，否则会报错。

   **备注**：C/C++持久化授权接口说明及开发指南具体参考：[OH\_FileShare\_PersistPermission持久化授权接口](native-fileshare-guidelines.md)。
3. 可以通过revokePermission接口（[ohos.fileshare.revokePermission](../harmonyos-references/js-apis-fileshare.md#filesharerevokepermission11)）对已持久化的文件取消授权，同时更新应用存储的数据以删除最近访问数据。

   **需要权限**

   ohos.permission.FILE\_ACCESS\_PERSIST，具体参考[访问控制-申请应用权限](determine-application-mode.md)。

   **示例：**

   ```typescript
   import { BusinessError } from '@kit.BasicServicesKit';
   import { picker, fileShare } from '@kit.CoreFileKit';
   import { common } from '@kit.AbilityKit';
   import { preferences } from '@kit.ArkData';

   // ...
   export async function revokePermissionExample(context: common.UIAbilityContext): Promise<void> {
     try {
       let store = await preferences.getPreferences(context, { name: 'persist_permission' });
       // 使用Picker获取且成功持久化授权的URI，不手动构造URI。
       let uri = await store.get('uri', '') as string;
       if (uri.length === 0) {
         console.info('Persist a URI before using this operation');
         return;
       }
       // 可以组合取消多个权限，例如读写权限可使用fileShare.OperationMode.READ_MODE | fileShare.OperationMode.WRITE_MODE。
       // 注意：只能对已获取到的持久化权限进行取消持久化授权操作，否则会报错。
       let policyInfo: fileShare.PolicyInfo = {
         uri: uri,
         operationMode: fileShare.OperationMode.READ_MODE,
       };
       let policies: fileShare.PolicyInfo[] = [policyInfo];
       await fileShare.revokePermission(policies);
       await store.delete('uri');
       await store.flush();
       console.info('revokePermission successfully');
     } catch (error) {
       let err = error as BusinessError<Array<fileShare.PolicyErrorResult>>;
       console.error(`revokePermission failed with err, Error code: ${err.code}, message: ${err.message}`);
       if (err.code === 13900001 && err.data) {
         for (let i = 0; i < err.data.length; i++) {
           console.error('error code : ' + JSON.stringify(err.data[i].code));
           console.error('error uri : ' + JSON.stringify(err.data[i].uri));
           console.error('error reason : ' + JSON.stringify(err.data[i].message));
         }
       }
     }
   }
   ```

   **注意** 

   1. 示例中的URI来源自应用存储的持久化数据中。
   2. 只能对已获取到的持久化权限进行取消持久化授权操作，建议按照使用需求去取消对应的持久化权限。
   3. 持久化权限接口可以使用canIUse()进行校验能力是否可用，且需要申请对应的权限。

   **备注**：C/C++去持久化授权接口说明及开发指南具体参考：[OH\_FileShare\_RevokePermission去持久化授权接口](native-fileshare-guidelines.md)。

## 激活已经持久化的权限访问文件或目录

对于应用已经持久化的授权，应用每次启动时实际未加载到内存中，需要应用按需进行手动激活已持久化授权的权限，通过activatePermission接口（[ohos.fileshare.activatePermission](../harmonyos-references/js-apis-fileshare.md#fileshareactivatepermission11)）对已经持久化授权的权限进行使能操作，否则已经持久化授权的权限仍存在不能使用的情况。

**需要权限**

ohos.permission.FILE\_ACCESS\_PERSIST，具体参考[访问控制-申请应用权限](determine-application-mode.md)。

**示例：**

```typescript
import { BusinessError } from '@kit.BasicServicesKit';
import { picker, fileShare } from '@kit.CoreFileKit';
import { common } from '@kit.AbilityKit';
import { preferences } from '@kit.ArkData';

// ...
export async function activatePermissionExample(context: common.UIAbilityContext): Promise<void> {
  try {
    let store = await preferences.getPreferences(context, { name: 'persist_permission' });
    // 使用Picker获取且成功持久化授权的URI，不手动构造URI。
    let uri = await store.get('uri', '') as string;
    if (uri.length === 0) {
      console.info('Persist a URI before using this operation');
      return;
    }
    // 可以组合激活多个权限，例如读写权限可使用fileShare.OperationMode.READ_MODE | fileShare.OperationMode.WRITE_MODE。
    // 注意：只能对已获取到的持久化权限进行激活持久化授权操作，否则会报错。
    let policyInfo: fileShare.PolicyInfo = {
      uri: uri,
      operationMode: fileShare.OperationMode.READ_MODE,
    };
    let policies: fileShare.PolicyInfo[] = [policyInfo];
    await fileShare.activatePermission(policies);
    console.info('activatePermission successfully');
  } catch (error) {
    let err = error as BusinessError<Array<fileShare.PolicyErrorResult>>;
    console.error(`activatePermission failed with err, Error code: ${err.code}, message: ${err.message}`);
    if (err.code === 13900001 && err.data) {
      for (let i = 0; i < err.data.length; i++) {
        console.error('error code : ' + JSON.stringify(err.data[i].code));
        console.error('error uri : ' + JSON.stringify(err.data[i].uri));
        console.error('error reason : ' + JSON.stringify(err.data[i].message));
      }
    }
  }
}
```

**注意** 

1. 示例中的URI来源自应用存储的持久化数据中。
2. 建议按照使用需求去激活对应的持久化权限，不要盲目地全量激活。
3. 如果激活失败显示未持久化的权限可以按照示例进行持久化。
4. 持久化权限接口可以使用canIUse()进行校验能力是否可用，且需要申请对应的权限。

**备注**：C/C++持久化授权激活接口说明及开发指南具体参考：[OH\_FileShare\_ActivatePermission持久化授权激活接口](native-fileshare-guidelines.md)。

## 持久化权限保留配置

从API version 24开始，系统新增支持持久化权限保留能力。应用卸载时根据ohos.fileshare.supportPreservePersistentPermission标签保留持久化权限。再次安装时恢复上次已保留的持久化权限。

### 配置方式

开发者可在应用模块级配置文件[src/main/module.json5](module-configuration-file.md)的module标签中metadata里配置ohos.fileshare.supportPreservePersistentPermission标签，以启用持久化权限保留能力。

**metadata标签配置示例**

```json5
{
  "module": {
    // ...
    "metadata": [
      {
        "name": "ohos.fileshare.supportPreservePersistentPermission"
      }
    ],
    // ...
  }
}
```

**ohos.fileshare.supportPreservePersistentPermission标签说明**

| 属性名称 | 含义 | 数据类型 | 是否可缺省 |
| --- | --- | --- | --- |
| name | 标识元信息名称，固定值为ohos.fileshare.supportPreservePersistentPermission。 | 字符串 | 该标签不可缺省。 |

## 外接存储介质授权保留机制

从API版本26.0.1开始，新增外接存储介质授权保留机制。

当外接存储介质（如U盘、TF卡等）被拔出时，系统会清除该介质下所有的临时授权，并保留该介质下所有已持久化的授权记录。当同一介质再次插入时，系统自动恢复该介质下已保留的持久化授权至可用状态，无需用户重新授权。

持久化授权记录的保留期限为 **30天**。当外接存储介质超过30天未再次插入，其对应的持久化授权记录将在任意外接介质插入时自动清理。

**说明** 

授权记录的30天保留期限基于系统时间计算。若系统时间被调整，保留期限的到期判断将以调整后的系统时间为准，可能导致授权记录提前清理或保留时间延长。
