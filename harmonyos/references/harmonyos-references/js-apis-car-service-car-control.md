---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control
title: "@hms.carService.carControl (车辆控制)"
breadcrumb: API参考 > 系统 > 硬件 > Car Kit（车服务） > ArkTS API > @hms.carService.carControl (车辆控制)
category: harmonyos-references
scraped_at: 2026-12-09T12:42:36+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:33adbe39891a762ec8928e8bae9dc04b68bfeeccb69cc4d5818855741b8a0829
---

本模块为应用提供车辆控制领域能力，涵盖氛围灯控制、底盘状态查询（方向盘角度、油门或制动踏板位置）和燃油系统状态查询（剩余油量）等类型化、面向车辆控制项的公共接口。不同车辆控制项以信号的形式表示，公共接口已按车辆控制项封装，无需关注底层信号名称。

**起始版本：** 26.0.1

## 导入模块

```typescript
import { carControl } from '@kit.CarKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
```

## carControl.getCoreManager

getCoreManager(): CoreManager

获取车辆控制核心管理器实例。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.CarControl

**起始版本：** 26.0.1

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [CoreManager](js-apis-car-service-car-control.md#coremanager) | 车辆控制核心管理器实例。 |

**说明** 

1. 应用在使用氛围灯控制、底盘状态查询和燃油系统状态查询等能力前，需先调用本接口获取实例。
2. 不同车辆控制功能取决于车型的硬件能力，随车型而异；本模块不提供单独的isSupported或能力清单查询接口，车型是否支持某项能力需以实际调用结果为准。
3. 在调用sendpartitioncolor()或sendpartitionbrightness()设置分区颜色或亮度前，可先调用sendAtmosphereLampMode(1)将氛围灯切换到自定义调节模式（模式1），使设置生效。本接口是幂等的：在已经处于自定义模式时再次调用，成功且无副作用。预置模式与车型强相关，不对外开放。

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  if (coreManager == null) {
    hilog.error(0x0000, 'testTag', 'getCoreManager failed');
  } else {
    hilog.info(0x0000, 'testTag', 'getCoreManager success!');
  }
} catch (e) {
  hilog.error(0x0000, 'testTag', `getCoreManager error, error code: ${e}`);
}
```

## CoreManager

车辆控制核心管理器，提供氛围灯控制、底盘状态查询（方向盘角度、油门或制动踏板位置）和燃油系统状态查询（剩余油量）等能力。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.CarControl

**起始版本：** 26.0.1

### sendAtmosphereLampMode

sendAtmosphereLampMode(mode: number): Promise<void>

设置氛围灯模式。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.CONTROL\_INTERIOR\_LIGHT

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| mode | number | 是 | 待设置的模式。只能为0（关闭）或1（自定义模式）。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1022610000 | Parameter check failed. |
| 1022620000 | Signal operation failed. |
| 1022630000 | Signal subscription failed. |
| 1022640000 | Driving safety strategy denied. |
| 1022650000 | IPC failed. |
| 1022660000 | HAL error. |
| 1022670000 | TLV encoding or decoding failed. |
| 1022680000 | Function module error. |
| 1022690000 | Service error. |

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  // 进入自定义模式，使分区颜色或亮度设置生效
  await coreManager.sendAtmosphereLampMode(1);
  hilog.info(0x0000, 'testTag', 'sendAtmosphereLampMode success!');
} catch (e) {
  hilog.error(0x0000, 'testTag', `sendAtmosphereLampMode error, error code: ${e}`);
}
```

### receiveAtmosphereLampMode

receiveAtmosphereLampMode(): Promise<number>

