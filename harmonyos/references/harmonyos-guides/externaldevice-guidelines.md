---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/externaldevice-guidelines
title: 开发带UI界面基础驱动
breadcrumb: 指南 > 系统 > 硬件 > Driver Development Kit（驱动开发服务） > 扩展外设基础驱动开发 > 开发带UI界面基础驱动
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:58+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:784029873e170c311ebffb02d5f782c424a0748a0fcca6da63e2ea8b214e7723
---

## 场景介绍

开发者开发带UI界面的基础驱动，适用于各种复合设备，需要通过UI界面设置对应的独特驱动能力或者通过UI界面展示从设备侧获取的信息，例如带有侧键的鼠标，手写板，身份证读卡器等设备。

## 环境搭建

请参考[环境准备](environmental-preparation.md)完成开发前的准备工作。

## 接口说明

扩展外设管理基本能力如下，更多详情请查阅[@ohos.driver.deviceManager](../harmonyos-references/js-apis-driver-devicemanager.md)。

**表1** 扩展外设管理基本能力接口

| 接口名 | 描述 |
| --- | --- |
| queryDevices(busType?: number): Array<Readonly<Device>> | 查询扩展外设列表。 |
| bindDriverWithDeviceId(deviceId: number, onDisconnect: AsyncCallback<number>): Promise<RemoteDeviceDriver> | 绑定设备的Promise形式，API version 19开始支持。 |
| unbindDriverWithDeviceId(deviceId: number): Promise<number> | 解绑设备的Promise形式，API version 19开始支持。 |

## 开发步骤

应用可通过查询绑定扩展外设，从而使用扩展外设的定制驱动能力。

开发示例如下（仅供参考）：为开发者提供的示例代码为同时开发客户端和服务端的Demo，并实现IPC通信。

1. 创建新工程，请参考[创建一个新的工程](ide-create-new-project.md)，创建一个HarmonyOS工程。

   **说明** 

   * 开发驱动客户端，请选择Empty Ability模板。
   * 开发驱动服务端，请选择Native C++模板。
   * 同时开发驱动客户端和服务端，请选择Native C++模板。
2. 在文件中导入相关Kit，并声明想要绑定的USB设备的productId、vendorId以及与驱动通信的Code。

   **说明** 

   以下示例代码均写在entry/src/main/ets/pages/Index.ets文件中。

   ```typescript
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import { deviceManager } from '@kit.DriverDevelopmentKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   import { rpc } from '@kit.IPCKit';

   const REQUEST_CODE: number = 99; // 自定义通信Code，此处仅供参考
   const productId: number = 4258;  // 请声明连接的USB设备的productId
   const vendorId: number = 4817;   // 请声明连接的USB设备的vendorId
   const DOMAIN = 0x0000;
   ```
3. 定义message变量和远程对象变量，后续与驱动通信使用。

   **说明** 

   第3步开始，以下接口均在struct Index{}中定义。

   ```typescript
   @State message: string = 'Hello';
   private remote: rpc.IRemoteObject | null = null;
   ```
4. 定义查询设备接口，通过queryDevices获取目标设备ID。

   ```typescript
   private async queryTargetDeviceId(): Promise<number> {
     try {
       const devices: deviceManager.Device[] = deviceManager.queryDevices(deviceManager.BusType.USB);
       const index = devices.findIndex((item: deviceManager.Device) => {
         let usbDevice = item as deviceManager.USBDevice;
         // 如果不知道设备productId和vendorId，可以通过该日志查看连接的usb设备的相关信息
         hilog.info(DOMAIN, 'testTag', `usbDevice.productId = ${usbDevice.productId}, usbDevice.vendorId = ${usbDevice.vendorId}`);
         return usbDevice.productId === productId && usbDevice.vendorId === vendorId;
       });
       if (index < 0) {
         hilog.error(DOMAIN, 'testTag', 'can not find device');
         return -1;
       }
       hilog.info(DOMAIN, 'testTag', `queryTargetDeviceId index = ${index}, deviceId = ${devices[index].deviceId}`);
       return devices[index].deviceId;
     } catch (error) {
       hilog.error(DOMAIN, 'testTag', `queryDevice failed, err: ${JSON.stringify(error)}`);
     }
     return -1;
   }
   ```
