---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-background-sensors-banned-analysis
title: 应用退后台禁止使用传感器问题分析
breadcrumb: 最佳实践 > 功耗 > 应用功耗分析 > 应用退后台禁止使用传感器问题分析
category: best-practices
scraped_at: 2026-12-16T17:15:24+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:50112c5943a6043111656f1599f8fa31a49292cb461d505f90d688e29b60b333
---

## 应用退后台禁止使用传感器介绍

手机中的传感器（如加速度计、陀螺仪、磁力计、环境光传感器等）是重要的硬件资源，用于提供各种功能，如运动检测、方向感知、屏幕亮度调整等。这些传感器在运行时会消耗电池电量，并占用处理器资源。因此，合理管理和优化传感器资源的使用对于提升手机性能和延长电池寿命至关重要。

当应用在前台运行时，用户可以直接与之交互，此时应用需要实时获取传感器数据以提供准确的服务。然而，当应用切换到后台时，用户不再直接与之交互，此时继续持有传感器资源可能会导致不必要的资源浪费。因此，在后台非保活场景下，应避免应用持有不必要的传感器资源。

## 问题定位流程

### 应用开发调试阶段自检

1. 环境准备：本地配置好日志抓取和日志解析工具

   * hilogtool：<https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hilog-tool>
   * hilog：<https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hilog>
2. 判断应用内所有界面退后台后，是否存在传感器没有关闭的行为

   * 方法一：通过DevEco软件日志栏中实时过滤(搜索栏支持正则匹配搜索)：(bundleName).\*open the sensor|(bundleName).\*close the sensor

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/IdklPETnT1OdxjI9Mi0Wjw/zh-cn_image_0000002807782564.png?HW-CC-KV=V1&HW-CC-Date=20261216T091524Z&HW-CC-Expire=31536000000&HW-CC-Sign=C52D6D0A522BD973C1F67634A07346466492A242F616711D6E3643DBFA652965)

   * 方法二：本地使用命令行控制台实时过滤日志：hdc shell hilog | grep -i "(bundleName).\*open the sensor|(bundleName).\*close the sensor"

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/WOpID1j4Q-W7AjKXWNK0kQ/zh-cn_image_0000002835662565.png?HW-CC-KV=V1&HW-CC-Date=20261216T091524Z&HW-CC-Expire=31536000000&HW-CC-Sign=1019D1DDB74CE665B03B8B365A784ADC533732258C91750837C553D24F853441)
3. 判断应用在后台是否存在长时任务

   * 过滤关键词：suspend\_manager.\*(bundleName)

     + 应用后台不存在长时任务

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/V9jQKUqVQb2s_5RMSOMVYg/zh-cn_image_0000002835942567.png?HW-CC-KV=V1&HW-CC-Date=20261216T091524Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5398E2AA31A07CB0908EAF484696B5B3A297728615FD102EA32E32D3BF505D5)

     + 应用后台存在长时任务

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/dhe3irfsTL69A4yCmKrhCw/zh-cn_image_0000002807502574.png?HW-CC-KV=V1&HW-CC-Date=20261216T091524Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C3295FB264CD134EAB0CFDAAA42C5F6613E8BE1B4E8F2D9DE74036B70BEF15A)
4. 如果存在应用退后台后还存在没有关闭的传感器，并且没有长时任务保活，需要进行优化，合理使用资源。

   * 优化建议：在应用退后台后主动调用sensor.off关闭传感器

   ```typescript
   import { UIAbility } from '@kit.AbilityKit';
   import { sensor } from '@kit.SensorServiceKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   export default class EntryAbility extends UIAbility {
       // ...
       onForeground(): void {
         try {
           //In the foreground, listen to the required type of sensor based on the service requirements
           sensor.on(sensor.SensorId.ACCELEROMETER, (data: sensor.AccelerometerResponse) => {
             console.info("Succeeded in obtaining data.x:" + data.x + "y:" + data.y + "z:" + data.z);
           }, {
             interval: 100000000
           });
       } catch (error) {
           let err = error as BusinessError;
           hilog.warn(0x000, 'testTag', `sensor on failed, code=${err.code}, message=${err.message}`);
       }
   }
     onBackground(): void {
       try {
         //The backstage cancels the listening
         sensor.off(sensor.SensorId.ACCELEROMETER);
       } catch (error) {
         let err = error as BusinessError;
         hilog.warn(0x000, 'testTag', `sensor off failed, code=${err.code}, message=${err.message}`);
       }
     }
   }
   ```

### 应用上架问题分析

1. 先通过hilog日志判断退后台的时间点。

   * 过滤日志关键词：suspend\_msg.\*(bundleName).\*state
     + state 2 表示应用处于前台
     + state 4 表示应用处于后台
2. 通过所有日志查看哪些传感器在退后台后没有关闭。

   * 过滤日志关键词：(bundleName).\*open the sensor|(bundleName).\*close the sensor

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/B9xGp5nbT06clhSYjHU5Qg/zh-cn_image_0000002807782566.png?HW-CC-KV=V1&HW-CC-Date=20261216T091524Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F80D1DE18CBD055CEE35FE4B2EE7F195E520A87C19A0DDFAD8F55B5F40DB194)
3. 如果存在应用退后台后还存在没有关闭的传感器，并且没有长时任务保活，需要进行优化，合理使用资源。

   * 优化建议：在应用退后台后主动调用sensor.off关闭传感器

   ```typescript
   import { UIAbility } from '@kit.AbilityKit';
   import { sensor } from '@kit.SensorServiceKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   export default class EntryAbility extends UIAbility {
       // ...
       onForeground(): void {
         try {
           //In the foreground, listen to the required type of sensor based on the service requirements
           sensor.on(sensor.SensorId.ACCELEROMETER, (data: sensor.AccelerometerResponse) => {
             console.info("Succeeded in obtaining data.x:" + data.x + "y:" + data.y + "z:" + data.z);
           }, {
             interval: 100000000
           });
       } catch (error) {
           let err = error as BusinessError;
           hilog.warn(0x000, 'testTag', `sensor on failed, code=${err.code}, message=${err.message}`);
       }
   }
     onBackground(): void {
       try {
         //The backstage cancels the listening
         sensor.off(sensor.SensorId.ACCELEROMETER);
       } catch (error) {
         let err = error as BusinessError;
         hilog.warn(0x000, 'testTag', `sensor off failed, code=${err.code}, message=${err.message}`);
       }
     }
   }
   ```