获取氛围灯当前模式。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.INTERIOR\_LIGHT\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象，返回氛围灯当前模式。0表示关闭，1表示自定义模式。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1022620000 | Signal operation failed. |
| 1022650000 | IPC failed. |
| 1022660000 | HAL error. |
| 1022680000 | Function module error. |
| 1022690000 | Service error. |

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  let mode: number = await coreManager.receiveAtmosphereLampMode();
  hilog.info(0x0000, 'testTag', `receiveAtmosphereLampMode: ${mode}`);
} catch (e) {
  hilog.error(0x0000, 'testTag', `receiveAtmosphereLampMode error, error code: ${e}`);
}
```

### sendPartitionColor

sendPartitionColor(partition: Partition, color: RgbColor): Promise<void>

设置指定分区的颜色。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.CONTROL\_INTERIOR\_LIGHT

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| partition | [Partition](js-apis-car-service-car-control.md#partition) | 是 | 目标分区。 |
| color | [RgbColor](js-apis-car-service-car-control.md#rgbcolor) | 是 | 待设置的颜色。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1022610000 | Parameter check failed. |
| 1022620000 | Signal operation failed. |
| 1022630000 | Signal subscription failed. |
| 1022640000 | Driving safety strategy denied. |
| 1022650000 | IPC failed. |
| 1022660000 | HAL error. |
| 1022670000 | TLV encoding or decoding failed. |
| 1022680000 | Function module error. |
| 1022690000 | Service error. |

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  let color: carControl.RgbColor = { red: 255, green: 0, blue: 0 };
  await coreManager.sendPartitionColor(carControl.Partition.CEILING, color);
  hilog.info(0x0000, 'testTag', 'sendPartitionColor success!');
} catch (e) {
  hilog.error(0x0000, 'testTag', `sendPartitionColor error, error code: ${e}`);
}
```

### receivePartitionColor

receivePartitionColor(partition: Partition): Promise<RgbColor>

获取指定分区的当前颜色。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.INTERIOR\_LIGHT\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| partition | [Partition](js-apis-car-service-car-control.md#partition) | 是 | 目标分区。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[RgbColor](js-apis-car-service-car-control.md#rgbcolor)> | Promise对象，返回分区的当前颜色值。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1022610000 | Parameter check failed. |
| 1022620000 | Signal operation failed. |
| 1022650000 | IPC failed. |
| 1022660000 | HAL error. |
| 1022670000 | TLV encoding or decoding failed. |
| 1022680000 | Function module error. |
| 1022690000 | Service error. |

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  let color: carControl.RgbColor = await coreManager.receivePartitionColor(carControl.Partition.CEILING);
  hilog.info(0x0000, 'testTag', `receivePartitionColor: ${JSON.stringify(color)}`);
} catch (e) {
  hilog.error(0x0000, 'testTag', `receivePartitionColor error, error code: ${e}`);
}
```

### subscribePartitionColor

subscribePartitionColor(partition: Partition, callback: ColorCallback): void

订阅指定分区的颜色变化事件。使用callback异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.INTERIOR\_LIGHT\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| partition | [Partition](js-apis-car-service-car-control.md#partition) | 是 | 目标分区。 |
| callback | [ColorCallback](js-apis-car-service-car-control.md#colorcallback) | 是 | 颜色变化回调。同一个应用进程中，同一个信号只允许有一个订阅回调。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |

**说明** 

订阅后，请在不再需要监听时调用[unsubscribePartitionColor](js-apis-car-service-car-control.md#unsubscribepartitioncolor)()取消订阅，避免回调对象无法释放导致内存泄漏。

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  const colorCallback: carControl.ColorCallback = {
    onColorChangeSignal: (color: carControl.RgbColor) => {
      hilog.info(0x0000, 'testTag', `color changed: ${JSON.stringify(color)}`);
    },
    onErrorSignal: (errorCode: number) => {
      hilog.error(0x0000, 'testTag', `color change error, error code: ${errorCode}`);
    }
  };
  coreManager.subscribePartitionColor(carControl.Partition.CEILING, colorCallback);
  hilog.info(0x0000, 'testTag', 'subscribePartitionColor success!');
} catch (e) {
  hilog.error(0x0000, 'testTag', `subscribePartitionColor error, error code: ${e}`);
}
```

### unsubscribePartitionColor

unsubscribePartitionColor(partition: Partition): void