5. 定义获取对应驱动远程对象的接口，通过bindDriverWithDeviceId获取远程对象。

   ```typescript
   private async getDriverRemote(deviceId: number): Promise<rpc.IRemoteObject | null> {
     try {
       let remoteDeviceDriver: deviceManager.RemoteDeviceDriver = await deviceManager.bindDriverWithDeviceId(deviceId,
         (err: BusinessError, id: number) => {
           hilog.error(DOMAIN, 'testTag', `device[${id}] id disconnect, err: ${JSON.stringify(err)}`);
         });
       return remoteDeviceDriver.remote;
     } catch (error) {
       hilog.error(DOMAIN, 'testTag', `bindDriverWithDeviceId failed, err: ${JSON.stringify(error)}`);
     }
     return null;
   }
   ```
6. 定义与远程对象通信接口，通过sendMessageRequest与远程对象进行IPC通信。

   ```typescript
   private async communicateWithRemote(): Promise<void> {
     const deviceId: number = await this.queryTargetDeviceId();
     hilog.info(DOMAIN, 'testTag', `queryTargetDeviceId, deviceId=${deviceId}`);
     if (deviceId < 0) {
       hilog.error(DOMAIN, 'testTag', 'can not find target device');
       return;
     }
     this.remote = await this.getDriverRemote(deviceId);
     if (this.remote === null) {
       hilog.error(DOMAIN, 'testTag', `getDriverRemote failed`);
       return;
     }

     let option = new rpc.MessageOption();
     let data = new rpc.MessageSequence();
     let reply = new rpc.MessageSequence();

     try {
       // 向驱动发送信息"Hello"
       hilog.info(DOMAIN, 'testTag', `communicateWithRemote, message=${this.message}`);
       data.writeString(this.message);

       await this.remote.sendMessageRequest(REQUEST_CODE, data, reply, option);
       // 获取驱动返回信息"Hello world"
       this.message = reply.readString();
       hilog.info(DOMAIN, 'testTag', `sendMessageRequest, message: ${this.message}`);
     } catch (error) {
       hilog.error(DOMAIN, 'testTag', `sendMessageRequest failed, err: ${JSON.stringify(error)}`);
     }
   }
   ```
7. 渲染UI界面，更多UI界面开发请参考[UI开发](arkts-ui-development.md)。

   ```typescript
   build() {
     Row() {
       Column() {
         Text(this.message)
           .fontSize($r('app.float.page_text_font_size'))
           .fontWeight(FontWeight.Bold)
           .onClick(() => {
             // 点击"Hello"，与远程对象通信，显示"Hello World"
             this.communicateWithRemote();
           })
       }
       .width('100%')
     }
     .height('100%')
   }
   ```
8. 接下来请参考[开发无UI界面基础驱动](driverextensionability.md)，进行对应驱动的示例代码开发。

## 应用签名

**注意** 

先配置权限，再自动签名。

应用需要配置签名文件才能在设备上运行，并且扩展外设管理客户端开发，需要配置扩展外设的权限：ohos.permission.ACCESS\_EXTENSIONAL\_DEVICE\_DRIVER及ohos.permission.ACCESS\_DDK\_DRIVERS。

* ohos.permission.ACCESS\_EXTENSIONAL\_DEVICE\_DRIVER

  在module.json5配置文件的requestPermissions标签中[声明权限](declare-permissions.md)后，即可获得授权。
* ohos.permission.ACCESS\_DDK\_DRIVERS（API version 18及以上版本，需要申请此权限。）

  1. 在module.json5配置文件的requestPermissions标签中[声明权限](declare-permissions.md)。
  2. 在HarmonyOS开发者中心申请"外设驱动访问权限"开放能力：

     + 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，选择"开发者管理 > ID、证书和Profile > APP ID > 开放能力管理"。
     + 在"选择应用"下拉框中，配置对应的应用。
     + 在下方搜索栏中搜索"外设驱动访问权限"，点击其对应的"申请"。

     详细操作请参考[外设驱动访问权限申请指南](../doccenter-capabilities/driverextensin-permission-request.md)。

     说明： 申请通过后，该能力才会在应用的签名Profile中体现；需重新生成/更新Profile并重新安装应用，权限方可生效。
