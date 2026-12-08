---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-pixelmap-image-editing
title: 基于PixelMap实现图片编辑
breadcrumb: 最佳实践 > 行业场景解决方案 > 拍摄美化 > 基于PixelMap实现图片编辑
category: best-practices
scraped_at: 2026-12-08T14:48:47+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:3ff22dc8dae36e231ad4e1e6f538c2be89b9c31ed4e39ecb24d94a65027e79c2
---

## 概述

在移动应用开发中，图片编辑功能是用户日常使用的高频场景，例如：相册的图片编辑、社交媒体中对图片的滤镜美化等。

PixelMap（参考[Interface（PixelMap）](../harmonyos-references/arkts-apis-image-pixelmap.md)）是HarmonyOS中用于表示图像像素数据的核心类。它提供了一种无压缩的位图格式，允许开发者直接读取、写入像素数据，并获取图像信息，是进行图像处理、变换和绘制的基础。本文主要介绍如何使用PixelMap对图片进行编辑处理，如获取图片信息、裁剪、缩放、偏移、旋转、翻转、设置透明度、读写像素数据等。

相关功能场景描述及关键技术点如下表所示：

1. 图片基础编辑功能。

   | 功能描述 | **场景描述** | **关键技术点** |
   | --- | --- | --- |
   | [图片信息展示](bpta-pixelmap-image-editing.md#section1729293110516) | 查看图片元数据，包括图片尺寸、像素格式、HDR属性等信息，帮助用户在编辑图片前了解图片基础属性。 | 通过[getImageInfo()](../harmonyos-references/arkts-apis-image-imagesource.md#getimageinfo-1)获取图片元数据。 |
   | [图片按比例裁剪](bpta-pixelmap-image-editing.md#section13500103313513) | 按比例裁剪图片，适配不同平台要求，例如：头像（1:1）、广告（4:3）、视频封面（16:9）。 | 计算图片裁剪宽高比，通过PixelMap.[crop()](../harmonyos-references/arkts-apis-image-pixelmap.md#crop9-1)裁剪。 |
   | [图片平移](bpta-pixelmap-image-editing.md#section113871741115120) | 沿水平/垂直方向调整图片位置，用于构图微调。 | 计算图片横纵方向偏移量，通过PixelMap.[translate()](../harmonyos-references/arkts-apis-image-pixelmap.md#translate9-1)执行图片在横纵方向上进行平移。 |
   | [图片旋转](bpta-pixelmap-image-editing.md#section990884915118) | 图片逆时针旋转，修正拍摄角度偏差，适配不同显示方向。 | 计算图片旋转角度，调用PixelMap.[rotate()](../harmonyos-references/arkts-apis-image-pixelmap.md#rotate9-1)对图片进行旋转。 |
   | [图片镜像翻转](bpta-pixelmap-image-editing.md#section142018561516) | 图片水平翻转，创建对称效果，用于创意设计、制作倒影效果。 | 通过变量控制翻转方向，调用PixelMap.[flipSync()](../harmonyos-references/arkts-apis-image-pixelmap.md#flipsync12)翻转图片。 |
   | [图片等比缩放](bpta-pixelmap-image-editing.md#section15900114135212) | 图片按照80%~120%范围进行缩放，适配不同设备屏幕尺寸。 | 等比缩放比例计算，通过PixelMap.[scale()](../harmonyos-references/arkts-apis-image-pixelmap.md#scale9-1)执行图片缩放。 |
2. 图片调节功能。

   | 功能描述 | **场景描述** | **关键技术点** |
   | --- | --- | --- |
   | [图片亮度调节](bpta-pixelmap-image-editing.md#section3308181519522) | 通过滑块调节图片整体明暗程度，适用于光线不足或过强的图片。 | 像素级RGB数据处理，通过线性缩放算法RGB\_new = RGB \* factor，结合Worker线程（参考[Worker简介](../doccenter-capabilities/worker-introduction.md)）异步处理避免卡顿。 |
   | [图片透明度调节](bpta-pixelmap-image-editing.md#section18203523145211) | 通过滑块调节图片透明度，创建半透明叠加效果，用于UI遮罩或背景虚化。 | 通过PixelMap.[opacity()](../harmonyos-references/arkts-apis-image-pixelmap.md#opacity9-1)接口，直接修改Alpha通道。 |
   | [图片饱和度调节](bpta-pixelmap-image-editing.md#section8695327165213) | 通过滑块调节图片饱和度，增强或降低色彩鲜艳程度，实现图片艺术风格调整。 | 像素级RGB数据处理，通过亮度公式结合饱和度算法，并结合Worker线程异步处理。 |
   | 图片滤镜添加（参考[图片黑白滤镜](bpta-pixelmap-image-editing.md#section2124103385214)） | 为图片添加预置滤镜效果，用于图片艺术创作、风格化处理。 | 通过[effectKit.createEffect()](../harmonyos-references/js-apis-effectkit.md#effectkitcreateeffect)创建filter图像效果对象，并结合对应接口实现滤镜效果添加。 |

## 图片信息展示

### 场景描述

获取图片信息展示在页面中。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/eY87tdUZSayp_v7GBENK4w/zh-cn_image_0000002800526554.png?HW-CC-KV=V1&HW-CC-Date=20261208T064846Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F0C6C8A27ADA4B9C2D365CFC04C5899A5455FEE013A1862BFD31A97203E02B8 "单击放大")

### 实现原理

通过ImageSource的[getImageInfo()](../harmonyos-references/arkts-apis-image-imagesource.md#getimageinfo-1)方法获取图片大小、像素格式、色彩空间、透明度、图片格式、是否为HDR等信息，并结合基础组件将图片信息展示在页面中。

### 开发步骤

1. 通过[image.createImageSource()](../harmonyos-references/arkts-apis-image-f.md#imagecreateimagesource)创建ImageSource实例，并调用[getImageInfo()](../harmonyos-references/arkts-apis-image-imagesource.md#getimageinfo-1)方法获取图片信息。

   ```typescript
   this.imageSource = await createImageSourceFromResource(this.getUIContext());
   // ...
   this.imageSource.getImageInfo((err, imageInfo) => {
     if (err) {
       Logger.error(`Failed to get image info: code = ${err?.code}, message = ${err?.message}`);
       return;
     }
     Object.keys(imageInfo).forEach((key) => {
       if (key === 'size') {
         Object.keys(imageInfo[key]).forEach((chlKey) => {
           this.imageInfoArr.push({
             label: chlKey,
             value: imageInfo[key][chlKey]
           });
         });
       } else {
         this.imageInfoArr.push({
           label: key,
           value: imageInfo[key]
         })
       }
     });
   });
   ```
2. 展示图片信息。

   ```typescript
   List() {
     ForEach(this.imageInfoArr, (item: ImageInfoItem) => {
       ListItem() {
         Row() {
           Text(item.label)
             // ...
           Text(item.value + '')
             // ...
         }
         .width('100%')
         .height('100%')
         .justifyContent(FlexAlign.SpaceBetween)
         .padding({ left: 12, right: 12 })
       }
       .width('100%')
       .height(48)
     }, (item: ImageInfoItem) => item.label)
   }
   .divider({
     strokeWidth: 0.5,
     color: 'rgba(0,0,0,0.2)',
     startMargin: 12,
     endMargin: 12
   })
   // ...
   ```

## 图片按比例裁剪

### 场景描述

在编辑图片时，将图片按照1:1、4:3或16:9进行裁剪。实现效果如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/pSfNweXfQq20lUmg0BaFHg/zh-cn_image_0000002800526556.gif?HW-CC-KV=V1&HW-CC-Date=20261208T064846Z&HW-CC-Expire=31536000000&HW-CC-Sign=88B0EB052C7AFF449FA896F4F7DCC7ADF56802E636D9DFA435FA4E7C069F3DD0 "单击放大")

### 实现原理

通过[crop()](../harmonyos-references/arkts-apis-image-pixelmap.md#crop9-1)方法，根据输入的尺寸对图片进行裁剪。

**说明** 

图片裁剪尺寸取值范围不能超过图片的宽高。

### 开发步骤

1. 自定义square()方法，按照1:1进行裁剪：
   * width < height（竖图）：裁剪宽高均为图片原始宽度；x = 0，y垂直居中。
   * width >= height（横图/正方形图片）：裁剪宽高均为图片原始高度；x水平居中，y = 0。

   ```typescript
   /**
    * Crop image to 1:1 square ratio. The crop region is centered.
    *
    * @param pixelMap - The image to crop.
    * @param width - Original image width.
    * @param height - Original image height.
    */
   export async function square(pixelMap: PixelMap, width: number, height: number) {
     try {
       if (width < height) {
         await pixelMap.crop({
           size: {
             width: width,
             height: width
           },
           x: 0,
           y: Math.round((height - width) / CommonConstants.AVERAGE_WEIGHT_WIDTH)
         });
       } else {
         await pixelMap.crop({
           size: {
             width: height,
             height: height
           },
           x: Math.round((width - height) / CommonConstants.AVERAGE_WEIGHT_WIDTH),
           y: 0
         });
       }
     } catch (err) {
       let error = err as BusinessError;
       Logger.error(TAG, `square crop failed: ${error.code}, ${error.message}`);
     }
   }
   ```
2. 自定义banner()方法，按照4:3进行裁剪：
   1. width <= height（竖图）：裁剪宽度 = 图片宽度；裁剪高度 = width \* 3/4；x = 0，y垂直居中。
   2. width > height，且width \* 3/4 >= height（横图但高度较小）：裁剪高度 = 图片高度；裁剪宽度 = height / (3/4)；y = 0，x水平居中。
   3. width > height，但width \* 3/4 < height（横图但高度偏大）：同情况a，以图片宽度为基准进行裁剪。
   4. 调用cropCommon()方法，执行pixelMap.crop()完成图片裁剪。

   ```typescript
   export async function cropCommon(pixelMap: PixelMap, cropWidth: number, cropHeight: number, cropPosition: RegionItem) {
     try {
       await pixelMap.crop({
         size: {
           width: cropWidth,
           height: cropHeight
         },
         x: cropPosition.x,
         y: cropPosition.y
       });
     } catch (err) {
       let error = err as BusinessError;
       Logger.error(TAG, `cropCommon failed: ${error.code}, ${error.message}`);
     }
   }
   ```

   ```typescript
   /**
    * Crop image to 4:3 ratio. The crop region is centered.
    *
    * @param pixelMap - The image to crop.
    * @param width - Original image width.
    * @param height - Original image height.
    */
   export async function banner(pixelMap: PixelMap, width: number, height: number) {
     if (width <= height) {
       const cropWidth = width;
       const cropHeight = Math.floor(width * CommonConstants.CROP_RATE_4_3);
       const cropPosition = new RegionItem(0, Math.floor((height - cropHeight) / CommonConstants.AVERAGE_WEIGHT_WIDTH));
       await cropCommon(pixelMap, cropWidth, cropHeight, cropPosition);
       return;
     }
     if (width * CommonConstants.CROP_RATE_4_3 >= height) {
       const cropWidth = Math.floor(height / CommonConstants.CROP_RATE_4_3);
       const cropHeight = height;
       const cropPosition = new RegionItem(Math.floor((width - cropWidth) / CommonConstants.AVERAGE_WEIGHT_WIDTH), 0);
       await cropCommon(pixelMap, cropWidth, cropHeight, cropPosition);
       return;
     }

     const cropWidth = width;
     const cropHeight = Math.floor(width * CommonConstants.CROP_RATE_4_3);
     const cropPosition = new RegionItem(0, Math.floor((height - cropHeight) / CommonConstants.AVERAGE_WEIGHT_WIDTH));
     await cropCommon(pixelMap, cropWidth, cropHeight, cropPosition);
   }
   ```
3. 自定义rectangle()方法，按照16:9进行裁剪，实现方式同4:3。

   ```typescript
   /**
    * Crop image to 16:9 ratio. The crop region is centered.
    *
    * @param pixelMap - The image to crop.
    * @param width - Original image width.
    * @param height - Original image height.
    */
   export async function rectangle(pixelMap: PixelMap, width: number, height: number) {
     if (width <= height) {
       const cropWidth = width;
       const cropHeight = Math.floor(width * (CommonConstants.CROP_RATE_9_16));
       const cropPosition = new RegionItem(0, Math.floor((height - cropHeight) / CommonConstants.AVERAGE_WEIGHT_WIDTH));
       await cropCommon(pixelMap, cropWidth, cropHeight, cropPosition);
       return;
     }
     if (width * (CommonConstants.CROP_RATE_9_16) >= height) {
       const cropWidth = Math.floor(height / (CommonConstants.CROP_RATE_9_16));
       const cropHeight = height;
       const cropPosition = new RegionItem(Math.floor((width - cropWidth) / CommonConstants.AVERAGE_WEIGHT_WIDTH), 0);
       await cropCommon(pixelMap, cropWidth, cropHeight, cropPosition);
       return;
     }

     const cropWidth = width;
     const cropHeight = Math.floor(width * (CommonConstants.CROP_RATE_9_16));
     const cropPosition = new RegionItem(0, Math.floor((height - cropHeight) / CommonConstants.AVERAGE_WEIGHT_WIDTH));
     await cropCommon(pixelMap, cropWidth, cropHeight, cropPosition);
   }
   ```

## 图片平移

### 场景描述

通过滑动Slider，在横向/纵向调节图片位置。实现效果如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/ZCV2YcbNSFGlk2wx-Nu3xg/zh-cn_image_0000002829206367.gif?HW-CC-KV=V1&HW-CC-Date=20261208T064846Z&HW-CC-Expire=31536000000&HW-CC-Sign=E368BA3041EF3FEF13DCE2AEC50A1B42C6FE69B14AE40F61E7B184F65113A38A "单击放大")

### 实现原理

通过[translate()](../harmonyos-references/arkts-apis-image-pixelmap.md#translate9-1)方法，根据输入的坐标对图片进行位置变换。

### 开发步骤

1. 在Slider的onChange()事件中，传入Slider进度值及状态。

   ```typescript
   TabContent() {
     TranslateView({
       onTranslateChange: (value: number, mode: SliderChangeMode) => {
         this.editController?.handleTranslateChange(value, mode);
       }
     })
   }
   ```

   ```typescript
   Slider({
     value: this.editState.currentTranslateData[this.editState.currentTranslateMode],
     step: 1,
     min: 0,
     max: 1000,
     // ...
   })
     // ...
     .onChange((value: number, mode: SliderChangeMode) => {
       if (this.onTranslateChange !== undefined) {
         this.onTranslateChange(value > 1000 ? 1000 : value, mode);
       }
     })
   ```
2. 在滑动结束时且值有变化时，计算偏移量moveValue，并更新状态。再根据平移方向（currentTranslateMode为0时为水平平移，否则为垂直平移），调用translateImage()传入偏移量moveValue执行平移。

   ```typescript
   async handleTranslateChange(value: number, mode: SliderChangeMode): Promise<void> {
     if (mode === SliderChangeMode.End &&
       value !== this.editState.currentTranslateData[this.editState.currentTranslateMode]) {
       const moveValue: number =
         Math.round(value) - this.editState.currentTranslateData[this.editState.currentTranslateMode];
       this.editState.updateTranslateData(this.editState.currentTranslateMode, Math.round(value));
       if (this.editState.currentTranslateMode === 0) {
         // horizontal translation.
         await this.pixelMapManager.translateImage({ x: moveValue, y: 0 });
       } else {
         // vertical translation.
         await this.pixelMapManager.translateImage({ x: 0, y: moveValue });
       }
     }
   }
   ```
3. 在getStartEditPixelMap()中，根据编辑模式通过[cloneSync()](../harmonyos-references/arkts-apis-image-pixelmap.md#clonesync18)拷贝PixelMap对象并返回。
   1. 基于PixelMap起点：适用类型包括图片的裁剪、调节（亮度/透明度/饱和度）、滤镜（黑白/高亮/翻转/模糊等）、缩放，基于同一起点重新计算PixelMap。例如：图片亮度从50%调整至80%，均从原图计算。
   2. 基于PixelMap结果：适用类型包括图片的旋转、镜像、平移，基于上次编辑结果进行累加。例如：图片从90°旋转至180°，基于上次旋转后的结果再次旋转。

   ```typescript
   getStartEditPixelMap(mode: EditType): PixelMap | undefined {
     if (this.editMode !== mode) {
       this.editMode = mode;
       if (this.finalEditPixelMap !== null && this.finalEditPixelMap !== undefined) {
         this.startEditPixelMap = this.replaceWithClone(this.startEditPixelMap, this.finalEditPixelMap);
       }
     }
     let target: PixelMap | undefined;
     switch (mode) {
       case EditType.CROP:
         target = this.startEditPixelMap;
         break;
       case EditType.MIRROR:
         target = this.finalEditPixelMap;
         break;
       case EditType.ROTATION:
         target = this.finalEditPixelMap;
         break;
       case EditType.FILTER:
         target = this.startEditPixelMap;
         break;
       case EditType.ADJUST:
         target = this.startEditPixelMap;
         break;
       case EditType.TRANSLATION:
         target = this.finalEditPixelMap;
         break;
       case EditType.SCALE:
         target = this.startEditPixelMap;
         break;
       default:
         target = this.finalEditPixelMap;
         break;
     }
     if (target !== null && target !== undefined) {
       return this.clonePixelMap(target);
     }
     return undefined;
   }
   ```

   ```typescript
   // Copy the current Pixelmap object.
   clonePixelMap(pixelMap: PixelMap): PixelMap {
     try {
       return pixelMap.cloneSync();
     } catch (err) {
       let error = err as BusinessError;
       Logger.error(TAG, `${error.code}, ${error.message}`);
       return pixelMap;
     }
   }
   ```
4. 在translateImage()方法中获取PixelMap，调用[translate()](../harmonyos-references/arkts-apis-image-pixelmap.md#translate9-1)方法对图片进行横向/纵向平移，并保存平移结果，将编辑后的PixelMap传入notifyPreviewUpdate()，通知页面更新预览图片，实现图片在横向/纵向上位置的变换。

   ```typescript
   async translateImage(moveValue: TranslateValue) {
     const px = this.getStartEditPixelMap(EditType.TRANSLATION);
     if (px === null || px === undefined) {
       return;
     }
     try {
       await px.translate(moveValue.x, moveValue.y); // Perform image offset.
     } catch (err) {
       let error = err as BusinessError;
       Logger.error(TAG, `translate failed: ${error.code}, ${error.message}`);
     }
     this.finalEditPixelMap = this.replaceWith(this.finalEditPixelMap, px);
     this.notifyPreviewUpdate(px);
   }
   ```

## 图片旋转

### 场景描述

单击图片旋转按钮，改变图片显示方向。实现效果如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/FE_mTMlCRPyD8tZieXDV4Q/zh-cn_image_0000002829206369.gif?HW-CC-KV=V1&HW-CC-Date=20261208T064846Z&HW-CC-Expire=31536000000&HW-CC-Sign=82450E37D175BA71AEE36246B7ECC2FC1E404AE004F7CF4B1FCB58D9C1BECD85 "单击放大")

### 实现原理

通过[rotate()](../harmonyos-references/arkts-apis-image-pixelmap.md#rotate9-1)方法，根据输入的角度对图片进行旋转。

### 开发步骤

1. 单击图片旋转图标时，调用rotateImage()方法更新图片旋转角度：旋转角度 = (当前角度 - 90 + 360) % 360，使图片每次逆时针旋转90°。

   ```typescript
   rotateImage(): void {
     this.editState.rotationAngle = (this.editState.rotationAngle - 90 + 360) % 360;
     this.pixelMapManager.cropImage(this.editState.currentCropMode, this.editState.rotationAngle,
       this.editState.isMirrored);
   }
   ```
2. 在cropImage()方法中，调用applyTransforms()执行[rotate()](../harmonyos-references/arkts-apis-image-pixelmap.md#rotate9-1)方法传入旋转角度对图片进行旋转，并更新预览图片。

   ```typescript
   async cropImage(proportion: CropType, rotationAngle: number, isMirrored: boolean) {
     if (this.originCropPixelMap !== null && this.originCropPixelMap !== undefined) {
       // ...

       await this.applyTransforms(px, rotationAngle, isMirrored);
       this.finalEditPixelMap = this.replaceWith(this.finalEditPixelMap, px);
       this.notifyPreviewUpdate(px);
     }
   }
   ```

   ```typescript
   private async applyTransforms(px: PixelMap, rotationAngle: number, isMirrored: boolean): Promise<void> {
     if (rotationAngle !== 0) {
       try {
         await px.rotate(rotationAngle);
       } catch (error) {
         Logger.error(TAG, `there is a error in rotate process with ${error?.code}`);
       }
     }
     // ...
   }
   ```

## 图片镜像翻转

### 场景描述

单击镜像翻转图标，使图片进行水平翻转。实现效果如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/IzwM3LPlTZeoA4Nl2nLITg/zh-cn_image_0000002829086419.gif?HW-CC-KV=V1&HW-CC-Date=20261208T064846Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4C6421DCC73E800C29D432FC449897CE2ADAE9B2E30449377F4DD5F6A58B26D "单击放大")

### 实现原理

通过[flipSync()](../harmonyos-references/arkts-apis-image-pixelmap.md#flipsync12)方法，根据输入的条件对图片进行翻转：

* horizontal：true表示进行水平翻转；false表示不进行水平翻转。
* vertical：true表示进行垂直翻转；false表示不进行垂直翻转。

### 开发步骤

1. 单击图片翻转图标时，调用mirrorImage()方法修改图片翻转状态。

   ```typescript
   mirrorImage(): void {
     this.editState.isMirrored = !this.editState.isMirrored;
     this.pixelMapManager.cropImage(this.editState.currentCropMode, this.editState.rotationAngle,
       this.editState.isMirrored);
   }
   ```
2. 在cropImage()方法中，调用applyTransforms()执行[flipSync()](../harmonyos-references/arkts-apis-image-pixelmap.md#flipsync12)方法传入(true, false)水平翻转，并重新渲染图片。

   ```typescript
   async cropImage(proportion: CropType, rotationAngle: number, isMirrored: boolean) {
     if (this.originCropPixelMap !== null && this.originCropPixelMap !== undefined) {
       // ...

       await this.applyTransforms(px, rotationAngle, isMirrored);
       this.finalEditPixelMap = this.replaceWith(this.finalEditPixelMap, px);
       this.notifyPreviewUpdate(px);
     }
   }
   ```

   ```typescript
   private async applyTransforms(px: PixelMap, rotationAngle: number, isMirrored: boolean): Promise<void> {
     // ...
     if (isMirrored) {
       try {
         px.flipSync(true, false);
       } catch (error) {
         Logger.error(TAG, `there is a error in mirror process with ${error?.code}`);
       }
     }
   }
   ```

## 图片等比缩放

### 场景描述

滑动Slider，图片按照比例进行缩小或放大。实现效果如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/Jplf738fTyKOzcLBAFP_8g/zh-cn_image_0000002829086423.gif?HW-CC-KV=V1&HW-CC-Date=20261208T064846Z&HW-CC-Expire=31536000000&HW-CC-Sign=46AE3B4CB4EBF8BD22BA78A2AD3096BACFC64BE750CAA17A02AEFAB7C088BA1A "单击放大")

### 实现原理

通过[scale()](../harmonyos-references/arkts-apis-image-pixelmap.md#scale9-1)方法，根据输入宽高的缩放倍数对图片进行缩放。

### 开发步骤

1. 滑动Slider时，调用handleZoomChange()方法，在滑动结束时且值发生变化后，将value除以100作为缩放系数传入editImageScale()中。

   ```typescript
   async handleZoomChange(value: number, mode: SliderChangeMode): Promise<void> {
     if (mode === SliderChangeMode.End && value !== this.editState.currentZoom) {
       await this.pixelMapManager.editImageScale(value / 100);
       this.editState.currentZoom = value;
     }
   }
   ```
2. 执行[scale()](../harmonyos-references/arkts-apis-image-pixelmap.md#scale9-1)方法对图片进行缩小/放大，并更新预览图片。

   ```typescript
   async editImageScale(scale: number) {
     const px = this.getStartEditPixelMap(EditType.SCALE);
     if (px === null || px === undefined) {
       return;
     }
     try {
       await px.scale(scale, scale);
     } catch (err) {
       let error = err as BusinessError;
       Logger.error(TAG, `${error.code}, ${error.message}`);
     }
     this.finalEditPixelMap = this.replaceWith(this.finalEditPixelMap, px);
     this.notifyPreviewUpdate(px);
   }
   ```

## 图片亮度调节

### 场景描述

滑动Slider，调节图片显示亮度。实现效果如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/KwZhzt8RTR6WNcCxUrHgew/zh-cn_image_0000002829206365.gif?HW-CC-KV=V1&HW-CC-Date=20261208T064846Z&HW-CC-Expire=31536000000&HW-CC-Sign=599BB019623C8C24E55C38618C5F674102F949E4A2D02C1A67D89568C8BB24F7 "单击放大")

### 实现原理

通过线性缩放每个像素的RGB分量来改变图像的整体明暗程度。

对应公式：

R\_new = R\_original \* factor

G\_new = G\_original \* factor

B\_new = B\_original \* factor

factor = 当前调节值 / 100

原理说明：

* 当factor > 1时，RGB值增大，图像变亮。
* 当factor < 1时，RGB值减小，图像变暗。
* 当factor = 1时，保持原始亮度。

### 开发步骤

1. 定义adjustBrightness()方法计算亮度值，结合Math.max(0, Math.min(255, Math.round(...)))确保RGB值在0~255范围内。

   ```typescript
   function adjustBrightness(pixelData: Uint8ClampedArray, adjustedData: Uint8ClampedArray, i: number,
     factor: number): void {
     const r = pixelData[i] * factor;
     const g = pixelData[i + 1] * factor;
     const b = pixelData[i + 2] * factor;

     adjustedData[i] = Math.max(0, Math.min(255, Math.round(r)));
     adjustedData[i + 1] = Math.max(0, Math.min(255, Math.round(g)));
     adjustedData[i + 2] = Math.max(0, Math.min(255, Math.round(b)));
   }
   ```
2. 定义execColorInfo()函数，遍历图片像素，根据调节类型调用adjustBrightness()计算亮度值。

   ```typescript
   export function execColorInfo(bufferArray: ArrayBuffer, last: number, cur: number, hsvIndex: number) {
     // ...

     try {
       const pixelData = new Uint8ClampedArray(bufferArray);
       const adjustedData = new Uint8ClampedArray(pixelData.length);
       const bytesPerPixel = 4;
       const factor = cur / 100;
       for (let i = 0; i < pixelData.length; i += bytesPerPixel) {
         adjustedData[i + 3] = pixelData[i + 3];

         if (pixelData[i + 3] < 1) {
           continue;
         }
         if (hsvIndex === AdjustType.BRIGHTNESS) {
           adjustBrightness(pixelData, adjustedData, i, factor);
         }
         // ...
       }
       return adjustedData.buffer;
     } catch (error) {
       Logger.error(TAG, `Failed to set adjustedData: code = ${error?.code}, message = ${error?.message}`);
       return null;
     }
   }
   ```
3. 在Worker线程中处理像素操作，返回处理后的buffer。

   ```typescript
   workerPort.onmessage = (event: MessageEvents) => {
     // ...
     let bufferArray: ArrayBuffer = data.buf;
     let last: number = data.last;
     let cur: number = data.cur;
     let adjustType: AdjustType = data.adjustType;
     let buffer = execColorInfo(bufferArray, last, cur, adjustType);
     if (!buffer) {
       Logger.error(TAG, 'execColorInfo returned null');
       return;
     }
     try {
       // Return the processed buffer.
       workerPort.postMessage(buffer);
     } catch (error) {
       Logger.error(TAG, `post message error: code = ${error?.code}, message = ${error?.message}`);
     }
   };
   ```
4. 在PixelMapManager类中：
   * 定义processAdjustWorker()方法，获取像素buffer发送至Worker子线程，实现Worker通信。

     ```typescript
     private async processAdjustWorker(value: number, buffer: ArrayBuffer, adjustType: AdjustType): Promise<ArrayBuffer> {
       await this.adjustLock;

       return new Promise((resolve) => {
         this.adjustLock = new Promise<void>((release) => {
           const message = new MessageItem(buffer, CommonConstants.SLIDER_MAX, value, adjustType);
           this.adjustWorker.onmessage = (event: MessageEvents) => {
             resolve(event.data);
             release();
           };
           this.adjustWorker.onerror = () => {
             resolve(buffer);
             release();
           };
           try {
             this.adjustWorker.postMessage(message);
           } catch (error) {
             Logger.error(TAG, `postMessage failed, code is ${error.code}, message is ${error.message}`);
             resolve(buffer);
             release();
           }
         });
       });
     }
     ```
   * 定义adjustImage()方法，调用processAdjustWorker()并传入当前亮度滑块值、像素buffer、调节类型（亮度），将处理后的buffer写回PixelMap。

     ```typescript
     async adjustImage(currentAdjustData: number[]) {
       // Obtain the cloned baseline pixel image.
       const px = this.getStartEditPixelMap(EditType.ADJUST);
       if (px === null || px === undefined) {
         return;
       }
       let buffer = new ArrayBuffer(px.getPixelBytesNumber());
       await px.readPixelsToBuffer(buffer).catch((err: BusinessError) => {
         Logger.error(TAG, `readPixelsToBuffer failed: ${err.code}, ${err.message}`);
       });
       if (!buffer) {
         this.releasePixelMap(px);
         return;
       }
       if (currentAdjustData[AdjustType.BRIGHTNESS] !== CommonConstants.SLIDER_MAX) {
         buffer = await this.processAdjustWorker(
           currentAdjustData[AdjustType.BRIGHTNESS],
           buffer,
           AdjustType.BRIGHTNESS
         );
         try {
           px.writeBufferToPixelsSync(buffer); // Write the processed buffer back to Pixelmap.
         } catch (err) {
           let error = err as BusinessError;
           Logger.error(TAG, `${error.code}, ${error.message}`);
         }
       }
       // ...
       this.finalEditPixelMap = this.replaceWith(this.finalEditPixelMap, px); // Save edited pixelMap.
       this.notifyPreviewUpdate(px); // Update Preview.
     }
     ```
5. 定义sliderChange()方法并执行adjustImage()。在Slider组件的onChange()事件中调用sliderChange()，当离手时触发，避免频繁计算，实现亮度调节。

   ```typescript
   async sliderChange(value: number, mode: SliderChangeMode) {
     if ((mode === SliderChangeMode.End) && (value !== this.editState.currentAdjustData[this.currentAdjustType])) {
       const roundedValue = Math.round(value);
       this.editState.currentAdjustData[this.currentAdjustType] = roundedValue;
       this.paramValues[this.currentAdjustType] = roundedValue;
       this.deviceListDialogController.open();
       try {
         await this.pixelMapManager?.adjustImage(this.paramValues);
       } catch (err) {
         let error = err as BusinessError;
         Logger.error('SliderCustom', `adjustImage failed: code = ${error?.code}, message = ${error?.message}`);
       } finally {
         this.deviceListDialogController.close();
       }
     }
   }
   ```

   ```typescript
   Slider({
     value: this.editState.currentAdjustData[this.currentAdjustType],
     step: CommonConstants.SLIDER_STEP,
     min: this.min,
     max: this.max,
     // ...
   })
     // ...
     .onChange((value: number, mode: SliderChangeMode) => {
       this.sliderChange(value > this.max ? this.max : value, mode);
     })
   ```

## 图片透明度调节

### 场景描述

滑动Slider，调节图片透明度。实现效果如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/uDmFegPlTgSdBB9RdmqbEw/zh-cn_image_0000002829206371.gif?HW-CC-KV=V1&HW-CC-Date=20261208T064846Z&HW-CC-Expire=31536000000&HW-CC-Sign=07CB482380623D8887766E9F5E8B9928F1DFAE4DC711EF8538793B3C9F1CE61D "单击放大")

### 实现原理

通过[opacity()](../harmonyos-references/arkts-apis-image-pixelmap.md#opacity9-1)设置PixelMap的透明度。透明度值通过滑块值归一化得到：opacity = sliderValue / 100。

### 开发步骤

1. 通过PixelMap的[opacity()](../harmonyos-references/arkts-apis-image-pixelmap.md#opacity9-1)方法实现透明度调节，并更新预览。

   ```typescript
   async adjustImage(currentAdjustData: number[]) {
     // Obtain the cloned baseline pixel image.
     const px = this.getStartEditPixelMap(EditType.ADJUST);
     if (px === null || px === undefined) {
       return;
     }
     let buffer = new ArrayBuffer(px.getPixelBytesNumber());
     await px.readPixelsToBuffer(buffer).catch((err: BusinessError) => {
       Logger.error(TAG, `readPixelsToBuffer failed: ${err.code}, ${err.message}`);
     });
     if (!buffer) {
       this.releasePixelMap(px);
       return;
     }
     // ...
     if (currentAdjustData[AdjustType.OPACITY] !== CommonConstants.SLIDER_MAX) {
       const opacity = currentAdjustData[AdjustType.OPACITY] / CommonConstants.SLIDER_MAX;
       try {
         await px.opacity(opacity).catch((err: BusinessError) => {
           Logger.error(TAG, `opacity failed: ${err.code}, ${err.message}`);
         });
       } catch (err) {
         let error = err as BusinessError;
         Logger.error(TAG, `${error.code}, ${error.message}`);
       }
     }
     this.finalEditPixelMap = this.replaceWith(this.finalEditPixelMap, px); // Save edited pixelMap.
     this.notifyPreviewUpdate(px); // Update Preview.
   }
   ```
2. 在Slider组件的onChange()事件中调用sliderChange()，实现透明度调节，参考：图片亮度调节[开发步骤](bpta-pixelmap-image-editing.md#section2758132011188)。

## 图片饱和度调节

### 场景描述

滑动Slider，调节图片饱和度。实现效果如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/PgxovafnTWKAibP9zOwoAw/zh-cn_image_0000002800686504.gif?HW-CC-KV=V1&HW-CC-Date=20261208T064846Z&HW-CC-Expire=31536000000&HW-CC-Sign=E495B92DDC3AE0DF22EBE2C25F53B7E3AD5AFF0ABC18DD0D6BD0685149C06D43 "单击放大")

### 实现原理

通过调整像素与其灰度值的距离，改变色彩鲜艳程度。

对应公式：

1. 计算像素亮度：

   luminance = 0.2126 \* r + 0.7152 \* g + 0.0722 \* b
2. 调整RGB分量（factor = 滑块当前值 / 100）：

   adjustedR = luminance + (r - luminance) \* factor

   adjustedG = luminance + (g - luminance) \* factor

   adjustedB = luminance + (b - luminance) \* factor

原理说明：

亮度系数：0.2126、0.7152、0.0722为ITU-R BT.709标准亮度转化系数。

* 当factor > 1时，颜色偏离灰度值更远，饱和度增加。
* 当factor < 1时，颜色向灰度值靠近，饱和度降低。
* 当factor = 0时，所有颜色等于亮度值，图像变为灰度图。

### 开发步骤

1. 定义adjustSaturation()方法，计算图片饱和度。将RGB值除以255归一化到[0, 1]区间进行计算。使用标准亮度公式，对亮度进行计算，将计算结果乘以255并四舍五入转回0~255范围内。

   ```typescript
   function adjustSaturation(pixelData: Uint8ClampedArray, adjustedData: Uint8ClampedArray, i: number,
     factor: number): void {
     const r = pixelData[i] / 255;
     const g = pixelData[i + 1] / 255;
     const b = pixelData[i + 2] / 255;

     const luminance = 0.2126 * r + 0.7152 * g + 0.0722 * b;

     const adjustedR = luminance + (r - luminance) * factor;
     const adjustedG = luminance + (g - luminance) * factor;
     const adjustedB = luminance + (b - luminance) * factor;

     adjustedData[i] = Math.max(0, Math.min(255, Math.round(adjustedR * 255)));
     adjustedData[i + 1] = Math.max(0, Math.min(255, Math.round(adjustedG * 255)));
     adjustedData[i + 2] = Math.max(0, Math.min(255, Math.round(adjustedB * 255)));
   }
   ```
2. 在execColorInfo()中，根据调节类型调用adjustSaturation()计算图片饱和度。

   ```typescript
   export function execColorInfo(bufferArray: ArrayBuffer, last: number, cur: number, hsvIndex: number) {
     // ...

     try {
       const pixelData = new Uint8ClampedArray(bufferArray);
       const adjustedData = new Uint8ClampedArray(pixelData.length);
       const bytesPerPixel = 4;
       const factor = cur / 100;
       for (let i = 0; i < pixelData.length; i += bytesPerPixel) {
         adjustedData[i + 3] = pixelData[i + 3];

         if (pixelData[i + 3] < 1) {
           continue;
         }
         // ...
         if (hsvIndex === AdjustType.SATURATION) {
           adjustSaturation(pixelData, adjustedData, i, factor);
         }
       }
       return adjustedData.buffer;
     } catch (error) {
       Logger.error(TAG, `Failed to set adjustedData: code = ${error?.code}, message = ${error?.message}`);
       return null;
     }
   }
   ```
3. Worker线程处理及Worker通信，参考：图片亮度调节[开发步骤](bpta-pixelmap-image-editing.md#section2758132011188)。
4. 在adjustImage()方法中，获取PixelMap的像素数据到Buffer，调用处理图片饱和度，并更新预览图像。

   ```typescript
   async adjustImage(currentAdjustData: number[]) {
     // Obtain the cloned baseline pixel image.
     const px = this.getStartEditPixelMap(EditType.ADJUST);
     if (px === null || px === undefined) {
       return;
     }
     let buffer = new ArrayBuffer(px.getPixelBytesNumber());
     await px.readPixelsToBuffer(buffer).catch((err: BusinessError) => {
       Logger.error(TAG, `readPixelsToBuffer failed: ${err.code}, ${err.message}`);
     });
     if (!buffer) {
       this.releasePixelMap(px);
       return;
     }
     // ...
     if (currentAdjustData[AdjustType.SATURATION] !== CommonConstants.SLIDER_MAX) {
       try {
         buffer = await this.processAdjustWorker(
           currentAdjustData[AdjustType.SATURATION],
           buffer,
           AdjustType.SATURATION
         );
         // Write the processed buffer back to Pixelmap.
         px.writeBufferToPixelsSync(buffer);
       } catch (err) {
         let error = err as BusinessError;
         Logger.error(TAG, `${error.code}, ${error.message}`);
       }
     }
     // ...
     this.finalEditPixelMap = this.replaceWith(this.finalEditPixelMap, px); // Save edited pixelMap.
     this.notifyPreviewUpdate(px); // Update Preview.
   }
   ```
5. 在Slider组件的onChange()事件中调用sliderChange()，实现图片饱和度调节，参考：图片亮度调节[开发步骤](bpta-pixelmap-image-editing.md#section2758132011188)中的步骤5。

## 图片黑白滤镜

### 场景描述

选中黑白滤镜，图片显示黑白效果。实现效果如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/LuUAUd8tQGyJZPLr4jRKIQ/zh-cn_image_0000002800686508.png?HW-CC-KV=V1&HW-CC-Date=20261208T064846Z&HW-CC-Expire=31536000000&HW-CC-Sign=37170A5EFA1203DF18DC6EF06831106FC4DEA534001302B03C8E53D164D4D5B3 "单击放大")

### 实现原理

通过[effectKit.createEffect()](../harmonyos-references/js-apis-effectkit.md#effectkitcreateeffect)创建滤镜效果器，调用[grayscale()](../harmonyos-references/js-apis-effectkit.md#grayscale)方法为图片添加灰度效果。

### 开发步骤

1. 获取编辑用的PixelMap，通过[effectKit.createEffect()](../harmonyos-references/js-apis-effectkit.md#effectkitcreateeffect)创建filter图像效果对象，根据传入的滤镜类型应用对应效果。

   当type为FilterType.GRAYSCALE时，调用[grayscale()](../harmonyos-references/js-apis-effectkit.md#grayscale)给图片添加灰度效果，通过getEffectPixelMap()获取处理后的PixelMap，再通过notifyPreviewUpdate()方法更新预览。

   ```typescript
   async handleFilter(type: FilterType) {
     // Obtain the cloned baseline pixel image.
     let startMap = this.getStartEditPixelMap(EditType.FILTER);
     if (startMap === null || startMap === undefined) {
       return;
     }
     let px: PixelMap = startMap;

     try {
       let filter = effectKit.createEffect(px); // Create filter object.
       switch (type) {
         case FilterType.GRAYSCALE:
           const grayscaleResult = await filter.grayscale().getEffectPixelMap();
           this.releasePixelMap(px);
           px = grayscaleResult;
           break;
         // ...
         default:
           break;
       }
       this.finalEditPixelMap = this.replaceWith(this.finalEditPixelMap, px);
       this.notifyPreviewUpdate(px);
     } catch (err) {
       let error = err as BusinessError;
       Logger.error(TAG, `handleFilter failed: ${error.code}, ${error.message}`);
       this.releasePixelMap(px);
     }
   }
   ```
2. 在点击事件中调用handleFilter()并传入当前点击item的索引，应用黑白滤镜效果。

   ```typescript
   ForEach(this.filterData, (item: filterDataType, index: number) => {
     Flex({
       direction: this.currentBreakpoint === 'lg' ? FlexDirection.Row : FlexDirection.Column,
       alignItems: ItemAlign.Center
     }) {
       Image(this.filterThumbnails[index])
         // ...

       Text(item.title)
         // ...
     }
     // ...
     .onClick(() => {
       this.pixelMapManager?.handleFilter(index);
       this.editState.currentFilterMode = index;
     })
   }, (item: filterDataType) => item.key)
   ```

## 图片高亮滤镜

### 场景描述

选中高亮滤镜，图片显示高亮效果。实现效果如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/6akM3EC7TZiooulBVpDwQw/zh-cn_image_0000002800686506.png?HW-CC-KV=V1&HW-CC-Date=20261208T064846Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA3C22F195BA5E5F6BE568216B4E6635957B30A17F75FB0A4A052F7B87F6879A "单击放大")

### 实现原理

通过effectKit效果器，调用[brightness()](../harmonyos-references/js-apis-effectkit.md#brightness)方法为图片添加高亮效果。

### 开发步骤

1. 当type为FilterType.BRIGHTNESS时，调用[brightness()](../harmonyos-references/js-apis-effectkit.md#brightness)给图片添加高亮效果，再获取处理后的PixelMap，并更新预览图片。

   ```typescript
   async handleFilter(type: FilterType) {
     // Obtain the cloned baseline pixel image.
     let startMap = this.getStartEditPixelMap(EditType.FILTER);
     if (startMap === null || startMap === undefined) {
       return;
     }
     let px: PixelMap = startMap;

     try {
       let filter = effectKit.createEffect(px); // Create filter object.
       switch (type) {
         // ...
         case FilterType.BRIGHTNESS:
           const brightnessResult = await filter.brightness(0.7).getEffectPixelMap();
           this.releasePixelMap(px);
           px = brightnessResult;
           break;
         // ...
         default:
           break;
       }
       this.finalEditPixelMap = this.replaceWith(this.finalEditPixelMap, px);
       this.notifyPreviewUpdate(px);
     } catch (err) {
       let error = err as BusinessError;
       Logger.error(TAG, `handleFilter failed: ${error.code}, ${error.message}`);
       this.releasePixelMap(px);
     }
   }
   ```
2. 在点击事件中调用handleFilter()并传入当前点击item的索引，应用高亮滤镜效果，参考黑白滤镜[开发步骤](bpta-pixelmap-image-editing.md#section07091429161817)中的步骤2。

## 图片反转滤镜

### 场景描述

选中反转滤镜，图片显示反转效果。实现效果如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/iqVl1akmSomYC7r8XZhXzw/zh-cn_image_0000002829086425.png?HW-CC-KV=V1&HW-CC-Date=20261208T064846Z&HW-CC-Expire=31536000000&HW-CC-Sign=C82E642B70E275FCCB86922AB7313D74639B4ED4D761550BDD7C2AAE09058C09 "单击放大")

### 实现原理

通过effectKit效果器，调用[invert()](../harmonyos-references/js-apis-effectkit.md#invert12)方法为图片添加反转效果。

### 开发步骤

1. 当type为FilterType.INVERT时，调用[invert()](../harmonyos-references/js-apis-effectkit.md#invert12)给图片添加反转效果，再获取处理后的PixelMap，并重新渲染图片。

   ```typescript
   async handleFilter(type: FilterType) {
     // Obtain the cloned baseline pixel image.
     let startMap = this.getStartEditPixelMap(EditType.FILTER);
     if (startMap === null || startMap === undefined) {
       return;
     }
     let px: PixelMap = startMap;

     try {
       let filter = effectKit.createEffect(px); // Create filter object.
       switch (type) {
         // ...
         case FilterType.INVERT:
           const invertResult = await filter.invert().getEffectPixelMap();
           this.releasePixelMap(px);
           px = invertResult;
           break;
         // ...
         default:
           break;
       }
       this.finalEditPixelMap = this.replaceWith(this.finalEditPixelMap, px);
       this.notifyPreviewUpdate(px);
     } catch (err) {
       let error = err as BusinessError;
       Logger.error(TAG, `handleFilter failed: ${error.code}, ${error.message}`);
       this.releasePixelMap(px);
     }
   }
   ```
2. 在点击事件中调用handleFilter()并传入当前点击item的索引，应用反转滤镜效果，参考黑白滤镜[开发步骤](bpta-pixelmap-image-editing.md#section07091429161817)中的步骤2。

## 图片模糊滤镜

### 场景描述

选中模糊滤镜，图片显示模糊效果。实现效果如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/qwNRc747S5KpfUmXDRgoeg/zh-cn_image_0000002800526552.png?HW-CC-KV=V1&HW-CC-Date=20261208T064846Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3812EDC65B42EDF6F505C0A2B7BF79F50609646C3F712464317232C7C17FFCB "单击放大")

### 实现原理

通过effectKit效果器，调用[blur()](../harmonyos-references/js-apis-effectkit.md#blur)方法为图片添加模糊效果。

### 开发步骤

1. 当type为FilterType.BLUR时，调用[blur()](../harmonyos-references/js-apis-effectkit.md#blur)给图片添加模糊效果，再获取处理后的PixelMap，并重新渲染图片。

   ```typescript
   async handleFilter(type: FilterType) {
     // Obtain the cloned baseline pixel image.
     let startMap = this.getStartEditPixelMap(EditType.FILTER);
     if (startMap === null || startMap === undefined) {
       return;
     }
     let px: PixelMap = startMap;

     try {
       let filter = effectKit.createEffect(px); // Create filter object.
       switch (type) {
         // ...
         case FilterType.BLUR:
           const blurResult = await filter.blur(5).getEffectPixelMap();
           this.releasePixelMap(px);
           px = blurResult;
           break;
         default:
           break;
       }
       this.finalEditPixelMap = this.replaceWith(this.finalEditPixelMap, px);
       this.notifyPreviewUpdate(px);
     } catch (err) {
       let error = err as BusinessError;
       Logger.error(TAG, `handleFilter failed: ${error.code}, ${error.message}`);
       this.releasePixelMap(px);
     }
   }
   ```
2. 在点击事件中调用handleFilter()并传入当前点击item的索引，应用模糊滤镜效果，参考黑白滤镜[开发步骤](bpta-pixelmap-image-editing.md#section07091429161817)中的步骤2。

## 示例代码

* [基于PixelMap编解码图片编辑功能](https://gitcode.com/HarmonyOS_Samples/PixelMapImageEdit)