取消订阅指定分区的颜色变化事件。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.INTERIOR\_LIGHT\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| partition | [Partition](js-apis-car-service-car-control.md#partition) | 是 | 目标分区。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1022610000 | Parameter check failed. |
| 1022620000 | Signal operation failed. |
| 1022630000 | Signal subscription failed. |
| 1022650000 | IPC failed. |
| 1022680000 | Function module error. |
| 1022690000 | Service error. |

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  coreManager.unsubscribePartitionColor(carControl.Partition.CEILING);
  hilog.info(0x0000, 'testTag', 'unsubscribePartitionColor success!');
} catch (e) {
  hilog.error(0x0000, 'testTag', `unsubscribePartitionColor error, error code: ${e}`);
}
```

### sendPartitionBrightness

sendPartitionBrightness(partition: Partition, brightness: number): Promise<void>

设置指定分区的亮度。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.CONTROL\_INTERIOR\_LIGHT

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| partition | [Partition](js-apis-car-service-car-control.md#partition) | 是 | 目标分区。 |
| brightness | number | 是 | 亮度值。必须为[0,100]内的整数：0表示最暗，100表示最亮。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1022610000 | Parameter check failed. |
| 1022620000 | Signal operation failed. |
| 1022630000 | Signal subscription failed. |
| 1022640000 | Driving safety strategy denied. |
| 1022650000 | IPC failed. |
| 1022660000 | HAL error. |
| 1022670000 | TLV encoding or decoding failed. |
| 1022680000 | Function module error. |
| 1022690000 | Service error. |

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  await coreManager.sendPartitionBrightness(carControl.Partition.CEILING, 50);
  hilog.info(0x0000, 'testTag', 'sendPartitionBrightness success!');
} catch (e) {
  hilog.error(0x0000, 'testTag', `sendPartitionBrightness error, error code: ${e}`);
}
```

### receivePartitionBrightness

receivePartitionBrightness(partition: Partition): Promise<number>

获取指定分区的当前亮度。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.INTERIOR\_LIGHT\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| partition | [Partition](js-apis-car-service-car-control.md#partition) | 是 | 目标分区。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象，返回分区的当前亮度值，取值范围：[0,100]。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1022610000 | Parameter check failed. |
| 1022620000 | Signal operation failed. |
| 1022650000 | IPC failed. |
| 1022660000 | HAL error. |
| 1022680000 | Function module error. |
| 1022690000 | Service error. |

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  let brightness: number = await coreManager.receivePartitionBrightness(carControl.Partition.CEILING);
  hilog.info(0x0000, 'testTag', `receivePartitionBrightness: ${brightness}`);
} catch (e) {
  hilog.error(0x0000, 'testTag', `receivePartitionBrightness error, error code: ${e}`);
}
```

### subscribePartitionBrightness

subscribePartitionBrightness(partition: Partition, callback: IntegerCallback): void

订阅指定分区的亮度变化事件。使用callback异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.INTERIOR\_LIGHT\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| partition | [Partition](js-apis-car-service-car-control.md#partition) | 是 | 目标分区。 |
| callback | [IntegerCallback](js-apis-car-service-car-control.md#integercallback) | 是 | 亮度变化回调。同一个应用进程中，同一个信号只允许有一个订阅回调。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |

**说明** 

订阅后，请在不再需要监听时调用[unsubscribePartitionBrightness](js-apis-car-service-car-control.md#unsubscribepartitionbrightness)()取消订阅，避免回调对象无法释放导致内存泄漏。

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  const brightnessCallback: carControl.IntegerCallback = {
    onIntegerChangeSignal: (value: number) => {
      hilog.info(0x0000, 'testTag', `brightness changed: ${value}`);
    },
    onIntegerErrorSignal: (errorCode: number) => {
      hilog.error(0x0000, 'testTag', `brightness change error, error code: ${errorCode}`);
    }
  };
  coreManager.subscribePartitionBrightness(carControl.Partition.CEILING, brightnessCallback);
  hilog.info(0x0000, 'testTag', 'subscribePartitionBrightness success!');
} catch (e) {
  hilog.error(0x0000, 'testTag', `subscribePartitionBrightness error, error code: ${e}`);
}
```

