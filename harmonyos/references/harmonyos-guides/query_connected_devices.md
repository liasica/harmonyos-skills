---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/query_connected_devices
title: 已连接穿戴设备查询
breadcrumb: 指南 > 系统 > 硬件 > Wear Engine Kit（穿戴服务） > 手机侧应用开发 > 应用开发 > 已连接穿戴设备查询
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:59+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:23e72443424a755c4a0d0929f2f70ddf57325ac0f767ea74de82a4ca6b810f76
---

**说明** 

该接口的调用前，需要在开发者联盟申请设备基础信息权限（具体请参考[申请接入Wear Engine服务](wearengine_apply.md)）。

Wear Engine提供查询用户已连接的穿戴设备列表（即支持Wear Engine能力且与手机侧运动健康App处于连接状态的穿戴设备）的接口。

建议开发者在使用Wear Engine其他API接口前先实现该接口功能。

1. 应用调用[wearEngine](../harmonyos-references/wearengine_api.md)中的[getDeviceClient](../harmonyos-references/wearengine_api.md#wearenginegetdeviceclient)方法，获取[DeviceClient](../harmonyos-references/wearengine_api.md#deviceclient)对象。
2. 调用[getConnectedDevices](../harmonyos-references/wearengine_api.md#getconnecteddevices)方法，查询用户已连接的穿戴设备列表。

   ```typescript
   let deviceList: wearEngine.Device[] = [];
   deviceClient.getConnectedDevices().then(devices => {
     // 存储已连接的设备列表
     deviceList = devices;
     // ...
     console.info(`Succeeded in getting deviceList, devices number is ${deviceList.length}`);
   }).catch((error: BusinessError) => {
     // 处理调用失败时捕获到的异常
     // ...
     console.error(`Failed to get deviceList. Code is ${error.code}, message is ${error.message}`);
   });
   ```
