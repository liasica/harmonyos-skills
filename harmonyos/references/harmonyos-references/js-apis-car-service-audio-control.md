---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control
title: "@hms.carService.audio (车载音频控制)"
breadcrumb: API参考 > 系统 > 硬件 > Car Kit（车服务） > ArkTS API > @hms.carService.audio (车载音频控制)
category: harmonyos-references
scraped_at: 2026-12-09T12:42:34+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:710b509bb35e3e36ef9d368aa05958fabf599cda8a3d01e20d436fd5439674af
---

本模块主要为开发者提供车载音频领域能力集合，涵盖音频能力查询、有麦K歌管理、无麦K歌管理、空间音频效果设置等功能，助力用户实现个性化车载音频体验。

**起始版本：** 26.0.1

## 导入模块

```typescript
import { autoAudio } from '@kit.CarKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { Callback } from '@ohos.base';
```

## autoAudio.queryAudioAbilities

queryAudioAbilities(): Promise<Record<string, string>>

查询当前车机支持的音频能力，返回能力键值对。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Record<string, string>> | Promise对象，返回车机支持的音频能力键值对，键为能力名称，值为能力配置值。 |

queryAudioAbilities返回的键值对中，各能力Key及其Value的含义如下表所示。

| Key | 名称 | 取值说明 |
| --- | --- | --- |
| AMPLIFIER\_CLASS | 功放分类 | 0表示华为功放  1表示三方功放 |
| AUDIO\_VIVID\_SUPPORT | 是否支持AudioVivid | 0表示不支持  1表示支持 |
| MULTI\_CHANNEL\_SUPPORT | 多声道支持情况 | 0表示不支持多声道  1表示支持7.1声道  2表示支持7.1.4声道 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  let abilities: Record<string, string> = await autoAudio.queryAudioAbilities();
  hilog.info(0x0000, 'testTag', `queryAudioAbilities success, abilities: ${JSON.stringify(abilities)}`);
  if (abilities.MIC_FREE_KARAOKE !== undefined && abilities.MIC_FREE_KARAOKE !== '0') {
    hilog.info(0x0000, 'testTag', 'Mic-free karaoke is supported');
  }
} catch (e) {
  hilog.error(0x0000, 'testTag', `queryAudioAbilities error, error code: ${e}`);
}
```

## autoAudio.getKaraokeManager

getKaraokeManager(): KaraokeManager

获取有麦K歌管理器（KaraokeManager）实例，应用在使用有麦K歌功能前需先调用本接口获取实例。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [KaraokeManager](js-apis-car-service-audio-control.md#karaokemanager) | 有麦K歌管理器实例。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  let karaokeManager: autoAudio.KaraokeManager = autoAudio.getKaraokeManager();
  if (karaokeManager == null) {
    hilog.error(0x0000, 'testTag', `getKaraokeManager failed`);
  } else {
    hilog.info(0x0000, 'testTag', `getKaraokeManager success!`);
  }
} catch (e) {
  hilog.error(0x0000, 'testTag', `getKaraokeManager, error code: ${e}`);
}
```

## KaraokeManager

有麦K歌管理器，提供开启、关闭有麦K歌、查询有麦K歌开关状态以及订阅、取消订阅开关状态变化事件的能力。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

### setSwitchStatus

setSwitchStatus(status: boolean): Promise<boolean>

