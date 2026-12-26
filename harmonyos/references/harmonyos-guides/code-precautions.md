---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/code-precautions
title: 应用升级过程代码开发注意事项
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 设备升级应用数据迁移适配指导 > 应用升级过程代码开发注意事项
category: harmonyos-guides
scraped_at: 2026-12-27T07:27:58+08:00
doc_updated_at: 2026-12-26
content_hash: sha256:72a50719f5144b1fb353af47f2174745d400320e80e565c79b1523734fa4592e
---

## 区分升级场景和克隆场景

开发者需要区分升级场景和克隆场景时，可以重写BackupExtensionAbility中的onRestoreEx方法，通过restoreInfo预留字段进行场景区分。onRestoreEx方法详细使用指导请参考：[BackupExtensionAbility API参考](../harmonyos-references/js-apis-application-backupextensionability.md#backupextensionability)。

示例代码如下所示：

```ts
import { BackupExtensionAbility, BundleVersion } from '@kit.CoreFileKit';

const TAG = `BackupExtensionAbility`;

interface ErrorInfo {
  type: string,
  errorCode: number,
  errorInfo: string
}

interface DetailInfo {
  type: string,
  detail: string
}

export default class EntryBackupAbility extends BackupExtensionAbility {
  async onBackup() {
    console.info(TAG, 'onBackup ok');
  }

  async onRestoreEx(bundleVersion: BundleVersion, restoreInfo: string): Promise<string> {
    console.info(TAG, `onRestoreEx ok ${JSON.stringify(bundleVersion)}`);
    let errorInfo: ErrorInfo = {
      type: "ErrorInfo",
      errorCode: 0,
      errorInfo: "app diy error info"
    }
    if (bundleVersion.name.startsWith("0.0.0.0")){
      // 在此处实现终端设备从HarmonyOS 4.X到HarmonyOS 5.0及以上版本的应用数据处理。
      // 涉及异步操作请进行同步等待
      console.info(TAG, `HarmonyOS 4.X to HarmonyOS 5.0及以上版本 scenario`);

      // 如果升级场景与克隆场景没有差异化数据处理诉求，此处可以忽略。
      if (this.IsOtaScenario(restoreInfo)) {
        // 在此处实现终端设备从HarmonyOS 4.X到HarmonyOS 5.0及以上版本升级场景的特有数据处理。无特殊要求，此处可以忽略。
        console.info(TAG, `Ota Scenario`)
      } else {
        // 在此处实现终端设备从HarmonyOS 4.X到HarmonyOS 5.0及以上版本克隆场景的特有数据处理。无特殊要求，此处可以忽略。
        console.info(TAG, `Clone Scenario`)
      }
    } else {
      // 在此处实现从HarmonyOS 5.0及以上版本设备迁移到HarmonyOS 5.0及以上版本设备后，应用数据的处理。无特殊要求，可以空实现。
      // 涉及异步操作请进行同步等待
      console.info(TAG, `Other scenario`);
    }
    return JSON.stringify(errorInfo);
  }

  /**
   * 判断是否是升级场景
   * @param restoreInfo 预留字段，应用恢复过程中需要的扩展参数
   * @returns 升级场景返回true，否则返回false
   */
  IsOtaScenario(restoreInfo: string): boolean {
    let details:Array<DetailInfo> = JSON.parse(restoreInfo);
    return details.some((detailInfo) => {
      // 设备从HarmonyOS 4.X升级到HarmonyOS 5.0及以上版本场景判断条件
      return detailInfo.type == 'isSameDevice' && detailInfo.detail == 'true';
    });
  }
}
```

## 公共目录文件URI继承

### 场景说明

应用在HarmonyOS 4.X版本运行时，开发者可通过记录公共媒体库中文件的URI或者路径，用于后续的文件访问。 当终端设备从HarmonyOS 4.X升级到HarmonyOS 5.0及以上版本后，公共媒体库中的文件会由系统整体搬迁至新位置，直接继承。导致应用记录的旧有URI或者路径不可使用。

为解决该问题，系统提供数据迁移公共目录文件继承方案，支持应用将记录的HarmonyOS公共媒体库文件URI或者路径转换为对应的HarmonyOS 5.0及以上版本公共媒体库文件URI或者路径，并且返回对应文件类型。当应用需要在HarmonyOS 5.0及以上版本中访问公共媒体库中的文件时，可以使用转换后的HarmonyOS 5.0及以上版本公共媒体库文件URI或者路径，通过HarmonyOS 5.0及以上版本提供的公共媒体库API进行授权访问。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/hZ_QaiBpQhupENfJVDbESw/zh-cn_image_0000002815738172.png?HW-CC-KV=V1&HW-CC-Date=20261226T232758Z&HW-CC-Expire=31536000000&HW-CC-Sign=26E0D5623A4F071A286FF1645603358991E2D2D7F332DDE5876215131F82D496)

### 代码实现

应用可以调用Scenario Fusion Kit的接口[convertFileUris()](../harmonyos-references/scenario-fusion-fileuriresult.md#convertfileuris)，将记录的HarmonyOS公共媒体库文件URI或者路径转换为HarmonyOS 5.0及以上版本可访问的URI或者路径，并获取到对应文件类型。其中媒体文件类型请参考[继承媒体文件访问权限](medialibrary-request-photouris-permission.md)，其他类型文件可通过[基础文件接口](app-file-access.md)进行操作。convertFileUris()接口详细使用指导请参考：[基于融合场景服务实现文件路径转换参考指导](scenario-fusion-api-path-conversion.md)。

**说明** 

开发者可以在数据迁移的过程中，通过该接口将HarmonyOS 4.X公共媒体库文件URI或者路径转换为对应的HarmonyOS 5.0及以上版本公共媒体库文件URI或者路径，并重新保存，便于后续使用。
