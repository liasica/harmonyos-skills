---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-static-scenarios
title: 静态场景低功耗规则
breadcrumb: 最佳实践 > 功耗 > 应用功耗优化 > 前台任务低功耗 > 前台资源合理使用 > 静态场景低功耗规则
category: best-practices
scraped_at: 2026-12-29T10:56:55+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:e607cca5c30fc3b711d89a82dfd659c3c91634f9f6fda73b899c3f2fe76fee92
---

## 规则

在界面完全静止且无音频输出、资源下载的场景下，三方应用应停止频繁请求显示和sensor等无关资源，不随vsync信号每帧周期性运行，不持续请求sensor等资源。三方应用进程的CPU负载率应低于10%（单核负载）。

## 开发步骤

静置场景下，三方应用进程不会随着vsync信号每帧周期性运行。以下“案例分析”对此进行详细说明。

在静置场景下，未使用的资源应及时释放。以sensor为例：

1. 按需使用sensor资源，并按需注册SensorId。

   注册监听，通过on()接口实现对传感器的持续监听。设置传感器上报周期interval为200000000纳秒（最小采样周期为5000000纳秒，最大采样周期为200000000纳秒）。

   ```typescript
   import { sensor } from '@kit.SensorServiceKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';

   sensor.on(sensor.SensorId.ACCELEROMETER, (data: sensor.AccelerometerResponse) => {
    hilog.info(0x0000, 'Sample', 'Succeeded in obtaining data. x: ' + data.x + ' y: ' + data.y + ' z: ' + data.z);
   }, { interval: 200000000 });
   ```
2. 在sensor频次需求较低的场景中，根据需要调整sensor.on()的interval属性，以改变上报频次。

   ```typescript
   sensor.on(sensor.SensorId.ACCELEROMETER, (data: sensor.AccelerometerResponse) => {
    hilog.info(0x0000, 'Sample', 'Succeeded in obtaining data. x: ' + data.x + ' y: ' + data.y + ' z: ' + data.z);
   }, { interval: 200000000 });
   ```
3. 不使用sensor资源时，使用以下接口进行解注册。

   ```typescript
   sensor.off(sensor.SensorId.ACCELEROMETER);
   ```

## 案例分析

* 开机后，桌面静置。连接Wi-Fi后，lottie动效异常，导致UI和RS空跑。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/LMkw5hKkTrCslJ8EPihDDw/en-us_image_0000003600082195.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EDD7AB33A5D2CD22191A5690030F91BD2F0309A913CAF37C21B71CD95764062)
* 应用静置界面时，应用以120 fps响应vsync事件但无实际显示，导致应用进程和RS负载较高。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/Y_pANVW2Q9y-bH480woz8g/en-us_image_0000003600142142.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=162428445C78EA35D37BCD3334BB00146FAE75D3A6F1E78D67BDBB5DC95CFD27)

## 调测验证

* 查看日志：在控制台输入top指令，可直接获取进程负载。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/0mywr0E2TaaKyv2cXcnHTw/en-us_image_0000003600201684.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AEF90B79F7E84EBB6B6A4F667C2D9817A16F88AA58964E634CBC989EFA778FF)
* 抓取trace：通过trace中的进程耗时和绝对耗时，计算进程负载。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/W3KB2XNZTh-bJkf5JgXnIg/en-us_image_0000003600082196.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C011B301F65AF9738206916FDA343BFEACD62FD3A4D9D6DBCE56DE5FB8B21E6)
