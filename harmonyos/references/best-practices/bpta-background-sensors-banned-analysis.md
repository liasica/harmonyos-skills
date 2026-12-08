---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-background-sensors-banned-analysis
title: 应用退后台禁止使用传感器问题分析
breadcrumb: 最佳实践 > 功耗 > 应用功耗分析 > 应用退后台禁止使用传感器问题分析
category: best-practices
scraped_at: 2026-12-08T14:48:49+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:d17ea5536a07b3f815c8aa73811533e157fa98dd8d7b9728420ba6c1e2f23e67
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/BI4f-nwSSKCFhF8flmegHQ/zh-cn_image_0000002829302131.png?HW-CC-KV=V1&HW-CC-Date=20261208T064849Z&HW-CC-Expire=31536000000&HW-CC-Sign=B603BBE9E4CB1AB873E7FF04EBD9563F2A927615CD68FDD9A69B734B420BAA55)

   * 方法二：本地使用命令行控制台实时过滤日志：hdc shell hilog | grep -i "(bundleName).\*open the sensor|(bundleName).\*close the sensor"

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/Ps6fvGQZSKC-3qpFbZf0vw/zh-cn_image_0000002800942258.png?HW-CC-KV=V1&HW-CC-Date=20261208T064849Z&HW-CC-Expire=31536000000&HW-CC-Sign=45B77903FB287A87919F1E18E04CE82BA363E62BFCA70ACC7B0D834B4185E392)
3. 判断应用在后台是否存在长时任务

   * 过滤关键词：suspend\_manager.\*(bundleName)

     + 应用后台不存在长时任务

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/KPUWn_XHQ9SowHDdWUPBdA/zh-cn_image_0000002800782330.png?HW-CC-KV=V1&HW-CC-Date=20261208T064849Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F32843333C3EA86BDA8929F7B7D8C77F49151FFDF53D1205C79D302EFAC9CF7)

     + 应用后台存在长时任务

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/giKLNLz4To2LFE-OMvIzcw/zh-cn_image_0000002829342189.png?HW-CC-KV=V1&HW-CC-Date=20261208T064849Z&HW-CC-Expire=31536000000&HW-CC-Sign=09AD9A863FFF2BB7D9076D614188600C9A3B32C5A9224344EABE9A2FD09B9691)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/Sb1FEEfvQPeVMOzN-B3RGw/zh-cn_image_0000002829302133.png?HW-CC-KV=V1&HW-CC-Date=20261208T064849Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C7C0DEF0951D9B6BE336201287786E710C6AD7AA694F3EEE903B92B01BD580C)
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
