---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/car-carcontrol
title: 车辆状态查询与控制设置
breadcrumb: 指南 > 系统 > 硬件 > Car Kit（车服务） > 车辆状态查询与控制设置
category: harmonyos-guides
scraped_at: 2026-12-25T07:59:57+08:00
doc_updated_at: 2026-12-24
content_hash: sha256:2f154ab5fb567978b1fba41d1f19c9dcee3b666b1256c741704192dcaf6d78c2
---

## 场景介绍

从API版本26.0.1开始，新增车辆状态查询与控制设置公共接口，支持在车载环境中控制与获取氛围灯状态，以及获取方向盘角度、车辆底盘状态和燃油系统状态。

应用可以通过CoreManager控制氛围灯的分区颜色与亮度，并订阅其变化；也可以查询方向盘角度、油门或制动踏板位置和剩余油量，并订阅其变化。常见使用场景如下：

* 控制氛围灯：应用进入氛围灯自定义模式后，设置指定分区的颜色与亮度，实现个性化氛围灯效果。
* 订阅氛围灯变化：当分区颜色或亮度被其他途径改变时，应用通过订阅变化事件及时感知并更新UI。
* 查询车辆状态：应用获取方向盘角度、油门或制动踏板位置、剩余油量等车辆状态信息，用于展示或业务处理。
* 订阅车辆状态变化：应用订阅车辆状态变化事件，在状态变化时执行相应业务逻辑。

**说明** 

不同车辆控制功能取决于车型的硬件能力。当前车型不支持的分区或硬件状态信号（方向盘角度、油门或制动踏板位置、剩余油量），调用对应的getXxx()或receiveXxx()方法时会抛出错误码1022620000。氛围灯仅开放自定义模式，分区颜色或亮度设置仅在自定义模式下生效。

## 约束与限制

### 权限限制

