---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-control-center
title: 相机控制器(ArkTS)
breadcrumb: 指南 > 媒体 > Camera Kit（相机服务） > 开发相机应用基础能力(ArkTS) > 相机控制器(ArkTS)
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:13+08:00
doc_updated_at: 2026-11-20
content_hash: sha256:2d9a185c689ca9c3dd052d347f9342c41e860b01f95860e7bf8fbd4fcec977d6
---

从API version 20开始，相机框架通过相机控制器，为应用在直播场景提供美颜、虚化等能力。

相机控制器为直播和视频通话场景设计，目前仅支持在前置镜头的录像模式下使用，最高可支持1080P分辨率和30fps帧率。

## 开发步骤

详细的API说明请参考[Camera](../harmonyos-references/arkts-apis-camera.md)。

1. 导入camera接口，接口中提供了相机相关的属性和方法，导入方法如下。

   ```ts
   import { camera } from '@kit.CameraKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   ```
2. 通过[isControlCenterSupported](../harmonyos-references/arkts-apis-camera-controlcenterquery.md#iscontrolcentersupported20)接口，查询当前设备及当前场景是否支持相机控制器。

   ```typescript
   isControlCenterSupported(videoSession: camera.VideoSession): boolean {
     let isSupported: boolean = videoSession.isControlCenterSupported();
     return isSupported;
   }
   ```
3. 通过[getSupportedEffectTypes](../harmonyos-references/arkts-apis-camera-controlcenterquery.md#getsupportedeffecttypes20)接口，查询当前设备及当前场景下，相机控制器支持的效果类型。

   ```typescript
   getSupportedEffectTypes(videoSession: camera.VideoSession): camera.ControlCenterEffectType[] {
     let effectTypes: camera.ControlCenterEffectType[] = [];
     effectTypes = videoSession.getSupportedEffectTypes();
     return effectTypes;
   }
   ```
4. 若设备及场景支持相机控制器，使用[enableControlCenter](../harmonyos-references/arkts-apis-camera-controlcenter.md#enablecontrolcenter20)接口可启用或关闭控制器。

   ```typescript
   enableControlCenter(videoSession: camera.VideoSession, enable: boolean): void {
     let isSupported: boolean = videoSession.isControlCenterSupported();
     if (isSupported) {
       videoSession.enableControlCenter(enable);
     }
   }
   ```
5. 使能相机控制器后，可以在状态栏看到新增的视频效果图标。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/Xo8Am9JHTm6diOCcFGmXFw/zh-cn_image_0000002798152266.png?HW-CC-KV=V1&HW-CC-Date=20261201T092012Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA0FACC486D7CE4C12903915CFF634B6C520ECE68D37CF1BA372A7C36600EC73)
6. 点击视频效果图标，在弹出的二级页面中，用户可调节控制器支持的效果，如图所示为美颜和背景虚化。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/jgQwaxO_Q6aLPt_WHr3usQ/zh-cn_image_0000002797992338.png?HW-CC-KV=V1&HW-CC-Date=20261201T092012Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE65899C1F85E8F81C56A678B7016751DC87940C79222E8ACBB5D918F778C4D4)

## 状态监听

使用相机控制器的过程中，应用可以监听控制器效果的使能状态。

通过注册[controlCenterEffectStatusChange](../harmonyos-references/arkts-apis-camera-videosession.md#oncontrolcentereffectstatuschange20)的回调函数获取控制器中各效果的使能状态。

当控制器中某效果使能状态发生变化时，callback返回[ControlCenterStatusInfo](../harmonyos-references/arkts-apis-camera-i.md#controlcenterstatusinfo20)参数。

```typescript
controlCenterEffectStatusChangeCallback(err: BusinessError, status: camera.ControlCenterStatusInfo): void {
  if (err !== undefined && err.code !== 0) {
    console.error(`Callback Error, errorCode: ${err.code}`);
    return;
  }
  console.info(`controlCenterEffectStatusChange: ${status}`);
}

registerControlCenterEffectStatusChangeCallback(videoSession: camera.VideoSession): void {
  videoSession.on('controlCenterEffectStatusChange', this.controlCenterEffectStatusChangeCallback);
}
```