### unsubscribePartitionBrightness

unsubscribePartitionBrightness(partition: Partition): void

取消订阅指定分区的亮度变化事件。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.INTERIOR\_LIGHT\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| partition | [Partition](js-apis-car-service-car-control.md#partition) | 是 | 目标分区。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1022610000 | Parameter check failed. |
| 1022620000 | Signal operation failed. |
| 1022630000 | Signal subscription failed. |
| 1022650000 | IPC failed. |
| 1022680000 | Function module error. |
| 1022690000 | Service error. |

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  coreManager.unsubscribePartitionBrightness(carControl.Partition.CEILING);
  hilog.info(0x0000, 'testTag', 'unsubscribePartitionBrightness success!');
} catch (e) {
  hilog.error(0x0000, 'testTag', `unsubscribePartitionBrightness error, error code: ${e}`);
}
```

### getSteeringWheelAngle

getSteeringWheelAngle(): Promise<number>

获取方向盘旋转角度。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.STEERINGWHEEL\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象，返回方向盘角度。单位：度，取值范围：[-1023, 1023]，负值表示顺时针向右旋转，正值表示逆时针向左旋转。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1022620000 | Signal operation failed. |
| 1022650000 | IPC failed. |
| 1022660000 | HAL error. |
| 1022680000 | Function module error. |
| 1022690000 | Service error. |

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  let angle: number = await coreManager.getSteeringWheelAngle();
  hilog.info(0x0000, 'testTag', `getSteeringWheelAngle: ${angle}`);
} catch (e) {
  hilog.error(0x0000, 'testTag', `getSteeringWheelAngle error, error code: ${e}`);
}
```

### subscribeSteeringWheelAngle

subscribeSteeringWheelAngle(callback: FloatCallback): void

订阅方向盘旋转角度的变化事件。使用callback异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.STEERINGWHEEL\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [FloatCallback](js-apis-car-service-car-control.md#floatcallback) | 是 | 角度变化回调。同一个应用进程中，同一个信号只允许有一个订阅回调。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |

**说明** 

订阅后，请在不再需要监听时调用[unsubscribeSteeringWheelAngle](js-apis-car-service-car-control.md#unsubscribesteeringwheelangle)()取消订阅，避免回调对象无法释放导致内存泄漏。

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  const angleCallback: carControl.FloatCallback = {
    onFloatChangeSignal: (value: number) => {
      hilog.info(0x0000, 'testTag', `steering wheel angle changed: ${value}`);
    },
    onFloatErrorSignal: (errorCode: number) => {
      hilog.error(0x0000, 'testTag', `steering wheel angle change error, error code: ${errorCode}`);
    }
  };
  coreManager.subscribeSteeringWheelAngle(angleCallback);
  hilog.info(0x0000, 'testTag', 'subscribeSteeringWheelAngle success!');
} catch (e) {
  hilog.error(0x0000, 'testTag', `subscribeSteeringWheelAngle error, error code: ${e}`);
}
```

### unsubscribeSteeringWheelAngle

unsubscribeSteeringWheelAngle(): void

取消订阅方向盘旋转角度的变化事件。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.STEERINGWHEEL\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1022620000 | Signal operation failed. |
| 1022630000 | Signal subscription failed. |
| 1022650000 | IPC failed. |
| 1022680000 | Function module error. |
| 1022690000 | Service error. |

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  coreManager.unsubscribeSteeringWheelAngle();
  hilog.info(0x0000, 'testTag', 'unsubscribeSteeringWheelAngle success!');
} catch (e) {
  hilog.error(0x0000, 'testTag', `unsubscribeSteeringWheelAngle error, error code: ${e}`);
}
```

### getAcceleratorPedalPosition

getAcceleratorPedalPosition(): Promise<number>

获取油门踏板位置。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.ACCELERATOR\_PEDAL\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象，返回油门踏板位置。取值为[0,100]内的整数，0表示未踩下踏板，100表示踏板被完全踩下。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1022620000 | Signal operation failed. |
| 1022650000 | IPC failed. |
| 1022660000 | HAL error. |
| 1022680000 | Function module error. |
| 1022690000 | Service error. |

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  let position: number = await coreManager.getAcceleratorPedalPosition();
  hilog.info(0x0000, 'testTag', `getAcceleratorPedalPosition: ${position}`);
} catch (e) {
  hilog.error(0x0000, 'testTag', `getAcceleratorPedalPosition error, error code: ${e}`);
}
```

### subscribeAcceleratorPedalPosition

subscribeAcceleratorPedalPosition(callback: IntegerCallback): void

订阅油门踏板位置的变化事件。使用callback异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.ACCELERATOR\_PEDAL\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [IntegerCallback](js-apis-car-service-car-control.md#integercallback) | 是 | 踏板位置变化回调。同一个应用进程中，同一个信号只允许有一个订阅回调。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |

**说明** 

订阅后，请在不再需要监听时调用[unsubscribeAcceleratorPedalPosition](js-apis-car-service-car-control.md#unsubscribeacceleratorpedalposition)()取消订阅，避免回调对象无法释放导致内存泄漏。

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  const pedalCallback: carControl.IntegerCallback = {
    onIntegerChangeSignal: (value: number) => {
      hilog.info(0x0000, 'testTag', `accelerator pedal position changed: ${value}`);
    },
    onIntegerErrorSignal: (errorCode: number) => {
      hilog.error(0x0000, 'testTag', `accelerator pedal position change error, error code: ${errorCode}`);
    }
  };
  coreManager.subscribeAcceleratorPedalPosition(pedalCallback);
  hilog.info(0x0000, 'testTag', 'subscribeAcceleratorPedalPosition success!');
} catch (e) {
  hilog.error(0x0000, 'testTag', `subscribeAcceleratorPedalPosition error, error code: ${e}`);
}
```

