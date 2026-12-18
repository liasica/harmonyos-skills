---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-static-scenarios
title: 静态场景低功耗规则
breadcrumb: 最佳实践 > 功耗 > 应用功耗优化 > 前台任务低功耗 > 前台资源合理使用 > 静态场景低功耗规则
category: best-practices
scraped_at: 2026-12-19T07:35:35+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:0ea5207dbf948bf0153ac6c6e57ebbeac269c4b356b6cbd5dc7b4cc2928dee7a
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/Le9fMcKqShOGDOoxgBr7-Q/zh-cn_image_0000002838552701.png?HW-CC-KV=V1&HW-CC-Date=20261218T233535Z&HW-CC-Expire=31536000000&HW-CC-Sign=D38945116A39134E93CE7FB163DC31C3B6C0B7A2D8AA094C5BEC76D1179454F1 "单击放大")
* 应用静置界面时，应用以120 fps响应vsync事件但无实际显示，导致应用进程和RS负载较高。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/ZupyGOomRFmZGuAgRJGICw/zh-cn_image_0000002810552786.png?HW-CC-KV=V1&HW-CC-Date=20261218T233535Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D6693E29A3DAE60C17FE299A7AF68C0ED02796B21296DDAF3777E51C3536B44 "单击放大")

## 调测验证

* 查看日志：在控制台输入top指令，可直接获取进程负载。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/1sr53PExS7mjYSYLaHM9xw/zh-cn_image_0000002810392768.png?HW-CC-KV=V1&HW-CC-Date=20261218T233535Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC20775DB5542B7FD1C7CE2AD4ECFC9D3DBC6ACC45227EA7B395B6A6168D59FC "单击放大")
* 抓取trace：通过trace中的进程耗时和绝对耗时，计算进程负载。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/-Rojx4RTTqKm_KfLhBLFrQ/zh-cn_image_0000002838672713.png?HW-CC-KV=V1&HW-CC-Date=20261218T233535Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5BD244F14F47252AEE9943391787BDF2BF8D9161DE191CFC0AB8913774E5401 "单击放大")