开启或关闭有麦K歌。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| status | boolean | 是 | 有麦K歌开关状态。true表示开启有麦K歌，false表示关闭有麦K歌。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。返回true表示切换成功，返回false表示切换失败。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  let karaokeManager: autoAudio.KaraokeManager = autoAudio.getKaraokeManager();
  let result: boolean = await karaokeManager.setSwitchStatus(true);
  if (result) {
    hilog.info(0x0000, 'testTag', 'Set karaoke switch status succeeded');
  } else {
    hilog.error(0x0000, 'testTag', 'Set karaoke switch status failed');
  }
} catch (e) {
  hilog.error(0x0000, 'testTag', `set switch status error, error code: ${e}`);
}
```

### getSwitchStatus

getSwitchStatus(): Promise<boolean>

获取当前有麦K歌开关状态。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。返回true表示有麦K歌已开启，返回false表示有麦K歌已关闭。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  let karaokeManager: autoAudio.KaraokeManager = autoAudio.getKaraokeManager();
  let status: boolean = await karaokeManager.getSwitchStatus();
  hilog.info(0x0000, 'testTag', `Current karaoke switch status: ${status}`);
} catch (e) {
  hilog.error(0x0000, 'testTag', `get switch status error, error code: ${e}`);
}
```

### onSwitchStatusChange

onSwitchStatusChange(callback: Callback<boolean>): void

订阅有麦K歌开关状态变化事件。使用callback异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<boolean> | 是 | 回调函数。当有麦K歌开关状态发生变化时，系统会触发回调并返回最新的开关状态。true表示有麦K歌已开启，false表示有麦K歌已关闭。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  let karaokeManager: autoAudio.KaraokeManager = autoAudio.getKaraokeManager();
  const switchCallback = (status: boolean) => {
    hilog.info(0x0000, 'testTag', `Karaoke switch status changed: ${status}`);
    if (status) {
      // 有麦K歌功能已开启
    } else {
      // 有麦K歌功能已关闭
    }
  };
  karaokeManager.onSwitchStatusChange(switchCallback);
  hilog.info(0x0000, 'testTag', 'switchStatusChange listener registered...');
  // 下面用于测试回调
  await sleep(100);
  await karaokeManager.setSwitchStatus(true);
  await sleep(100);
  await karaokeManager.setSwitchStatus(false);
  await sleep(100);
  karaokeManager.offSwitchStatusChange(switchCallback);
  hilog.info(0x0000, 'testTag', 'switchStatusChange listener unregistered...');
  await karaokeManager.setSwitchStatus(true);
  await sleep(100);
} catch (e) {
  hilog.error(0x0000, 'testTag', `on switch status change error, error code: ${e}`);
}
```

### offSwitchStatusChange

offSwitchStatusChange(callback?: Callback<boolean>): void

取消订阅有麦K歌开关状态变化事件。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<boolean> | 否 | 需要取消订阅的回调函数。如果不传入该参数，则取消所有已订阅的有麦K歌开关状态变化回调。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

取消订阅指定回调：

```typescript
try {
  let karaokeManager: autoAudio.KaraokeManager = autoAudio.getKaraokeManager();
  karaokeManager.onSwitchStatusChange(switchCallback);
  hilog.info(0x0000, 'testTag', 'switchStatusChange listener registered...');
  karaokeManager.offSwitchStatusChange(switchCallback);
  hilog.info(0x0000, 'testTag', 'switchStatusChange listener unregistered...');
} catch (e) {
  hilog.error(0x0000, 'testTag', `off switch status change error, error code: ${e}`);
}
```

取消订阅所有回调：

```typescript
try {
  let karaokeManager: autoAudio.KaraokeManager = autoAudio.getKaraokeManager();
  karaokeManager.onSwitchStatusChange(switchCallback);
  hilog.info(0x0000, 'testTag', 'switchStatusChange listener registered...');
  karaokeManager.offSwitchStatusChange();
  hilog.info(0x0000, 'testTag', 'switchStatusChange all listeners unregistered...');
} catch (e) {
  hilog.error(0x0000, 'testTag', `off switch status change error, error code: ${e}`);
}
```

## KaraokeEffect

无麦K歌音效枚举值，列举出无麦K歌支持的音效类型。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

| **名称** | **值** | **说明** |
| --- | --- | --- |
| KTV | 0 | KTV音效。 |
| BATHROOM | 1 | 浴室音效。 |
| MUSICAL\_FESTIVAL | 2 | 音乐节音效。 |
| RECORDING\_STUDIO | 3 | 录音棚音效。 |

## autoAudio.getMicFreeKaraokeManager

getMicFreeKaraokeManager(): MicFreeKaraokeManager

获取无麦K歌管理器实例。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [MicFreeKaraokeManager](js-apis-car-service-audio-control.md#micfreekaraokemanager) | 无麦K歌管理器实例。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  let karaokeManager: autoAudio.MicFreeKaraokeManager = autoAudio.getMicFreeKaraokeManager();
  if (karaokeManager == null) {
    hilog.error(0x0000, 'testTag', `getMicFreeKaraokeManager failed`);
  } else {
    hilog.info(0x0000, 'testTag', `getMicFreeKaraokeManager success!`);
  }
} catch (e) {
  hilog.error(0x0000, 'testTag', `getMicFreeKaraokeManager error, error code: ${e}`);
}
```