### unsubscribeAcceleratorPedalPosition

unsubscribeAcceleratorPedalPosition(): void

取消订阅油门踏板位置的变化事件。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.ACCELERATOR\_PEDAL\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1022620000 | Signal operation failed. |
| 1022630000 | Signal subscription failed. |
| 1022650000 | IPC failed. |
| 1022680000 | Function module error. |
| 1022690000 | Service error. |

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  coreManager.unsubscribeAcceleratorPedalPosition();
  hilog.info(0x0000, 'testTag', 'unsubscribeAcceleratorPedalPosition success!');
} catch (e) {
  hilog.error(0x0000, 'testTag', `unsubscribeAcceleratorPedalPosition error, error code: ${e}`);
}
```

### getBrakePedalPosition

getBrakePedalPosition(): Promise<number>

获取制动踏板位置。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.BRAKE\_PEDAL\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象，返回制动踏板位置。取值为[0,100]内的整数，0表示未踩下踏板，100表示踏板被完全踩下。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1022620000 | Signal operation failed. |
| 1022650000 | IPC failed. |
| 1022660000 | HAL error. |
| 1022680000 | Function module error. |
| 1022690000 | Service error. |

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  let position: number = await coreManager.getBrakePedalPosition();
  hilog.info(0x0000, 'testTag', `getBrakePedalPosition: ${position}`);
} catch (e) {
  hilog.error(0x0000, 'testTag', `getBrakePedalPosition error, error code: ${e}`);
}
```

### subscribeBrakePedalPosition

subscribeBrakePedalPosition(callback: IntegerCallback): void