在申请权限前，请保证符合[权限使用的基本原则](app-permission-mgmt-overview.md#权限使用的基本原则)。然后参考[配置文件权限声明指导文档](declare-permissions.md)声明对应权限。

以下权限受限开放。权限申请方式请参见[申请使用受限权限](declare-permissions-in-acl.md)。

| 权限名 | 说明 |
| --- | --- |
| [ohos.permission.vehicle.CONTROL\_INTERIOR\_LIGHT](restricted-permissions.md#ohospermissionvehiclecontrol_interior_light) | 允许程序调用设置氛围灯相关接口。 |
| [ohos.permission.vehicle.INTERIOR\_LIGHT\_INFO](restricted-permissions.md#ohospermissionvehicleinterior_light_info) | 允许程序调用订阅或获取氛围灯相关接口。 |
| [ohos.permission.vehicle.STEERINGWHEEL\_INFO](restricted-permissions.md#ohospermissionvehiclesteeringwheel_info) | 允许程序调用订阅或获取方向盘旋转角度相关接口。 |
| [ohos.permission.vehicle.ACCELERATOR\_PEDAL\_INFO](restricted-permissions.md#ohospermissionvehicleaccelerator_pedal_info) | 允许程序调用订阅或获取加速踏板相关接口。 |
| [ohos.permission.vehicle.BRAKE\_PEDAL\_INFO](restricted-permissions.md#ohospermissionvehiclebrake_pedal_info) | 允许程序调用订阅或获取加速踏板相关接口。 |
| [ohos.permission.vehicle.DRIVE\_INFORMATION\_INFO](restricted-permissions.md#ohospermissionvehicledrive_information_info) | 允许程序调用订阅或获取剩余油量相关接口。 |

## 接口说明

车辆控制使用接口如下：

**获取车辆控制核心管理器：**

| 接口名 | 描述 |
| --- | --- |
| [getCoreManager](../harmonyos-references/js-apis-car-service-car-control.md#carcontrolgetcoremanager)(): CoreManager | 获取车辆控制核心管理器实例。 |

**CoreManager接口（氛围灯控制）：**

| 接口名 | 描述 |
| --- | --- |
| [sendAtmosphereLampMode](../harmonyos-references/js-apis-car-service-car-control.md#sendatmospherelampmode)(mode: number): Promise<void> | 设置氛围灯模式。使用Promise异步回调。 |
| [receiveAtmosphereLampMode](../harmonyos-references/js-apis-car-service-car-control.md#receiveatmospherelampmode)(): Promise<number> | 获取氛围灯当前模式。使用Promise异步回调。 |
| [sendPartitionColor](../harmonyos-references/js-apis-car-service-car-control.md#sendpartitioncolor)(partition: [Partition](../harmonyos-references/js-apis-car-service-car-control.md#partition), color: [RgbColor](../harmonyos-references/js-apis-car-service-car-control.md#rgbcolor)): Promise<void> | 设置指定分区的颜色。使用Promise异步回调。 |
| [receivePartitionColor](../harmonyos-references/js-apis-car-service-car-control.md#receivepartitioncolor)(partition: [Partition](../harmonyos-references/js-apis-car-service-car-control.md#partition)): Promise<[RgbColor](../harmonyos-references/js-apis-car-service-car-control.md#rgbcolor)> | 获取指定分区的当前颜色。使用Promise异步回调。 |
| [subscribePartitionColor](../harmonyos-references/js-apis-car-service-car-control.md#subscribepartitioncolor)(partition: [Partition](../harmonyos-references/js-apis-car-service-car-control.md#partition), callback: [ColorCallback](../harmonyos-references/js-apis-car-service-car-control.md#colorcallback)): void | 订阅指定分区的颜色变化事件。 |
| [unsubscribePartitionColor](../harmonyos-references/js-apis-car-service-car-control.md#unsubscribepartitioncolor)(partition: [Partition](../harmonyos-references/js-apis-car-service-car-control.md#partition)): void | 取消订阅指定分区的颜色变化事件。 |
| [sendPartitionBrightness](../harmonyos-references/js-apis-car-service-car-control.md#sendpartitionbrightness)(partition: [Partition](../harmonyos-references/js-apis-car-service-car-control.md#partition), brightness: number): Promise<void> | 设置指定分区的亮度。使用Promise异步回调。 |
| [receivePartitionBrightness](../harmonyos-references/js-apis-car-service-car-control.md#receivepartitionbrightness)(partition: [Partition](../harmonyos-references/js-apis-car-service-car-control.md#partition)): Promise<number> | 获取指定分区的当前亮度。使用Promise异步回调。 |
| [subscribePartitionBrightness](../harmonyos-references/js-apis-car-service-car-control.md#subscribepartitionbrightness)(partition: [Partition](../harmonyos-references/js-apis-car-service-car-control.md#partition), callback: [IntegerCallback](../harmonyos-references/js-apis-car-service-car-control.md#integercallback)): void | 订阅指定分区的亮度变化事件。 |
| [unsubscribePartitionBrightness](../harmonyos-references/js-apis-car-service-car-control.md#unsubscribepartitionbrightness)(partition: [Partition](../harmonyos-references/js-apis-car-service-car-control.md#partition)): void | 取消订阅指定分区的亮度变化事件。 |

**CoreManager接口（车辆状态查询）：**

| 接口名 | 描述 |
| --- | --- |
| [getSteeringWheelAngle](../harmonyos-references/js-apis-car-service-car-control.md#getsteeringwheelangle)(): Promise<number> | 获取方向盘旋转角度。使用Promise异步回调。 |
| [subscribeSteeringWheelAngle](../harmonyos-references/js-apis-car-service-car-control.md#subscribesteeringwheelangle)(callback: [FloatCallback](../harmonyos-references/js-apis-car-service-car-control.md#floatcallback)): void | 订阅方向盘旋转角度的变化事件。 |
| [unsubscribeSteeringWheelAngle](../harmonyos-references/js-apis-car-service-car-control.md#unsubscribesteeringwheelangle)(): void | 取消订阅方向盘旋转角度的变化事件。 |
| [getAcceleratorPedalPosition](../harmonyos-references/js-apis-car-service-car-control.md#getacceleratorpedalposition)(): Promise<number> | 获取油门踏板位置。使用Promise异步回调。 |
| [subscribeAcceleratorPedalPosition](../harmonyos-references/js-apis-car-service-car-control.md#subscribeacceleratorpedalposition)(callback: [IntegerCallback](../harmonyos-references/js-apis-car-service-car-control.md#integercallback)): void | 订阅油门踏板位置的变化事件。 |
| [unsubscribeAcceleratorPedalPosition](../harmonyos-references/js-apis-car-service-car-control.md#unsubscribeacceleratorpedalposition)(): void | 取消订阅油门踏板位置的变化事件。 |
| [getBrakePedalPosition](../harmonyos-references/js-apis-car-service-car-control.md#getbrakepedalposition)(): Promise<number> | 获取制动踏板位置。使用Promise异步回调。 |
| [subscribeBrakePedalPosition](../harmonyos-references/js-apis-car-service-car-control.md#subscribebrakepedalposition)(callback: [IntegerCallback](../harmonyos-references/js-apis-car-service-car-control.md#integercallback)): void | 订阅制动踏板位置的变化事件。 |
| [unsubscribeBrakePedalPosition](../harmonyos-references/js-apis-car-service-car-control.md#unsubscribebrakepedalposition)(): void | 取消订阅制动踏板位置的变化事件。 |
| [getFuelLevel](../harmonyos-references/js-apis-car-service-car-control.md#getfuellevel)(): Promise<number> | 获取剩余油量。使用Promise异步回调。 |
| [subscribeFuelLevel](../harmonyos-references/js-apis-car-service-car-control.md#subscribefuellevel)(callback: [IntegerCallback](../harmonyos-references/js-apis-car-service-car-control.md#integercallback)): void | 订阅剩余油量的变化事件。 |
| [unsubscribeFuelLevel](../harmonyos-references/js-apis-car-service-car-control.md#unsubscribefuellevel)(): void | 取消订阅剩余油量的变化事件。 |

## 开发步骤

1. 导入相关模块。

   ```typescript
   import { carControl } from '@kit.CarKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   ```
2. 获取CoreManager实例。

   ```typescript
   try {
     let coreManager: carControl.CoreManager = carControl.getCoreManager();
     hilog.info(0x0000, 'testTag', 'getCoreManager success!');
   } catch (e) {
     hilog.error(0x0000, 'testTag', `getCoreManager error, error code: ${e}`);
   }
   ```
3. 控制氛围灯分区颜色与亮度。

   分区颜色或亮度设置仅在自定义模式下生效。应用可先通过[sendAtmosphereLampMode](../harmonyos-references/js-apis-car-service-car-control.md#sendatmospherelampmode)(1)进入自定义模式，再通过[sendPartitionColor](../harmonyos-references/js-apis-car-service-car-control.md#sendpartitioncolor)()和[sendPartitionBrightness](../harmonyos-references/js-apis-car-service-car-control.md#sendpartitionbrightness)()设置目标分区的颜色与亮度；也可通过[receivePartitionColor](../harmonyos-references/js-apis-car-service-car-control.md#receivepartitioncolor)()、[receivePartitionBrightness](../harmonyos-references/js-apis-car-service-car-control.md#receivepartitionbrightness)()获取当前值。上述异步接口需使用await等待返回结果。

   ```typescript
   try {
     let coreManager: carControl.CoreManager = carControl.getCoreManager();
     // 进入自定义模式，使分区颜色或亮度设置生效
     await coreManager.sendAtmosphereLampMode(1);
     // 设置天花板区域颜色为红色
     let color: carControl.RgbColor = { red: 255, green: 0, blue: 0 };
     await coreManager.sendPartitionColor(carControl.Partition.CEILING, color);
     // 设置天花板区域亮度为50
     await coreManager.sendPartitionBrightness(carControl.Partition.CEILING, 50);
     // 获取当前颜色与亮度
     let currentColor: carControl.RgbColor = await coreManager.receivePartitionColor(carControl.Partition.CEILING);
     let currentBrightness: number = await coreManager.receivePartitionBrightness(carControl.Partition.CEILING);
     hilog.info(0x0000, 'testTag',
       `color: ${JSON.stringify(currentColor)}, brightness: ${currentBrightness}`);
   } catch (e) {
     hilog.error(0x0000, 'testTag', `control atmosphere lamp error, error code: ${e}`);
   }
   ```
4. 订阅或取消订阅氛围灯分区颜色变化。

   应用可通过[subscribePartitionColor](../harmonyos-references/js-apis-car-service-car-control.md#subscribepartitioncolor)()订阅分区颜色变化事件，在回调中进行业务处理；在不再需要监听时，通过[unsubscribePartitionColor](../harmonyos-references/js-apis-car-service-car-control.md#unsubscribepartitioncolor)()取消订阅。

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
     // 取消订阅
     coreManager.unsubscribePartitionColor(carControl.Partition.CEILING);
     hilog.info(0x0000, 'testTag', 'unsubscribePartitionColor success!');
   } catch (e) {
     hilog.error(0x0000, 'testTag', `subscribePartitionColor error, error code: ${e}`);
   }
   ```
5. 获取车辆状态。

   应用可通过[getSteeringWheelAngle](../harmonyos-references/js-apis-car-service-car-control.md#getsteeringwheelangle)()获取方向盘角度，通过[getAcceleratorPedalPosition](../harmonyos-references/js-apis-car-service-car-control.md#getacceleratorpedalposition)()、[getBrakePedalPosition](../harmonyos-references/js-apis-car-service-car-control.md#getbrakepedalposition)()获取油门或制动踏板位置，通过[getFuelLevel](../harmonyos-references/js-apis-car-service-car-control.md#getfuellevel)()获取剩余油量。上述异步接口需使用await等待返回结果；若当前车型不支持对应信号，会抛出错误码1022620000。

   ```typescript
   try {
     let coreManager: carControl.CoreManager = carControl.getCoreManager();
     let angle: number = await coreManager.getSteeringWheelAngle();
     let acceleratorPosition: number = await coreManager.getAcceleratorPedalPosition();
     let brakePosition: number = await coreManager.getBrakePedalPosition();
     let fuelLevel: number = await coreManager.getFuelLevel();
     hilog.info(0x0000, 'testTag',
       `angle: ${angle}, accelerator: ${acceleratorPosition}, brake: ${brakePosition}, fuel: ${fuelLevel}`);
   } catch (e) {
     hilog.error(0x0000, 'testTag', `get vehicle status error, error code: ${e}`);
   }
   ```
6. 订阅或取消订阅车辆状态变化。

   应用可通过[subscribeSteeringWheelAngle](../harmonyos-references/js-apis-car-service-car-control.md#subscribesteeringwheelangle)()、[subscribeAcceleratorPedalPosition](../harmonyos-references/js-apis-car-service-car-control.md#subscribeacceleratorpedalposition)()、[subscribeBrakePedalPosition](../harmonyos-references/js-apis-car-service-car-control.md#subscribebrakepedalposition)()、[subscribeFuelLevel](../harmonyos-references/js-apis-car-service-car-control.md#subscribefuellevel)()订阅车辆状态变化事件；在不再需要监听时，通过对应的unsubscribe接口取消订阅。

   ```typescript
   try {
     let coreManager: carControl.CoreManager = carControl.getCoreManager();
     const intCallback: carControl.IntegerCallback = {
       onIntegerChangeSignal: (value: number) => {
         hilog.info(0x0000, 'testTag', `signal changed: ${value}`);
       },
       onIntegerErrorSignal: (errorCode: number) => {
         hilog.error(0x0000, 'testTag', `signal change error, error code: ${errorCode}`);
       }
     };
     // 订阅油门踏板位置变化
     coreManager.subscribeAcceleratorPedalPosition(intCallback);
     hilog.info(0x0000, 'testTag', 'subscribeAcceleratorPedalPosition success!');
     // 取消订阅油门踏板位置变化
     coreManager.unsubscribeAcceleratorPedalPosition();
     hilog.info(0x0000, 'testTag', 'unsubscribeAcceleratorPedalPosition success!');
   } catch (e) {
     hilog.error(0x0000, 'testTag', `subscribe vehicle status error, error code: ${e}`);
   }
   ```
