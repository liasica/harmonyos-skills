---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-picture-preview
title: 图片预览器
breadcrumb: 最佳实践 > 行业场景解决方案 > 影音娱乐 > 图片预览器
category: best-practices
scraped_at: 2026-12-29T10:56:52+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:a2baee9062ff21cbff15e98e3175bb81e5d4440106756c71d067a15640594f5b
---

## 概述

图片预览器是常见的开发应用场景。在诸多日常使用的软件中，图片预览器都是提升用户体验的关键组件。它允许用户在上传、分享或编辑图片之前，先对图片进行预览，从而确保图片的质量和效果符合预期。本文将深入探讨实现图片预览器过程中的几个复杂场景，具体包括：图片如何“跟手”，如何计算并合理限制图片的边界，以及如何解决[Swiper](../doccenter-references/api/ts-container-swiper.md)组件与滑动手势之间产生的冲突问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/vn244X_VRXyxFvLT0H0WzA/en-us_image_0000003600201391.gif?HW-CC-KV=V1&HW-CC-Date=20261229T025652Z&HW-CC-Expire=31536000000&HW-CC-Sign=54867F3BA0FC08DF039BCFBFB43BD24B6E40508C1835D709618F7D44226CFC14 "Click to enlarge")

## 实现原理

### 场景描述

基础的图片预览器功能包括如下操作：

1. 双指捏合图片，即实现对图片以双指中心点为基准点的缩放操作。
2. 双击图片即可切换其大小，当图片处于放大状态时，再次双击即恢复至默认尺寸。
3. 大图片支持左右滑动查看。
4. 点击或滑动图片指示器，主图会随之更新。

其中，缩放图片是通过矩阵变换功能[@ohos.matrix4（矩阵变换）](../doccenter-references/api/js-apis-matrix4.md)来实现的，图片的平移是通过属性[translate](../doccenter-references/api/ts-universal-attributes-transformation.md#translate)来实现的。

### 关键技术

图片预览器中的图片查看功能，主要由大图界面来承担，交互操作相对复杂。下面，简要梳理一下大图界面中基本手势的处理与计算方式。

**“跟手”的原理**

“跟手”操作细分为两大类别：平移“跟手”与缩放“跟手”。

在平移“跟手”中，无论用户的手指如何在屏幕上滑动，其触摸点相对于图片所保持的百分比位置始终保持不变。缩放“跟手”则是在用户手势缩放图片时，保持手势中心点相对屏幕坐标不变。同时，该中心点相对图片内容的百分比位置也保持不变。屏幕是蓝色区域，初始图片是橙色区域，放大后的图片是灰色区域，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/BXtiHVyqTnmESEGB_Yc1Dw/en-us_image_0000003600081903.png?HW-CC-KV=V1&HW-CC-Date=20261229T025652Z&HW-CC-Expire=31536000000&HW-CC-Sign=D84182662181893436380FFF7771A8B011ED256D4481F47CCB632C78276D6E7D)

假定当前图片位置是<lastScale, offsetX, offsetY>，组件原始宽高为<w, h>，本次缩放图片的缩放值为scale，缩放的中心点百分比位置为<centerX, centerY>，偏移为<offX, offY>，计算终点位置设为<scale', offsetX', offsetY'>。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/Zel12MiFTh-DSi-uqecZfA/en-us_image_0000003600141850.png?HW-CC-KV=V1&HW-CC-Date=20261229T025652Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AD1860CD7C3204168F362AB0B2586E9736F6AF1228E90E090C9BBDFB8D08FE0)

如上图所示，假定缩放时未发生偏移。蓝色表示交互开始时的组件，橙色表示交互后的组件。若缩放中心位于图片中心（图1），组件最终的offset保持不变；若缩放中心位于最左边缘（图3），放大过程中整个组件的中心向右偏移。由此可计算图片的最终位置。其中，图2、图3中的问号代表图片的偏移量，图中橙色圆点是图片缩放操作的中心点。在以下计算公式中，0.5表示图片中心点的百分比位置，即50% = 0.5。