## MicFreeKaraokeManager

无麦K歌管理器，提供查询设备是否支持无麦K歌、开关无麦K歌、设置或获取人声音量、设置或获取无麦K歌音效、查询付费与权益订阅状态，以及监听开关状态、人声音量和音效变化事件的能力。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

### isSupported

isSupported(): Promise<boolean>

查询设备是否支持无麦K歌。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。返回true表示设备支持无麦K歌功能，返回false表示设备不支持。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  let supported: boolean = await karaokeManager.isSupported();
  hilog.info(0x0000, 'testTag', `isSupported: ${supported}`);
} catch (e) {
  hilog.error(0x0000, 'testTag', `isSupported error, error code: ${e}`);
}
```

### setSwitchStatus

setSwitchStatus(status: boolean): Promise<boolean>

设置无麦K歌开关状态。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| status | boolean | 是 | 无麦K歌开关状态。true表示开启，false表示关闭。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。返回true表示设置成功，返回false表示设置失败。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  let result: boolean = await karaokeManager.setSwitchStatus(true);
  hilog.info(0x0000, 'testTag', `setSwitchStatus result: ${result}`);
} catch (e) {
  hilog.error(0x0000, 'testTag', `setSwitchStatus error, error code: ${e}`);
}
```

### getSwitchStatus

getSwitchStatus(): Promise<boolean>

获取无麦K歌开关状态。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。返回true表示无麦K歌已开启，返回false表示无麦K歌已关闭。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  let status: boolean = await karaokeManager.getSwitchStatus();
  hilog.info(0x0000, 'testTag', `getSwitchStatus: ${status}`);
} catch (e) {
  hilog.error(0x0000, 'testTag', `getSwitchStatus error, error code: ${e}`);
}
```

### setVocalVolume

setVocalVolume(volume: number): Promise<boolean>

设置无麦K歌人声音量。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| volume | number | 是 | 人声音量，取值范围：[0,100]。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。返回true表示设置成功，返回false表示设置失败。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  let result: boolean = await karaokeManager.setVocalVolume(50);
  hilog.info(0x0000, 'testTag', `setVocalVolume result: ${result}`);
} catch (e) {
  hilog.error(0x0000, 'testTag', `setVocalVolume error, error code: ${e}`);
}
```

### getVocalVolume

getVocalVolume(): Promise<number>

获取无麦K歌人声音量。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象，返回当前人声音量。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  let volume: number = await karaokeManager.getVocalVolume();
  hilog.info(0x0000, 'testTag', `getVocalVolume: ${volume}`);
} catch (e) {
  hilog.error(0x0000, 'testTag', `getVocalVolume error, error code: ${e}`);
}
```

### setKaraokeEffect

setKaraokeEffect(karaokeEffect: KaraokeEffect): Promise<boolean>

设置无麦K歌音效。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| karaokeEffect | [KaraokeEffect](js-apis-car-service-audio-control.md#karaokeeffect) | 是 | 无麦K歌音效。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。返回true表示设置成功，返回false表示设置失败。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  let result: boolean = await karaokeManager.setKaraokeEffect(autoAudio.KaraokeEffect.KTV);
  hilog.info(0x0000, 'testTag', `setKaraokeEffect result: ${result}`);
} catch (e) {
  hilog.error(0x0000, 'testTag', `setKaraokeEffect error, error code: ${e}`);
}
```

