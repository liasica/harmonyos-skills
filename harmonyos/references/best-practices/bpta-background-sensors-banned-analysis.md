---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-background-sensors-banned-analysis
title: 应用退后台禁止使用传感器问题分析
breadcrumb: 最佳实践 > 功耗 > 应用功耗分析 > 应用退后台禁止使用传感器问题分析
category: best-practices
scraped_at: 2026-12-29T10:56:55+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:795b348aada6d3985e6b17ad3de823d8a137a7c30a3d2e331f9c9b701fcf4806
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/yWSqpUJSRF-_qHsP6HTHog/en-us_image_0000003600201670.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=747F9D659822B3B62E81DA80E029C649127A6A64AB064C16663E1A074D32D565)

   * 方法二：本地使用命令行控制台实时过滤日志：hdc shell hilog | grep -i "(bundleName).\*open the sensor|(bundleName).\*close the sensor"

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/Js6JMsHhT0CrD4Axt5ZKxg/en-us_image_0000003600082182.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A03263F468701E357F43F864BD54DE0DDD927E1B8179E055617DD8C184A5243)
3. 判断应用在后台是否存在长时任务

   * 过滤关键词：suspend\_manager.\*(bundleName)

     + 应用后台不存在长时任务

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/Tx53jQm8Sg67nGjApbDG3g/en-us_image_0000003600142129.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEF92B044D5ED4B44F035327EE15ECDFA2E1A1BB68545DE025075D618ECE75A9)

     + 应用后台存在长时任务

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/R4dWdwcJT6KcObhRqBNsjg/en-us_image_0000003600201671.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=52181077694507504E1D36E60978FA38AF996ECCF41A60EEF22CCD279A6973C5)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/oazpBJ19RIuR5mdwMHbtDA/en-us_image_0000003600082183.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1C17400FB8250515E17B120B0645E8C90B2420C5461B562ED019FA953709CE8)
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
