---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/watch_query_connected_devices
title: 已连接对端设备查询
breadcrumb: 指南 > 系统 > 硬件 > Wear Engine Kit（穿戴服务） > 穿戴侧应用开发 > 已连接对端设备查询
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:59+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:dafe9389cc8705a6cc65857aa87f60d81d612449c11b9efb1c89877d563562e9
---

Wear Engine提供查询用户在穿戴侧已连接的对端设备列表的接口。

建议开发者在使用Wear Engine其他API接口前先实现该接口功能，从已连接的对端设备列表中选定设备。

1. 调用[getDeviceClient](../harmonyos-references/wearengine_api.md#wearenginegetdeviceclient)方法，获取[DeviceClient](../harmonyos-references/wearengine_api.md#deviceclient)对象。
2. 调用[getConnectedDevices](../harmonyos-references/wearengine_api.md#getconnecteddevices)方法，查询用户已连接的对端设备列表。
3. 从已连接设备列表中选定需要通信的对端设备。
4. 查询对端设备的操作系统类型。

   ```typescript
   // 步骤1：获取DeviceClient对象
   // this.getUIContext().getHostContext() 表示应用上下文Context对象
   let deviceClient: wearEngine.DeviceClient =
     wearEngine.getDeviceClient(this.getUIContext().getHostContext());

   // 步骤2：调用getConnectedDevices方法，查询用户是否有已连接的对端设备
   deviceClient.getConnectedDevices().then(devices => {
     // 处理返回的设备列表
     this.deviceList = devices;
     this.printContent += `Succeeded in getting deviceList, deviceList number is ${devices.length}` + '\n';
     console.info(`Succeeded in getting deviceList, deviceList number is ${devices.length}`);
     // 步骤3：从已连接设备列表中选定需要通信的设备
     if (devices.length > 0) {
       this.targetDevice = devices[0];
       this.printContent += 'Succeeded in getting target device.' + '\n';
       console.info('Succeeded in getting target device.');
       // 步骤4：查询对端设备的操作系统类型
       let osCategory: wearEngine.OsCategory | undefined = this.targetDevice.osCategory;
       this.printContent += `The osCategory of target device is ${osCategory}` + '\n';
       console.info(`The osCategory of target device is ${osCategory}`);
     } else {
       this.printContent += 'Failed to get target device. deviceList is empty.' + '\n';
       console.error('Failed to get target device. deviceList is empty.');
     }
   }).catch((error: BusinessError) => {
     // 处理调用失败时捕获到的异常
     this.printContent += `Failed to get deviceList. Code is ${error.code}, message is ${error.message}` + '\n';
     console.error(`Failed to get deviceList. Code is ${error.code}, message is ${error.message}`);
   })
   ```