### getKaraokeEffect

getKaraokeEffect(): Promise<KaraokeEffect>

获取无麦K歌音效。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[KaraokeEffect](js-apis-car-service-audio-control.md#karaokeeffect)> | Promise对象，返回当前无麦K歌音效。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  let effect: autoAudio.KaraokeEffect = await karaokeManager.getKaraokeEffect();
  hilog.info(0x0000, 'testTag', `getKaraokeEffect: ${effect}`);
} catch (e) {
  hilog.error(0x0000, 'testTag', `getKaraokeEffect error, error code: ${e}`);
}
```

### needPay

needPay(): Promise<boolean>

查询无麦K歌功能是否需要付费。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。返回true表示需要付费，返回false表示不需要付费。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  let needPay: boolean = await karaokeManager.needPay();
  hilog.info(0x0000, 'testTag', `needPay: ${needPay}`);
} catch (e) {
  hilog.error(0x0000, 'testTag', `needPay error, error code: ${e}`);
}
```

### isLicenseSubscribed

isLicenseSubscribed(): Promise<boolean>

查询权益订阅状态。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。返回true表示权益已订阅，返回false表示权益未订阅。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  let subscribed: boolean = await karaokeManager.isLicenseSubscribed();
  hilog.info(0x0000, 'testTag', `isLicenseSubscribed: ${subscribed}`);
} catch (e) {
  hilog.error(0x0000, 'testTag', `isLicenseSubscribed error, error code: ${e}`);
}
```

### onSwitchStatusChange

onSwitchStatusChange(callback: Callback<boolean>): void

监听无麦K歌开关状态变化事件。使用callback异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<boolean> | 是 | 回调函数。回调参数true表示无麦K歌已开启，false表示无麦K歌已关闭。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  karaokeManager.onSwitchStatusChange(switchStatusCallback);
  hilog.info(0x0000, 'testTag', 'switchStatusChange listener registered...');
} catch (e) {
  hilog.error(0x0000, 'testTag', `onSwitchStatusChange error, error code: ${e}`);
}
```

### offSwitchStatusChange

offSwitchStatusChange(callback?: Callback<boolean>): void

取消监听无麦K歌开关状态变化事件。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<boolean> | 否 | 需要取消的回调函数。不传入callback时，取消该事件的所有监听。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  karaokeManager.onSwitchStatusChange(switchStatusCallback);
  hilog.info(0x0000, 'testTag', 'switchStatusChange listener registered...');
  karaokeManager.offSwitchStatusChange(switchStatusCallback);
  hilog.info(0x0000, 'testTag', 'switchStatusChange listener unregistered...');
} catch (e) {
  hilog.error(0x0000, 'testTag', `offSwitchStatusChange error, error code: ${e}`);
}
```

### onVocalVolumeChange

onVocalVolumeChange(callback: Callback<number>): void

监听无麦K歌人声音量变化事件。使用callback异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<number> | 是 | 回调函数。回调参数为当前人声音量。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  karaokeManager.onVocalVolumeChange(vocalVolumeCallback);
  hilog.info(0x0000, 'testTag', 'vocalVolumeChange listener registered...');
} catch (e) {
  hilog.error(0x0000, 'testTag', `onVocalVolumeChange error, error code: ${e}`);
}
```

### offVocalVolumeChange

offVocalVolumeChange(callback?: Callback<number>): void

