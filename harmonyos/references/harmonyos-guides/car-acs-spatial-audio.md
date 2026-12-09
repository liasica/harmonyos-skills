---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/car-acs-spatial-audio
title: 设置座舱空间音频
breadcrumb: 指南 > 系统 > 硬件 > Car Kit（车服务） > 管理车机音频 > 设置座舱空间音频
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:07+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:ff4c52a3702c4ae1162e6e403cf7d910a9184247a87faa88ae9152accaf1d697
---

## 场景介绍

从API版本26.0.1开始，新增座舱空间音频设置接口，支持设置座舱空间音频效果。

座舱空间音频管理器提供空间音频效果设置能力，为乘客带来沉浸式环绕听感体验。常见使用场景如下：

* 关闭空间音频效果：关闭空间音频处理，恢复为原始音频输出。
* 使用系统空间音效：启用特调的空间音频算法，为乘客提供影院级沉浸式环绕声场体验。
* 使用普通空间声效：启用普通空间音频处理算法，实现基础的空间环绕音效。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/osvtbmE2TSWP2Lo91M1pfg/zh-cn_image_0000002801147598.png?HW-CC-KV=V1&HW-CC-Date=20261209T043807Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC6932E2798CF27F81409CED8D13EF280AAB8B4596F95BCE36B75167569AC5CE)

1. 获取SpatialAudioManager： 调用[getSpatialAudioManager](../harmonyos-references/js-apis-car-service-audio-control.md#autoaudiogetspatialaudiomanager)()获取到SpatialAudioManager对象。
2. 设置座舱空间音频效果： 应用根据需要发起设置座舱空间音频效果的请求。

## 接口说明

座舱空间音频效果管理使用接口如下：

| 接口名 | 描述 |
| --- | --- |
| [getSpatialAudioManager](../harmonyos-references/js-apis-car-service-audio-control.md#autoaudiogetspatialaudiomanager)(): SpatialAudioManager | 获取座舱空间音频管理器实例。 |

**SpatialAudioManager接口：**

| 接口名 | 描述 |
| --- | --- |
| [setSpatialAudioEffect](../harmonyos-references/js-apis-car-service-audio-control.md#setspatialaudioeffect)(effect: [SpatialAudioEffect](../harmonyos-references/js-apis-car-service-audio-control.md#spatialaudioeffect)): Promise<boolean> | 设置座舱空间音频效果。使用Promise异步回调。 |

## 开发步骤

1. 导入相关模块。

   ```typescript
   import { autoAudio } from '@kit.CarKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   ```
2. 设置座舱空间音频效果。

   根据业务需要选择对应的空间音频效果进行设置，接口返回Promise对象，可通过返回值判断设置是否成功。

   ```typescript
   try {
     // 获取SpatialAudioManager实例
     let spatialAudioManager: autoAudio.SpatialAudioManager = autoAudio.getSpatialAudioManager();
     // 设置空间音频效果为系统空间音效
     let result: boolean =
       await spatialAudioManager.setSpatialAudioEffect(autoAudio.SpatialAudioEffect.HUAWEI_SOUND_SPATIAL_EFFECT);
     if (result) {
       hilog.info(0x0000, 'testTag', 'Set spatial audio effect succeeded');
     } else {
       hilog.error(0x0000, 'testTag', 'Set spatial audio effect failed');
     }
     // 关闭空间音频效果
     let noEffectResult: boolean =
       await spatialAudioManager.setSpatialAudioEffect(autoAudio.SpatialAudioEffect.NO_EFFECT);
     hilog.info(0x0000, 'testTag', `Disable spatial effect result: ${noEffectResult}`);
   } catch (e) {
     // 捕获接口调用异常时的错误码并做相应处理
     hilog.error(0x0000, 'testTag', `set spatial audio effect error, error code: ${e}`);
   }
   ```