订阅制动踏板位置的变化事件。使用callback异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.BRAKE\_PEDAL\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [IntegerCallback](js-apis-car-service-car-control.md#integercallback) | 是 | 踏板位置变化回调。同一个应用进程中，同一个信号只允许有一个订阅回调。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |

**说明** 

订阅后，请在不再需要监听时调用[unsubscribeBrakePedalPosition](js-apis-car-service-car-control.md#unsubscribebrakepedalposition)()取消订阅，避免回调对象无法释放导致内存泄漏。

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  const pedalCallback: carControl.IntegerCallback = {
    onIntegerChangeSignal: (value: number) => {
      hilog.info(0x0000, 'testTag', `brake pedal position changed: ${value}`);
    },
    onIntegerErrorSignal: (errorCode: number) => {
      hilog.error(0x0000, 'testTag', `brake pedal position change error, error code: ${errorCode}`);
    }
  };
  coreManager.subscribeBrakePedalPosition(pedalCallback);
  hilog.info(0x0000, 'testTag', 'subscribeBrakePedalPosition success!');
} catch (e) {
  hilog.error(0x0000, 'testTag', `subscribeBrakePedalPosition error, error code: ${e}`);
}
```

### unsubscribeBrakePedalPosition

unsubscribeBrakePedalPosition(): void

取消订阅制动踏板位置的变化事件。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.BRAKE\_PEDAL\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1022620000 | Signal operation failed. |
| 1022630000 | Signal subscription failed. |
| 1022650000 | IPC failed. |
| 1022680000 | Function module error. |
| 1022690000 | Service error. |

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  coreManager.unsubscribeBrakePedalPosition();
  hilog.info(0x0000, 'testTag', 'unsubscribeBrakePedalPosition success!');
} catch (e) {
  hilog.error(0x0000, 'testTag', `unsubscribeBrakePedalPosition error, error code: ${e}`);
}
```

### getFuelLevel

getFuelLevel(): Promise<number>

获取剩余油量。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.DRIVE\_INFORMATION\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象，以百分比形式返回剩余油量。取值为[0,100]内的整数，0表示油箱为空，100表示油箱已满。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1022620000 | Signal operation failed. |
| 1022650000 | IPC failed. |
| 1022660000 | HAL error. |
| 1022680000 | Function module error. |
| 1022690000 | Service error. |

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  let level: number = await coreManager.getFuelLevel();
  hilog.info(0x0000, 'testTag', `getFuelLevel: ${level}`);
} catch (e) {
  hilog.error(0x0000, 'testTag', `getFuelLevel error, error code: ${e}`);
}
```

### subscribeFuelLevel

subscribeFuelLevel(callback: IntegerCallback): void

订阅剩余油量的变化事件。使用callback异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.DRIVE\_INFORMATION\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [IntegerCallback](js-apis-car-service-car-control.md#integercallback) | 是 | 油量变化回调。同一个应用进程中，同一个信号只允许有一个订阅回调。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |

**说明** 

订阅后，请在不再需要监听时调用[unsubscribeFuelLevel](js-apis-car-service-car-control.md#unsubscribefuellevel)()取消订阅，避免回调对象无法释放导致内存泄漏。

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  const fuelCallback: carControl.IntegerCallback = {
    onIntegerChangeSignal: (value: number) => {
      hilog.info(0x0000, 'testTag', `fuel level changed: ${value}`);
    },
    onIntegerErrorSignal: (errorCode: number) => {
      hilog.error(0x0000, 'testTag', `fuel level change error, error code: ${errorCode}`);
    }
  };
  coreManager.subscribeFuelLevel(fuelCallback);
  hilog.info(0x0000, 'testTag', 'subscribeFuelLevel success!');
} catch (e) {
  hilog.error(0x0000, 'testTag', `subscribeFuelLevel error, error code: ${e}`);
}
```

### unsubscribeFuelLevel

unsubscribeFuelLevel(): void

取消订阅剩余油量的变化事件。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.vehicle.DRIVE\_INFORMATION\_INFO

**系统能力：** SystemCapability.CarService.CarControl

**设备行为差异：** 该接口在Car的部分设备中可正常调用，在不支持的设备中返回1022620000错误码。

**起始版本：** 26.0.1

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-car.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1022620000 | Signal operation failed. |
| 1022630000 | Signal subscription failed. |
| 1022650000 | IPC failed. |
| 1022680000 | Function module error. |
| 1022690000 | Service error. |

**示例：**

```typescript
try {
  let coreManager: carControl.CoreManager = carControl.getCoreManager();
  coreManager.unsubscribeFuelLevel();
  hilog.info(0x0000, 'testTag', 'unsubscribeFuelLevel success!');
} catch (e) {
  hilog.error(0x0000, 'testTag', `unsubscribeFuelLevel error, error code: ${e}`);
}
```