取消监听无麦K歌人声音量变化事件。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<number> | 否 | 需要取消的回调函数。不传入callback时，取消该事件的所有监听。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  karaokeManager.offVocalVolumeChange(vocalVolumeCallback);
  hilog.info(0x0000, 'testTag', 'vocalVolumeChange listener registered...');
  karaokeManager.offVocalVolumeChange();
  hilog.info(0x0000, 'testTag', 'vocalVolumeChange listener unregistered...');
} catch (e) {
  hilog.error(0x0000, 'testTag', `offVocalVolumeChange error, error code: ${e}`);
}
```

### onSoundEffectChange

onSoundEffectChange(callback: Callback<KaraokeEffect>): void

监听无麦K歌音效变化事件。使用callback异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<[KaraokeEffect](js-apis-car-service-audio-control.md#karaokeeffect)> | 是 | 回调函数。回调参数为当前K歌音效。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  karaokeManager.onSoundEffectChange(soundEffectCallback);
  hilog.info(0x0000, 'testTag', 'soundEffectChange listener registered...');
} catch (e) {
  hilog.error(0x0000, 'testTag', `onSoundEffectChange error, error code: ${e}`);
}
```

### offSoundEffectChange

offSoundEffectChange(callback?: Callback<KaraokeEffect>): void

取消监听无麦K歌音效变化事件。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<[KaraokeEffect](js-apis-car-service-audio-control.md#karaokeeffect)> | 否 | 需要取消的回调函数。不传入callback时，取消该事件的所有监听。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  karaokeManager.offSoundEffectChange(soundEffectCallback);
  hilog.info(0x0000, 'testTag', 'soundEffectChange listener registered...');
  karaokeManager.offSoundEffectChange();
  hilog.info(0x0000, 'testTag', 'soundEffectChange listener unregistered...');
} catch (e) {
  hilog.error(0x0000, 'testTag', `offSoundEffectChange error, error code: ${e}`);
}
```

## SpatialAudioEffect

座舱空间音频效果枚举值，列举出可设置的空间音频效果类型。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

| **名称** | **值** | **说明** |
| --- | --- | --- |
| NO\_EFFECT | 0 | 无效果。 |
| HUAWEI\_SOUND\_SPATIAL\_EFFECT | 1 | 系统空间声效。 |
| NORMAL\_SPATIAL\_EFFECT | 2 | 普通空间声效。 |

## autoAudio.getSpatialAudioManager

getSpatialAudioManager(): SpatialAudioManager

获取座舱空间音频管理器实例。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [SpatialAudioManager](js-apis-car-service-audio-control.md#spatialaudiomanager) | 空间音频管理器实例。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  let spatialAudioManager: autoAudio.SpatialAudioManager = autoAudio.getSpatialAudioManager();
  if (spatialAudioManager == null) {
    hilog.error(0x0000, 'testTag', `getSpatialAudioManager failed`);
  } else {
    hilog.info(0x0000, 'testTag', `getSpatialAudioManager success!`);
  }
} catch (e) {
  hilog.error(0x0000, 'testTag', `getSpatialAudioManager, error code: ${e}`);
}
```

## SpatialAudioManager

座舱空间音频管理器，提供设置座舱空间音频效果的能力。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

### setSpatialAudioEffect

setSpatialAudioEffect(spatialAudioEffect: SpatialAudioEffect): Promise<boolean>

设置座舱空间音频效果。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.ACCESS\_CAR\_AUDIO

**系统能力：** SystemCapability.CarService.Core

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| spatialAudioEffect | [SpatialAudioEffect](js-apis-car-service-audio-control.md#spatialaudioeffect) | 是 | 座舱空间音频效果。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。返回true表示设置成功，返回false表示设置失败。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1027500001 | System internal error. |

**示例：**

```typescript
try {
  let spatialAudioManager: autoAudio.SpatialAudioManager = autoAudio.getSpatialAudioManager();
  let result: boolean = await spatialAudioManager.setSpatialAudioEffect(autoAudio.SpatialAudioEffect.NORMAL_SPATIAL_EFFECT);
  if (result) {
    hilog.info(0x0000, 'testTag', 'Set spatial audio effect succeeded');
  } else {
    hilog.error(0x0000, 'testTag', 'Set spatial audio effect failed');
  }
} catch (e) {
  hilog.error(0x0000, 'testTag', `set spatial audio effect error, error code: ${e}`);
}
```
