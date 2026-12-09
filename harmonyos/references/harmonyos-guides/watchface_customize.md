---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/watchface_customize
title: 自定义表盘的样式和功能
breadcrumb: 指南 > 系统 > 硬件 > Wear Engine Kit（穿戴服务） > 穿戴侧应用开发 > 自定义表盘的样式和功能
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:09+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:8037c7181d2d8eaf3a61876994469d91999140dd936363e86f86ec26a51ba5aa
---

## 功能介绍

穿戴表盘上的各功能是通过控件容器机制以组件/卡片形式呈现，包括1x1卡片和2x2卡片两种。1x1卡片承载系统内置功能组件（如步数、心率、血氧等），2x2卡片既可承载系统功能组件，也可将三方应用的2x2卡片设为默认显示项。

当前穿戴表盘的名称种类有很多种，诸如数字萌宠，万象模块，萌宠模块，万能模块等。

从API版本26.0.1开始，支持开发者自定义萌宠模块表盘的表盘样式和卡片展示的信息，具体包括：

* 自定义表盘样式：调整表盘整体的[视觉风格](../content/style-customize-pro-0000001583807170.md#section114711230181)（如元气样式等），以匹配不同设计需求。
* 自定义卡片展示信息：定义2x2卡片（即[表盘容器](../content/gtwatch-diy-pro-0000001633566549.md#section114711230181)）中呈现的信息内容。
* 添加到表盘列表：将自定义完成的表盘添加到设备的表盘列表中。

自定义表盘添加到表盘列表后，用户可在表盘列表中查看并切换不同的表盘。切换至该表盘时，2x2卡片会展示开发者所配置的信息，用户可通过卡片便捷查看相关信息，或快速进入对应应用，无需逐级查找。

下图展示的是元气样式下的萌宠模块表盘。其中，卡片中展示的 “Hello World” 即为该2x2卡片当前所配置的展示信息，开发者可参照此示例理解卡片信息与表盘样式的呈现效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/QqA5xBDSR4GkDCwc5xpaCw/zh-cn_image_0000002801307566.png?HW-CC-KV=V1&HW-CC-Date=20261209T043809Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D11A7C04F76A52E9A8CDD49137FC526D69C9AEF3843C5950B9DFD8CF79F3037)

## 实现原理

应用调用相关接口后，通过跨进程访问穿戴设备的大桌面服务。大桌面服务根据传入的表盘配置完成表盘创建、卡片绑定和预览图渲染，最终将表盘添加到穿戴设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/T_Y7Bm1DTCW1bf_wAS-Uaw/zh-cn_image_0000002801147618.png?HW-CC-KV=V1&HW-CC-Date=20261209T043809Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEDB4F1068CF66DEDAD5F8F16F31209461DC62F48D878D7F0D990553D0DD7F18)

1. 检查当前设备是否支持表盘能力。
2. 构造表盘配置，按需绑定应用的2x2卡片。
3. 生成预览图并添加表盘。

## 约束与限制

* 该功能仅支持在Wearble设备使用。
* 仅支持自定义萌宠模块表盘的样式和功能。

## 接口说明

表盘能力的关键接口如下表所示，具体API说明请参见[watchFace API参考](../harmonyos-references/watchface_api.md)。

| 接口名 | 描述 |
| --- | --- |
| isWatchFaceSupport(): Promise<boolean> | 检查当前设备是否支持穿戴表盘相关接口。 |
| getWatchFaceManager(context: common.UIAbilityContext): WatchFaceManager | 获取WatchFaceManager实例。 |
| addWatchFace(config: WatchFaceConfigUnion): Promise<void> | 将表盘添加到穿戴设备。 |
| generatePreviews(configs: WatchFaceConfigUnion[]): Promise<image.PixelMap[]> | 根据表盘配置数组生成预览图。 |

## 开发步骤

1. 新建一张2X2的ArkTS卡片，具体请参考[创建ArkTS卡片](../doccenter-capabilities/arkts-ui-widget-creation.md#方式二独立包方式创建卡片)。
2. 导入相关模块。

   ```typescript
   import { watchFace } from '@kit.WearEngine';
   import { image } from '@kit.ImageKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   ```
3. 检查当前设备是否支持设置自定义表盘能力。

   ```typescript
   watchFace.isWatchFaceSupport().then((isSupport: boolean) => {
     if (!isSupport) {
       console.error('Current device does not support watch face capability.');
       return;
     }
     console.info('Current device supports watch face capability.');
   }).catch((error: BusinessError) => {
     console.error(`Failed to check watch face support. Code is ${error.code}, message is ${error.message}.`);
   })
   ```
4. 获取WatchFaceManager实例。

   ```typescript
   let watchFaceManager: watchFace.WatchFaceManager =
     watchFace.getWatchFaceManager(this.getUIContext().getHostContext());
   ```
5. 构造表盘配置（由表盘样式和控件容器配置组成），按需绑定2x2卡片。

   若需将自定义的2x2卡片设置为默认选项，则需要在2x2卡片中通过[defaultForm](../doccenter-references/api/watchface_api.md#containerconfig2x2)指定卡片信息。

   ```typescript
   // 构造应用卡片信息
   let formInfo: watchFace.FormInfo = {
     moduleName: 'entry',
     abilityName: 'EntryAbility',
     name: 'cute_pet_form'
   };

   // 构造元气样式的表盘配置，并在2x2控件容器中绑定应用卡片
   let config: watchFace.WatchFaceConfigUnion = {
     defaultStyle: watchFace.Style.VIBRANT,
     containers: {
       [watchFace.Position.BOTTOM_LEFT]: {
         defaultForm: formInfo
       }
     },
     isCurrentAppFormsOnly: true
   };
   ```
6. 生成表盘预览图。

   ```typescript
   watchFaceManager.generatePreviews([config]).then((previews: image.PixelMap[]) => {
     console.info(`Succeeded in generating previews, number is ${previews.length}.`);
     previews.forEach((preview: image.PixelMap) => {
       // 展示预览图
       // ...

       // 使用完毕后释放PixelMap资源，避免内存泄漏
       preview.release();
     })
   }).catch((error: BusinessError) => {
     console.error(`Failed to generate previews. Code is ${error.code}, message is ${error.message}.`);
   })
   ```
7. 将自定义表盘添加到表盘列表。

   ```typescript
   watchFaceManager.addWatchFace(config).then(() => {
     console.info('Succeeded in adding watch face.');
   }).catch((error: BusinessError) => {
     console.error(`Failed to add watch face. Code is ${error.code}, message is ${error.message}.`);
   })
   ```
8. 调测验证。

   添加完成后，打开穿戴设备表盘，确认是否已生成对应的自定义表盘，并验证自定义表盘能否正常切换和显示内容。若自定义的表盘功能未在表盘指定的卡片中显示，请参考[常见问题](watchface_customize_faq.md)。
