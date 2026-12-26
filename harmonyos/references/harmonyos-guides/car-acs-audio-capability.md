---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/car-acs-audio-capability
title: 查询硬件音频能力
breadcrumb: 指南 > 系统 > 硬件 > Car Kit（车服务） > 管理车机音频 > 查询硬件音频能力
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:23+08:00
doc_updated_at: 2026-12-24
content_hash: sha256:2f50894b19345b896c156c5c1d10acdb20bd1f3e7bcb7a00f061a3476637034c
---

## 场景介绍

从API版本26.0.1开始，新增音频能力查询接口，支持查询车机支持的音频能力。

不同车型的硬件配置存在差异，部分音频功能（如AudioVivid、多声道播放等）依赖特定硬件支持。建议先查询当前设备支持的音频能力，确认功能可用后再进行相关接口调用，避免因硬件不支持导致接口调用失败或用户体验异常。

常见使用场景包括：

* 可用性判断：应用在调用某项音频能力前，先查询对应能力是否支持，从而决定是否展示入口。
* 差异化体验适配：根据查询到的音频能力配置值（如功放分类、多声道支持声道数等），为用户提供差异化的音频体验。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/dD2B6dKwRRiOrwvTExN-iA/zh-cn_image_0000002843858221.png?HW-CC-KV=V1&HW-CC-Date=20261226T232823Z&HW-CC-Expire=31536000000&HW-CC-Sign=59C18CCC382DC0611FF0434E18AFFFE251EE5E40795F263522291D79B2A45113)

查询音频能力：应用调用[queryAudioAbilities](../harmonyos-references/js-apis-car-service-audio-control.md#autoaudioqueryaudioabilities)()接口查询当前车机支持的音频能力。

## 约束与限制

### 权限限制

需要申请权限[ohos.permission.ACCESS\_CAR\_AUDIO](permissions-for-all.md#ohospermissionaccess_car_audio)。

## 接口说明

详细接口说明可参考[接口文档](../harmonyos-references/js-apis-car-service-audio-control.md)。

| 接口名 | 描述 |
| --- | --- |
| [queryAudioAbilities](../harmonyos-references/js-apis-car-service-audio-control.md#autoaudioqueryaudioabilities)(): Promise<Record<string, string>> | 查询当前车机支持的音频能力，返回能力键值对。使用Promise异步回调。 |

## 开发步骤

1. 导入相关模块。

   ```typescript
   import { autoAudio } from '@kit.CarKit';
   ```
2. 查询音频能力。

   调用[queryAudioAbilities](../harmonyos-references/js-apis-car-service-audio-control.md#autoaudioqueryaudioabilities)()接口查询当前车机支持的音频能力，接口返回Promise对象，可通过await获取能力键值对。

   后续可根据能力值进行业务适配，例如，当查询到AUDIO\_VIVID\_SUPPORT能力值为"1"时，可启用AudioVivid相关功能；当查询到MULTI\_CHANNEL\_SUPPORT能力值不为"0"时，可根据支持的声道数提供差异化播放体验。各能力Key的详细说明请参见[queryAudioAbilities](../harmonyos-references/js-apis-car-service-audio-control.md#autoaudioqueryaudioabilities)()返回值中的能力Key说明表。

   ```typescript
   try {
     let abilities: Record<string, string> = await autoAudio.queryAudioAbilities();

     // 示例：查询是否支持AudioVivid
     let audioVivid = abilities.AUDIO_VIVID_SUPPORT;
     if (audioVivid === '1') {
       hilog.info(0x0000, 'testTag', 'AudioVivid is supported!');
     } else {
       hilog.error(0x0000, 'testTag', 'AudioVivid is NOT supported');
     }

     // 示例：查询功放分类
     let amplifierClass = abilities.AMPLIFIER_CLASS;
     if (amplifierClass == "0") {
       hilog.info(0x0000, 'testTag', 'Amplifier class: HUAWEI');
     } else if (amplifierClass == "1") {
       hilog.info(0x0000, 'testTag', 'Amplifier class: ThirdParty');
     } else {
       hilog.error(0x0000, 'testTag', 'Amplifier class: NOT SET');
     }

     // 示例：查询多声道支持声道数
     let multiChannel = abilities.MULTI_CHANNEL_SUPPORT;
     if (multiChannel && multiChannel !== '0') {
       hilog.info(0x0000, 'testTag', `MultiAudioChannel is supported: [${multiChannel}]`);
     } else {
       hilog.error(0x0000, 'testTag', 'MultiAudioChannel is NOT supported!');
     }
   } catch (e) {
     // 捕获接口调用异常时的错误码并做相应处理
     hilog.error(0x0000, 'testTag', `queryAudioAbilities error, error code: ${e}`);
   }
   ```