* scale' = 上次手势结束时的缩放值 \* 本次缩放图片的缩放值。

  = lastScale \* scale
* offsetX' = 平移带来的偏移 + 缩放中心不在中心而带来的偏移。

  = (offsetX + offX) + (0.5 - centerX) \* 组件大小变化之差

  = (offsetX + offX) + (0.5 - centerX) \* (w \* lastScale - w \* lastScale \* scale)

  = (offsetX + offX) + (0.5 - centerX) \* w \* (scale - 1) \* lastScale

  = (offsetX + offX) + (0.5 - centerX) \* w \* (1 - scale) \* lastScale
* 同理offsetY' = 平移带来的偏移 + 缩放中心不在中心而带来的偏移。

  = (offsetY + offY) + (0.5 - centerY) \* h \* (1 - scale) \* lastScale

  缩放中心百分比位置<centerX, centerY>计算。橙色为手机屏幕，触摸点反馈的坐标(x,y)是相较屏幕左上角的（假设组件布满全屏），如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/p7a6_lKbQF-7ORGCuNjz7g/en-us_image_0000003600201392.png?HW-CC-KV=V1&HW-CC-Date=20261229T025652Z&HW-CC-Expire=31536000000&HW-CC-Sign=245DD0481FBDB7F8B51BE0C7C8D310ED53F4AF375A00FCBCB7D1397A50135237)
* centerX = ( x - imgX ) / imgWidth

  = ( 触摸点坐标x- X方向图片左上角的坐标）/ 图片的宽度

  = ( 触摸点坐标x- ( ( 组件屏幕的宽度 - 当前图片的宽度) / 2 +上次图片X方向的偏移量)) / 图片的宽度
* 同理centerY = ( y - imgY ) / imgHeight

  = ( 触摸点坐标y- Y方向图片左上角的坐标 ) / 图片的高度

  = ( 触摸点坐标y- ( ( 组件屏幕的高度 - 当前图片的高度) / 2 +上次图片Y方向的偏移量)) / 图片的高度

**边界限制的原理**

边界计算涉及两个方面：当前图片显示边界计算、offset范围计算。

* 通过计算图片显示边界，可确定图片当前位置在上下左右方向是否与显示区域边界对齐；若已对齐，则该方向不允许继续拖动。
* 平移/缩放时必须对offset作限制，否则会将图片移出显示区域或是手势结束后周围有黑边。从原理上看，某个scale下offset（x&y方向上）的范围是固定的，所以只需在手势交互时根据当前的scale计算得出offsetRange即可（超出边界时取边界作为结果）。

假定下面两个图中显示区域为黑框区域，当前放大倍率是curScale。

如下图，当X方向offset到达上界时图片上边缘x坐标等于0：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/IED8zmEhRTm9CzBXUg2WDw/en-us_image_0000003600081904.png?HW-CC-KV=V1&HW-CC-Date=20261229T025652Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E07323F3F8DA51259DE591A6FA1B57B1CB1C14189C406975091A5DFEE4DD0FA)

到达下界时，图片右边缘与显示区域右边缘重合：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/0miPZSJxSnqYSJY6liK6Sg/en-us_image_0000003600141851.png?HW-CC-KV=V1&HW-CC-Date=20261229T025652Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CFE4FEDE76E9B7B242593F2EFD91F519B4F7C5A1BEBCBF99D2E39D99C579293)

```typescript
// Calculate the actual display size of the scaled image.
let scaledImageWidth = this.imageWidth * this.curScale;
let scaledImageHeight = this.imageHeight * this.curScale;

// Calculation of X-axis boundaries
if (scaledImageWidth > this.componentWidth) {
  // If the width of the picture exceeds the width of the screen, you can move it left and right.
  let maxXOffset = (scaledImageWidth - this.componentWidth) / 2;
  this.maxOffsetX = maxXOffset;
  this.minOffsetX = -maxXOffset;
} else {
  // The width of the image does not exceed the width of the screen.
  // It should be centered and no X-axis offset is allowed.
  this.maxOffsetX = 0;
  this.minOffsetX = 0;
}
```