## Partition

氛围灯分区枚举。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.CarControl

**起始版本：** 26.0.1

| 名称 | 值 | 说明 |
| --- | --- | --- |
| CEILING | 0 | 天花板区域。 |
| HIGH | 1 | 高区域。 |
| MID | 2 | 中区域。 |
| LOW | 3 | 低区域。 |

## RgbColor

RGB颜色，用于无级色彩调整。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.CarControl

**起始版本：** 26.0.1

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| red | number | 否 | 否 | 红色通道。数值越大，红色分量越强（0表示无红色，255表示全红色）。取值应为[0,255]内的整数。 |
| green | number | 否 | 否 | 绿色通道。数值越大，绿色分量越强（0表示无绿色，255表示全绿色）。取值应为[0,255]内的整数。 |
| blue | number | 否 | 否 | 蓝色通道。数值越大，蓝色分量越强（0表示无蓝色，255表示全蓝色）。取值应为[0,255]内的整数。 |

## ColorCallback

分区颜色变化回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.CarControl

**起始版本：** 26.0.1

### onColorChangeSignal

onColorChangeSignal(color: RgbColor): void

上报正常颜色信号的回调函数。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.CarControl

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | [RgbColor](js-apis-car-service-car-control.md#rgbcolor) | 是 | 分区的当前颜色值。 |

### onErrorSignal

onErrorSignal(errorCode: number): void

异常信号上报回调函数。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.CarControl

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| errorCode | number | 是 | 错误码。可能的值：  1022610000：参数校验失败。  1022620000：信号操作失败。  1022630000：信号订阅失败。  1022650000：IPC失败。  1022660000：HAL错误。  1022670000：TLV编解码失败。  1022680000：功能模块错误。  1022690000：服务错误。 |

## IntegerCallback

整数信号回调接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.CarControl

**起始版本：** 26.0.1

### onIntegerChangeSignal

onIntegerChangeSignal(value: number): void

上报正常信号的回调函数。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.CarControl

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | 整数信号值。 |

### onIntegerErrorSignal

onIntegerErrorSignal(errorCode: number): void

异常信号上报回调函数。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.CarControl

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| errorCode | number | 是 | 错误码。可能的值：  1022610000：参数校验失败。  1022620000：信号操作失败。  1022630000：信号订阅失败。  1022650000：IPC失败。  1022660000：HAL错误。  1022680000：功能模块错误。  1022690000：服务错误。 |

## FloatCallback

Float信号回调接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.CarControl

**起始版本：** 26.0.1

### onFloatChangeSignal

onFloatChangeSignal(value: number): void

上报正常信号的回调函数。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.CarControl

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | 浮点信号值。 |

### onFloatErrorSignal

onFloatErrorSignal(errorCode: number): void

异常信号上报回调函数。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.CarControl

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| errorCode | number | 是 | 错误码。可能的值：  1022610000：参数校验失败。  1022620000：信号操作失败。  1022630000：信号订阅失败。  1022650000：IPC失败。  1022660000：HAL错误。  1022680000：功能模块错误。  1022690000：服务错误。 |

## BytesCallback

字节信号回调接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.CarControl

**起始版本：** 26.0.1

### onBytesChangeSignal

onBytesChangeSignal(value: Uint8Array): void

上报正常信号的回调函数。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.CarControl

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | Uint8Array | 是 | 字节信号值。 |

### onBytesErrorSignal

onBytesErrorSignal(errorCode: number): void

异常信号上报回调函数。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.CarService.CarControl

**起始版本：** 26.0.1

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| errorCode | number | 是 | 错误码。可能的值：  1022610000：参数校验失败。  1022620000：信号操作失败。  1022630000：信号订阅失败。  1022650000：IPC失败。  1022660000：HAL错误。  1022670000：TLV编解码失败。  1022680000：功能模块错误。  1022690000：服务错误。 |