Y方向同理，上下界为：

```typescript
// Calculate the actual display size of the scaled image.
let scaledImageWidth = this.imageWidth * this.curScale;
let scaledImageHeight = this.imageHeight * this.curScale;

// ...

// Y-axis boundary calculation
if (scaledImageHeight > this.componentHeight) {
  // If the image height exceeds the screen height, it can be scrolled up and down.
  let maxYOffset = (scaledImageHeight - this.componentHeight) / 2;
  this.maxOffsetY = maxYOffset;
  this.minOffsetY = -maxYOffset;
} else {
  // The height of the image does not exceed the height of the screen.
  // It should be centered and no Y-axis offset is allowed.
  this.maxOffsetY = 0;
  this.minOffsetY = 0;
}
```

## 场景实现

### 跟手的实现

跟手技术细分为两大类别：平移“跟手”与缩放“跟手”，接下来，将对这两者进行讲解。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/RPCW7GVNSP6hH4QDufFRhQ/en-us_image_0000003600201393.gif?HW-CC-KV=V1&HW-CC-Date=20261229T025652Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C0C81F99C2D3399DE8BCCE965D5512E3B8E1B6FDC097C4788BC3826B1C0F40E "Click to enlarge")

1. 响应平移手势：使用[PanGesture()](../doccenter-references/api/ts-basic-gestures-pangesture.md#pangesture-1)接口实现滑动手势控制，为了实现单指滑动效果，需将参数fingers设置为1，当图片拖动后，即可获取当前图片的偏移量，具体为event.offsetX与event.offsetY。

   ```typescript
   // Slide picture
   // Swiping left and right under the default size should switch images
   PanGesture({ fingers: 1, distance: this.isDisableSwipe ? 3 : 50 })
     .onActionUpdate((event: GestureEvent) => {
       this.isDisableSwipe = this.imageModel.panGestureUpdate(event);
     })
     .onActionEnd(() => {
       this.imageModel.gestureEnd();
       this.updateBarState();
     }),
   ```
2. 图片平移：在onScale()方法中，算出图片经过拖动后，在X轴方向和Y轴方向上的新位置，分别为curOffsetX和curOffsetY，即为平移“跟手”后图片的位置。

   ```typescript
   // Pan gestures callback during movement.
   panGestureUpdate(event: GestureEvent): boolean {
     this.onScale(event.scale, event.offsetX, event.offsetY);
     this.pictureBoundaryRestriction();
     return this.isDisableSwipe;
   }

   // ...

   // Calculates the offset X and offset Y of the current picture and the scaling value of the current picture.
   onScale(scale: number, offX: number, offY: number): void {
     // ...
     if (this.curScale < this.maxScale) {
       this.curOffsetY =
         (this.lastOffsetY + offY) + (0.5 - this.centerY) * this.imageHeight * (1 - scale) * this.lastScale;
       this.curOffsetX =
         (this.lastOffsetX + offX) + (0.5 - this.centerX) * this.imageWidth * (1 - scale) * this.lastScale;
     }
     // When the image is in the process of moving, it has not reached the boundary point.
     this.isArriveBoundary = false;
     // If the image has not reached the boundary, do not allow the image to be switched.
     this.isDisableSwipe = true;
   }
   ```
3. 响应缩放手势：使用捏合手势[PinchGesture()](../doccenter-references/api/ts-basic-gestures-pinchgesture.md#pinchgesture-1)接口，将参数fingers设置为2。当捏合手势识别成功时，适时触发onActionStart()回调，在这一过程中，会计算出当前图片缩放中心百分比位置。手势移动过程中会触发onActionUpdate()回调函数，在onActionUpdate()回调函数里计算出当前图片的缩放值以及图片在X方向和Y方向的偏移量，并实时更新图片的位置。

   ```typescript
   // Two-finger scaling
   PinchGesture({ fingers: 2, distance: 1 })
     .onActionStart((event: GestureEvent) => {
       this.imageModel.pinchGestureStart(event);
       if (this.isOverlay) {
         this.isOverlay = false;
       }
     })
     .onActionUpdate((event: GestureEvent) => {
       this.isDisableSwipe = this.imageModel.pinchGestureUpdate(event);
     })
     .onActionEnd(() => {
       this.imageModel.pinchGestureEnd();
       this.updateBarStateLater();
     }),
   ```
4. 图片缩放中心百分比位置的计算：双指捏合手势识别成功后触发onActionStart()函数，计算图片缩放中心的百分比位置this.center。该值用于计算缩放时产生的偏移量（缩放中心不在图片中心时）。图片缩放中心百分比位置的计算方法如下：

   * cX = Math.max((centerX - imgX) / imgDisplayWidth, 0)

     = Math.max((centerX - ((this.componentWidth - ( (this.imageWidth \* this.lastScale))) / 2 + this.lastOffsetX)) / (this.imageWidth \* this.lastScale), 0)

     = Math.max((捏合手势中心点的X轴坐标 - ((组件屏幕的宽度 - (图片的宽度 \* 上次图片的缩放值)) / 2 + 上次图片X方向的偏移量)) / (图片的宽度 \* 上次图片的缩放值), 0)
   * cY = Math.max((centerY - imgY) / imgDisplayHeight, 0)

     = Math.max((centerY - ((this.componentHeight - (this.imageHeight \* this.lastScale)) / 2 + this.lastOffsetY)) / (this.imageHeight \* this.lastScale), 0)

     = Math.max((捏合手势中心点的Y轴坐标 - ((组件屏幕的高度 - (图片的高度 \* 上次图片的缩放值)) / 2 + 上次图片Y方向的偏移量)) / (图片的高度 \* 上次图片的缩放值), 0)

     ```typescript
     // Calculates the percentage position of the current zoom center relative to the picture
     evaluateCenter(centerX: number, centerY: number): [number, number] {
       let imgDisplayWidth = this.imageWidth * this.lastScale;
       let imgDisplayHeight = this.imageHeight * this.lastScale;
       let imgX = (this.componentWidth - imgDisplayWidth) / 2 + this.lastOffsetX;
       let imgY = (this.componentHeight - imgDisplayHeight) / 2 + this.lastOffsetY;
       let cX = Math.max((centerX - imgX) / imgDisplayWidth, 0);
       let cY = Math.max((centerY - imgY) / imgDisplayHeight, 0);
       return [cX, cY];
     }

     // ...

     // Pinch gesture recognition successful callback.
     pinchGestureStart(event: GestureEvent): void {
       this.center = this.evaluateCenter(event.pinchCenterX, event.pinchCenterY);
       this.centerX = 1 - this.center[0];
       this.centerY = 1 - this.center[1];
       AppStorage.setOrCreate('picturePreviewisImgDefaultSize', false);
     }
     ```
5. 图片缩放：捏合手势移动时，调用自定义onScale()方法计算当前图片的缩放值，以及由双指缩放动作引起的水平偏移量curOffsetX和垂直偏移量curOffsetY。随后调用matrix4.identity().scale()对图片进行缩放。至此，图片的缩放“跟手”操作已完成。

   ```typescript
   // General picture scaling value method.
   pictureScaling(scale: number): void {
     this.matrix = matrix4.identity().scale({
       x: scale,
       y: scale
     }).copy();
   }

   // ...

   // Pinch gestures callback during a move.
   pinchGestureUpdate(event: GestureEvent): boolean {
     this.onScale(event.scale, event.offsetX, event.offsetY);
     this.pictureScaling(this.curScale);
     if (this.curScale > this.defaultScaleValue) {
       this.isDisableSwipe = true;
     }
     this.pictureBoundaryRestriction();
     return this.isDisableSwipe;
   }

   // ...

   // Calculates the offset X and offset Y of the current picture and the scaling value of the current picture.
   onScale(scale: number, offX: number, offY: number): void {
     if (this.lastScale * scale > this.maxScale) {
       this.curScale = this.maxScale;
     } else if (this.lastScale * scale < this.minScale) {
       this.curScale = this.minScale;
     } else {
       this.curScale = this.lastScale * scale;
     }
     if (this.lastScale * scale === this.maxScale) {
       this.curScale -= 0.001;
     }
     this.evaluateOffsetRange();
     if (this.curScale < this.maxScale) {
       this.curOffsetY =
         (this.lastOffsetY + offY) + (0.5 - this.centerY) * this.imageHeight * (1 - scale) * this.lastScale;
       this.curOffsetX =
         (this.lastOffsetX + offX) + (0.5 - this.centerX) * this.imageWidth * (1 - scale) * this.lastScale;
     }
     // When the image is in the process of moving, it has not reached the boundary point.
     this.isArriveBoundary = false;
     // If the image has not reached the boundary, do not allow the image to be switched.
     this.isDisableSwipe = true;
   }
   ```

### 边界限制的实现

1. 图片边界限制：主要涉及两个方面：当前图片显示边界的计算以及offset范围计算。

   调用自定义initCurrentImageInfo()方法，计算出当前图片的宽度this.imageModel.imageWidth和高度this.imageModel.imageHeight。

   ```typescript
   /**
    * Set information about the current image: uri, whRatio, pixelMap, defaultSize, maxScaleValue
    * Obtain the Image information in advance for the size setting of
    * the image component and subsequent related calculations
    */
   initCurrentImageInfo(): void {
     try {
       const context: common.UIAbilityContext | undefined =
         this.getUIContext().getHostContext() as common.UIAbilityContext | undefined;
       if (!context) {
         return;
       }
       let img = context.resourceManager.getMediaContentSync(this.imageData?.id);
       let imageSource = image.createImageSource(img.buffer.slice(0));
       imageSource.getImageInfo(0).then((data: image.ImageInfo) => {
         this.imageWHRatio = data.size.width / data.size.height;
         // Calculate scale ratios for both width and height to ensure image fits completely
         let widthRatio = this.imageModel.componentWidth / data.size.width;
         let heightRatio = this.imageModel.componentHeight / data.size.height;
         // Use the smaller ratio to ensure the image fits within the screen bounds
         let scaleRatio = Math.min(widthRatio, heightRatio);
         this.imageModel.imageWidth = data.size.width * scaleRatio;
         this.imageModel.imageHeight = data.size.height * scaleRatio;
         this.updateBarState();
       }).catch((err: BusinessError) => {
         Logger.error(TAG, `[error][getImageInfo]${err.message}`);
       }).finally(() => {
         // Release the image source after obtaining image info to avoid resource leaks
         imageSource.release().catch((err: BusinessError) => {
           Logger.error(TAG, `[error][releaseImageSource]${err.message}`);
         });
       });
     } catch (err) {
       Logger.error(TAG, `GetMediaContentSync failed. Cause code: ${err.code}, message: ${err.message}`);
     }
   }
   ```

   调用自定义windowSize()方法，计算出当前组件的宽度this.componentWidth和高度this.componentHeight。

   最后，调用自定义evaluateOffsetRange()方法，在图片缩放后，计算出图片在四个方向上的边界值：具体包括最大水平偏移量this.maxOffsetX、最小水平偏移量this.minOffsetX、最大垂直偏移量this.maxOffsetY以及最小垂直偏移量this.minOffsetY。

   ```typescript
   // Get window size.
   windowSize(): void {
     const uiContext: UIContext | undefined = getUIContext();
     const context: common.Context | undefined = uiContext?.getHostContext();
     if (!context) {
       return;
     }
     window.getLastWindow(context).then((window: window.Window) => {
       try {
         const currentUIContext: UIContext | undefined = getUIContext();
         this.componentWidth = currentUIContext?.px2vp(window.getWindowProperties().windowRect.width) ?? 0;
         this.componentHeight = currentUIContext?.px2vp(window.getWindowProperties().windowRect.height) ?? 0;
       } catch (err) {
         Logger.error(TAG, `GetWindowProperties failed. Cause code: ${err.code}, message: ${err.message}`);
       }
     }).catch((err: BusinessError) => {
       Logger.error(TAG, `GetLastWindow failed. Cause code: ${err.code}, message: ${err.message}`);
     });
   }

   // ...

   // Calculate the range of the picture boundary.
   evaluateOffsetRange(): void {
     // Calculate the actual display size of the scaled image.
     let scaledImageWidth = this.imageWidth * this.curScale;
     let scaledImageHeight = this.imageHeight * this.curScale;

     // Calculation of X-axis boundaries
     if (scaledImageWidth > this.componentWidth) {
       // If the width of the picture exceeds the width of the screen, you can move it left and right.
       let maxXOffset = (scaledImageWidth - this.componentWidth) / 2;
       this.maxOffsetX = maxXOffset;
       this.minOffsetX = -maxXOffset;
     } else {
       // The width of the image does not exceed the width of the screen.
       // It should be centered and no X-axis offset is allowed.
       this.maxOffsetX = 0;
       this.minOffsetX = 0;
     }

     // Y-axis boundary calculation
     if (scaledImageHeight > this.componentHeight) {
       // If the image height exceeds the screen height, it can be scrolled up and down.
       let maxYOffset = (scaledImageHeight - this.componentHeight) / 2;
       this.maxOffsetY = maxYOffset;
       this.minOffsetY = -maxYOffset;
     } else {
       // The height of the image does not exceed the height of the screen.
       // It should be centered and no Y-axis offset is allowed.
       this.maxOffsetY = 0;
       this.minOffsetY = 0;
     }
   }
   ```
2. 图片在滑动或缩放过程中，一旦触及边界，便会触发pictureBoundaryRestriction()方法进行判断。若图片抵达最上方边界，则立即将当前Y方向的偏移位置this.curOffsetY设置为该方向的最大偏移值this.maxOffsetY，以此实现对边界的有效限制。同样的逻辑也适用于其他三个方向：当图片到达最下方、最左侧或最右侧边界时，也会相应地调整其偏移位置，确保图片始终在规定的范围内活动。

   当图片滑动至左边界或右边界时，将this.isDisableSwipe设置为false；此时，Swiper组件将激活滑动切换功能，允许用户切换图片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/gjevCKzZQXeVGIJodoZZzw/en-us_image_0000003600081905.gif?HW-CC-KV=V1&HW-CC-Date=20261229T025652Z&HW-CC-Expire=31536000000&HW-CC-Sign=D40FBD27087F9631AEFFEDDDD413DE664219E360BFF10AA8F7E89FE24AC547C9 "Click to enlarge")

   ```typescript
   // Picture Boundary Restriction
   pictureBoundaryRestriction(): void {
     // X-axis boundary restriction
     if (this.curOffsetX > this.maxOffsetX) {
       this.curOffsetX = this.maxOffsetX;
       this.isDisableSwipe = false;
       this.isArriveBoundary = true;
     } else if (this.curOffsetX < this.minOffsetX) {
       this.curOffsetX = this.minOffsetX;
       this.isDisableSwipe = false;
       this.isArriveBoundary = true;
     } else {
       // The X offset is within the boundary, keep the current state unchanged.
       Logger.info(TAG, 'curOffsetX is within the boundary:', this.curOffsetX);
     }
     // Y-axis boundary limit
     if (this.curOffsetY > this.maxOffsetY) {
       this.curOffsetY = this.maxOffsetY;
     } else if (this.curOffsetY < this.minOffsetY) {
       this.curOffsetY = this.minOffsetY;
     } else {
       // The Y offset is within the boundary, keep the current offset unchanged.
       Logger.info(TAG, 'curOffsetY is within the boundary:', this.curOffsetY);
     }
     // When the image cannot fill the entire screen, force it to be centered.
     let scaledImageWidth = this.imageWidth * this.curScale;
     let scaledImageHeight = this.imageHeight * this.curScale;
     if (scaledImageWidth <= this.componentWidth) {
       // The width of the image does not exceed the screen. Force the X-axis to be centered.
       this.curOffsetX = 0;
     }
     if (scaledImageHeight <= this.componentHeight) {
       // The height of the image does not exceed the screen, and the Y-axis is forced to be centered.
       this.curOffsetY = 0;
     }
   }
   ```

### 实现Swiper组件与滑动手势冲突的解决方案

当Swiper组件与PanGesture()滑动手势事件在同一组件上并发作用时，两者之间的冲突会导致Swiper无法正常切换图片。下面，将详细讲解如何有效解决Swiper组件与滑动手势之间的冲突问题。

**说明** 

* Swiper组件内包含了[PanGesture()](../doccenter-references/api/ts-basic-gestures-pangesture.md#pangesture-1)拖动手势事件，用于滑动轮播子组件。[disableSwipe](../harmonyos-references/ts-container-swiper.md#disableswipe8)属性设为true会取消内部的PanGesture()事件监听。

1. 需要将Swiper组件的disableSwipe属性设置为变量this.isDisableSwipe，即disableSwipe(this.isDisableSwipe)。

   当图片处于默认尺寸，或是已滑动到左右边界之时，应将this.isDisableSwipe的值设定为false；当图片处于放大状态且尚未滑动至左右边界时，应将this.isDisableSwipe的值设定为true。

   ```typescript
   @Builder
   PhotoSwiper() {
     Swiper(this.homeSwipeController) {
       ForEach(this.imgData, (img: Resource, index: number) => {
         ImageItemView({
           imageData: img,
           isOverlay: this.isOverlay,
           imageIndex: index,
           isBehindTopBar: $isImageBehindTopBar,
           isBehindBottomBar: $isImageBehindBottomBar
         })
           .width('100%')
           .height('100%')
       }, (img: Resource, index: number) => JSON.stringify(img) + index)
     }
     // ...
     .disableSwipe(this.isDisableSwipe)
     // ...
   ```
2. 使用PanGesture()接口实现滑动手势控制，其中参数distance需根据变量进行动态设置与判断。具体而言，当this.isDisableSwipe为true时，Swiper组件将禁用滑动切换功能。此时为保持拖动图片的流畅性，需将distance的值设为较小数值（如3）。相反，当this.isDisableSwipe为false时，Swiper组件则启用滑动切换功能。此时为便于用户触发切换，distance的值需适当增大（如50），以优化交互体验。至此，Swiper组件与滑动手势之间的冲突问题便得到解决。

   ```typescript
   PanGesture({ fingers: 1, distance: this.isDisableSwipe ? 3 : 50 })
   ```

## 常见问题

### 在Swiper组件中，当为图片子组件配置了PanGesture()后，Swiper无法正常翻页，该如何解决手势冲突？

通过使用Swiper组件的disableSwipe属性，进行动态赋值，在图片保持默认尺寸或图片在放大状态下已触及边界时，将disableSwipe属性设置为false，从而使得Swiper能够切换图片；当图片处于放大状态且尚未到达边界时，则将disableSwipe属性设为true，此时Swiper不切换图片。

### 将图片放大后，若在拖动图片的过程中，该如何控制其边界，确保图片不会超出显示区域的界限？

如果已经对齐，则不能继续往某个方向拖动。

## 示例代码

* [基于ArkUI实现图片预览功能](https://gitcode.com/harmonyos_samples/PicturePreview)
