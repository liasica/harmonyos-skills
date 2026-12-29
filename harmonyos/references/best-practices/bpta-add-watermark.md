---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-add-watermark
title: 水印添加
breadcrumb: 最佳实践 > 行业场景解决方案 > 影音娱乐 > 水印添加
category: best-practices
scraped_at: 2026-12-29T10:56:53+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:372f17511201a485c9df4d8f6da4395ebd19f896d1ef1dcd3e9e78c0a781ac03
---

## 概述

在软件开发中，水印是一种在应用页面、图片或文档中嵌入的标记，它通常采用文字或图案的形式展现。水印通常有以下用途：

* 标识来源：可用于标识应用、各种文件的来源或作者，确保产权的归属。
* 版权保护：可携带版权保护信息，有效防止他人篡改、盗用、非法复制。
* 艺术效果：可作为一种艺术效果，为图片或应用增添独特的风格。

本文通过图文与代码结合的方式，对以下几种常见的水印添加场景进行讲解，旨在让开发者理解水印添加的基本原理以及掌握开发的流程与细节。

* [页面上添加水印](bpta-add-watermark.md#页面上添加水印)
* [图片上添加水印](bpta-add-watermark.md#图片上添加水印)
* [PDF文档添加水印](bpta-add-watermark.md#pdf文档添加水印)

## 页面上添加水印

### 场景描述

某个页面背景上添加水印文字，实现效果图如下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/RiPz2Um6ROKKG8MYIj21yg/en-us_image_0000003600081908.png?HW-CC-KV=V1&HW-CC-Date=20261229T025652Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E144188DFC6CFE11E81C107BCA0B9809B041A6BC76F433A212BC7C67A2122C7)

### 实现原理

**关键技术**

[Canvas](../harmonyos-references/ts-components-canvas-canvas.md)提供画布组件，用于自定义绘制图形。使用[CanvasRenderingContext2D](../harmonyos-references/ts-canvasrenderingcontext2d.md)对象在[Canvas](../harmonyos-references/ts-components-canvas-canvas.md)组件上进行绘制，其中[fillText()](../harmonyos-references/ts-components-canvas-common-method.md#filltext)方法用于绘制文本，[drawImage()](../harmonyos-references/ts-components-canvas-common-method.md#drawimage-1)方法用于图像绘制。

**开发流程**

1. 创建[Canvas](../harmonyos-references/ts-components-canvas-canvas.md)画布，在画布上绘制水印。
2. 使用[Stack](../harmonyos-references/ts-container-stack.md)组件或浮层[overlay](../harmonyos-references/ts-universal-attributes-overlay.md#overlay)属性，将画布与UI页面组件融合显示。

### 开发步骤

1. 封装水印组件

   1.1 创建Canvas组件，监听Canvas.[onReady](../doccenter-references/api/ts-components-canvas-canvas.md#onready)事件，该事件回调在Canvas组件初始化完成时或大小变化时执行，在回调中进行水印绘制draw()方法的执行。并通过设置Canvas组件的[hitTestBehavior](../harmonyos-references/ts-universal-attributes-hit-test-behavior.md#hittestbehavior)属性，使水印组件不影响其他组件的触摸测试，让页面能正常交互。

   ```typescript
   @Component
   export struct Watermark {
     // ...
     private settings: RenderingContextSettings = new RenderingContextSettings(true);
     private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
     build() {
       Canvas(this.context)
         .width('100%')
         .height('100%')
         .hitTestBehavior(HitTestMode.Transparent)
         .onReady(() => this.draw())
     }
   }
   ```

   1.2 实现绘制水印draw()方法。绘制的起点默认为坐标轴的原点（画布的左上角），通过坐标轴的平移及旋转，实现在画布的不同位置、不同角度绘制水印。如果水印有一定旋转角度，想保证第一个水印能完整显示，需要对绘制的起点做平移，平移距离通过旋转角度及水印宽高计算。

   * 旋转角度大于0，由下图可知，水印沿x轴方向平移距离positionX = tan(θ) \* 水印高度，即绘制起点为(positionX, 0)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/orxlEOCYSV-KeSp7haufTQ/en-us_image_0000003600141855.png?HW-CC-KV=V1&HW-CC-Date=20261229T025652Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DDC406AAEA746A908EDFE83D5B64AC5DB7B7F6F9652B95BE8CD6D35460593F3)
   * 旋转角度小于0，由下图可知，水印沿y轴方向平移距离positionY = tan(-θ) \* 水印宽度，即绘制起点为(0, positionY)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/vsS7_YY0QrKcgw-E0gAaog/en-us_image_0000003600201397.png?HW-CC-KV=V1&HW-CC-Date=20261229T025652Z&HW-CC-Expire=31536000000&HW-CC-Sign=598F1C1B4E92EB5C89CD1C7EBF189816FE7B09F357124DEE21BA4EAF5DFFC2CE)

   最终通过CanvasRenderingContext2D.[fillText()](../harmonyos-references/ts-components-canvas-common-method.md#filltext)方法进行水印文字的绘制。

   ```typescript
   @Prop watermarkWidth: number = 120;
   @Prop watermarkHeight: number = 120;
   @Prop watermarkText: string = this.getWatermarkText();
   @Prop rotationAngle: number = -30;
   @Prop fillColor: string | number | CanvasGradient | CanvasPattern = '#10000000';
   @Prop font: string = '16vp';
   @State fillStyleValue: string = '#10000000';
   private darkModeListener: mediaquery.MediaQueryListener | undefined = undefined;

   aboutToAppear(): void {
     this.fillStyleValue = this.getWatermarkFillStyle();
     this.darkModeListener = this.getUIContext().getMediaQuery().matchMediaSync('(dark-mode: true)');
     this.darkModeListener.on('change',()=>{
       this.fillStyleValue = this.getWatermarkFillStyle();
       this.draw();
     });
   }

   aboutToDisappear(): void {
     this.darkModeListener?.off('change');
   }

   getWatermarkFillStyle(): string {
     let fillStyle: string = '#10000000';
     try {
       const context = this.getUIContext().getHostContext() as common.UIAbilityContext;
       const colorValue: number = context.resourceManager.getColorSync($r('app.color.watermark_fill').id);
       fillStyle = '#' + colorValue.toString(16).padStart(8, '0');
     } catch (e) {
       let err = e as BusinessError;
       Logger.error(TAG, `getWatermarkFillStyle failed code=${err.code}, message=${err.message}`);
     }
     return fillStyle;
   }

   draw() {
     // Reset the accumulated transform and clear old content, so repeated draws
     // (e.g. dark mode switch) start from a clean canvas instead of drawing off-screen.
     this.context.resetTransform();
     this.context.clearRect(0, 0, this.context.width, this.context.height);
     const watermarkText: string = this.watermarkText;
     const watermarkWidth: number = this.watermarkWidth;
     const watermarkHeight: number = this.watermarkHeight;
     const rotationAngle: number = this.rotationAngle;
     const angle: number = rotationAngle * Math.PI / 180;
     const positionX: number = rotationAngle > 0 ? watermarkHeight * Math.tan(angle) : 0;
     const positionY: number = rotationAngle > 0 ? 0 : watermarkWidth * Math.tan(-angle);
     this.context.fillStyle = this.fillStyleValue;
     this.context.font = this.font;
     const colCount = Math.ceil(this.context.width / watermarkWidth);
     const rowCount = Math.ceil(this.context.height / watermarkHeight);
     for (let col = 0; col <= colCount; col++) {
       let row = 0;
       for (; row <= rowCount; row++) {
         this.context.rotate(angle);
         this.context.fillText(watermarkText, positionX, positionY);
         this.context.rotate(-angle);
         this.context.translate(0, watermarkHeight);
       }
       this.context.translate(0, -watermarkHeight * row);
       this.context.translate(watermarkWidth, 0);
     }
   }
   ```

   上述代码中，水印颜色支持深浅色适配：绘制颜色通过getWatermarkFillStyle()方法从资源app.color.watermark\_fill中读取（浅色模式为#10000000，深色模式为#10FFFFFF）；并在aboutToAppear()中通过mediaquery监听系统深浅色切换，切换时重新读取颜色并调用draw()方法重绘水印，在aboutToDisappear()中取消监听。
2. 将水印组件与UI页面组件融合显示。

   方式一：使用Stack将水印组件叠加在UI组件上层。

   ```typescript
   Stack({ alignContent: Alignment.Center }) {
     Column() {
       Image($r('app.media.empty'))
         .width($r('app.float.empty_img_width'))
         .height($r('app.float.empty_img_height'))
         // ...
     }
     Watermark({ rotationAngle: 20 })
   }
   ```

   方式二：设置UI组件的overlay属性，使水印组件作为UI组件的浮层显示。注意watermarkBuilder()中嵌套了一层父元素Column，所以需要同时设置Column的[hitTestBehavior](../harmonyos-references/ts-universal-attributes-hit-test-behavior.md#hittestbehavior)属性，使浮层下方页面能正常交互。

   ```typescript
   @Builder
   watermarkBuilder() {
     Column() {
       Watermark()
     }
     .hitTestBehavior(HitTestMode.Transparent)
   }
   ```

**说明** 

如果需要多个页面或应用全局添加水印，可将上述方式二中的watermarkBuilder()封装到一个单独的文件，export出一个全局的watermarkBuilder()。在需要添加水印页面的根节点上添加.overlay绑定watermarkBuilder()即可。

## 图片上添加水印

### 场景描述

保存的图片、拍照生成的图片等场景，需要添加水印。实现效果图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/o1hT88PXRU-iNVfuL4e3tA/en-us_image_0000003600081909.png?HW-CC-KV=V1&HW-CC-Date=20261229T025652Z&HW-CC-Expire=31536000000&HW-CC-Sign=97423745D7F003C01D059202AC8E85D06386A7D8E6FD1042E3945408B2000E2E)

### 实现原理

**关键技术**

[OffscreenCanvas](../harmonyos-references/ts-components-offscreencanvas.md)提供离屏画布，与[Canvas](../harmonyos-references/ts-components-canvas-canvas.md)使用场景区别在于是否需要将画布渲染在屏幕上。使用[OffscreenCanvasRenderingContext2D](../harmonyos-references/ts-offscreencanvasrenderingcontext2d.md)在[OffscreenCanvas](../harmonyos-references/ts-components-offscreencanvas.md)上进行离屏绘制，其中[fillText()](../harmonyos-references/ts-components-canvas-common-method.md#filltext)方法用于绘制文本，[drawImage()](../harmonyos-references/ts-components-canvas-common-method.md#drawimage-1)方法用于图像绘制。

**开发流程**

1. 解析图片得到pixelMap数据。
2. 创建与图片宽高一致的[OffscreenCanvas](../harmonyos-references/ts-components-offscreencanvas.md)离屏画布。
3. 将图片和水印依次绘制到离屏画布上。
4. 获取离屏画布的pixelMap数据。
5. 将pixelMap数据通过保存对话框保存到用户选定的位置。

### 开发步骤

1. 解析图片得到pixelMap数据。

   1.1 使用resourceManager.[getMediaContent()](../harmonyos-references/js-apis-resource-manager.md#getmediacontent9-1)方法获取图片内容，得到ArrayBuffer数据。使用[image.createImageSource()](../harmonyos-references/arkts-apis-image-f.md#imagecreateimagesource9-2)方法创建图片源实例。

   **说明** 

   ImagePixelMap为自定义类型：{ pixelMap: image.PixelMap, width: number, height: number }。

   ```typescript
   async getImagePixelMap(resource: Resource): Promise<ImagePixelMap | undefined> {
     let result: ImagePixelMap | undefined = undefined;
     let imageSource: image.ImageSource | undefined = undefined;
     try {
       const data: Uint8Array =
         await this.getUIContext().getHostContext()?.resourceManager.getMediaContent(resource.id) as Uint8Array;
       const arrayBuffer: ArrayBuffer = data.buffer.slice(data.byteOffset, data.byteLength + data.byteOffset);
       imageSource = image.createImageSource(arrayBuffer);
       result = await imageSource2PixelMap(imageSource);
     } catch (e) {
       let err = e as BusinessError;
       Logger.error(TAG, `failed code=${err.code}, message=${err.message}`);
     } finally {
       if (imageSource !== undefined) {
         imageSource.release().catch((e: BusinessError) => {
           Logger.error(TAG, `release imageSource failed code=${e.code}, message=${e.message}`);
         });
       }
     }
     return result;
   }
   ```

   1.2 使用ImageSource.[getImageInfo()](../harmonyos-references/arkts-apis-image-imagesource.md#getimageinfo-2)方法获取图片宽、高信息，使用ImageSource.[createPixelMap()](../harmonyos-references/arkts-apis-image-imagesource.md#createpixelmap7)方法创建PixelMap对象。

   ```typescript
   export async function imageSource2PixelMap(imageSource: image.ImageSource): Promise<ImagePixelMap> {
     const imageInfo: image.ImageInfo = await imageSource.getImageInfo();
     const height = imageInfo.size.height;
     const width = imageInfo.size.width;
     const options: image.DecodingOptions = {
       editable: true,
       desiredSize: { height, width }
     };
     const pixelMap: PixelMap = await imageSource.createPixelMap(options);
     const result: ImagePixelMap = { pixelMap, width, height };
     return result;
   }
   ```
2. 通过[OffscreenCanvas](../harmonyos-references/ts-components-offscreencanvas.md)离屏画布绘制图片及水印，得到融合水印后的pixelMap数据。

   2.1 创建与图片宽高一致的[OffscreenCanvas](../harmonyos-references/ts-components-offscreencanvas.md)离屏画布，这里注意单位保持一致。

   2.2 使用OffscreenCanvasRenderingContext2D.[drawImage()](../harmonyos-references/ts-components-canvas-common-method.md#drawimage-1)方法将图片绘制到离屏画布上。

   2.3 使用OffscreenCanvasRenderingContext2D.[fillText()](../harmonyos-references/ts-components-canvas-common-method.md#filltext)方法将水印绘制在离屏画布的指定位置。

   2.4 使用OffscreenCanvasRenderingContext2D.[getPixelMap()](../harmonyos-references/ts-components-canvas-common-method.md#getpixelmap)方法以当前离屏画布指定区域内的像素创建PixelMap对象。

   ```typescript
   export function addWatermark(
     imagePixelMap: ImagePixelMap,
     text: string = 'watermark',
     drawWatermark?: (OffscreenContext: OffscreenCanvasRenderingContext2D) => void
   ): image.PixelMap {
     const height = px2vpSafe(imagePixelMap.height);
     const width = px2vpSafe(imagePixelMap.width);
     const offScreenCanvas = new OffscreenCanvas(width, height);
     const offScreenContext = offScreenCanvas.getContext('2d');
     offScreenContext.drawImage(imagePixelMap.pixelMap, 0, 0, width, height);
     if (drawWatermark) {
       drawWatermark(offScreenContext);
     } else {
       let displayWidth: number = 0;
       try {
         displayWidth = display.getDefaultDisplaySync().width;
       } catch (e) {
         let err = e as BusinessError;
         Logger.error(TAG, `failed code=${err.code}, message=${err.message}`);
       }
       const vpWidth = px2vpSafe(displayWidth);
       const imageScale = width / vpWidth;
       offScreenContext.textAlign = 'right';
       offScreenContext.fillStyle = '#A2FFFFFF';
       offScreenContext.font = 12 * imageScale + 'vp';
       const padding = 5 * imageScale;
       offScreenContext.fillText(text, width - padding, height - padding);
     }
     return offScreenContext.getPixelMap(0, 0, width, height);
   }
   ```

   上述代码中的px2vpSafe()为自定义的像素单位换算方法。由于UIContext需要在页面加载完成后才能获取，应用在UIAbility的windowStage.loadContent()回调中，通过AppStorage.setOrCreate('watermark\_uiContext', window.getUIContext())将UIContext保存到AppStorage中。px2vpSafe()优先使用该UIContext进行px2vp换算，当UIContext尚不可用时，回退使用屏幕密度display.getDefaultDisplaySync().densityPixels进行换算。

   ```typescript
   function px2vpSafe(px: number): number {
     const uiContext: UIContext | undefined = AppStorage.get<UIContext>('watermark_uiContext');
     if (uiContext !== undefined) {
       return uiContext.px2vp(px);
     }
     try {
       return px / display.getDefaultDisplaySync().densityPixels;
     } catch (e) {
       const err = e as BusinessError;
       Logger.error(TAG, `px2vpSafe failed code=${err.code}, message=${err.message}`);
       return px;
     }
   }
   ```
3. 将添加水印后得到的pixelMap数据通过保存对话框保存到用户选定的位置。

   先使用[packToData()](../doccenter-references/api/arkts-apis-image-imagepacker.md#packtodata13)方法将pixelMap打包为PNG数据并写入应用临时目录下的临时文件，再通过[fileUri.getUriFromPath()](../doccenter-references/api/js-apis-file-fileuri.md#fileurigeturifrompath)方法获取临时文件URI，然后使用[showAssetsCreationDialog()](../doccenter-references/api/arkts-apis-photoaccesshelper-photoaccesshelper.md#showassetscreationdialog12)方法拉起保存对话框，由用户选择保存位置并得到目标文件URI，最后将临时文件内容复制到目标文件中。

   ```typescript
   export async function saveToFileWithDialog(pixelMap: image.PixelMap, context: Context): Promise<boolean> {
     let tempPath: string = '';
     try {
       const imagePacker = image.createImagePacker();
       const imageBuffer: ArrayBuffer = await imagePacker.packToData(pixelMap, {
         format: 'image/png',
         quality: IMAGE_PACK_QUALITY
       });
       await imagePacker.release();
       tempPath = context.tempDir + '/watermark.png';
       let tempFile: fileIo.File | undefined = undefined;
       try {
         tempFile = fileIo.openSync(tempPath,
           fileIo.OpenMode.READ_WRITE | fileIo.OpenMode.CREATE | fileIo.OpenMode.TRUNC);
         fileIo.writeSync(tempFile.fd, imageBuffer);
       } finally {
         if (tempFile !== undefined) {
           fileIo.closeSync(tempFile);
         }
       }
       const srcUri: string = fileUri.getUriFromPath(tempPath);
       const phAccessHelper = photoAccessHelper.getPhotoAccessHelper(context);
       const photoCreationConfigs: photoAccessHelper.PhotoCreationConfig[] = [{
         fileNameExtension: 'png',
         photoType: photoAccessHelper.PhotoType.IMAGE
       }];
       const desFileUris: string[] =
         await phAccessHelper.showAssetsCreationDialog([srcUri], photoCreationConfigs);
       if (desFileUris.length === 0) {
         Logger.error(TAG, 'saveToFileWithDialog canceled by user');
         return false;
       }
       let srcFile: fileIo.File | undefined = undefined;
       let desFile: fileIo.File | undefined = undefined;
       try {
         srcFile = fileIo.openSync(srcUri, fileIo.OpenMode.READ_ONLY);
         desFile = fileIo.openSync(desFileUris[0], fileIo.OpenMode.READ_WRITE);
         fileIo.copyFileSync(srcFile.fd, desFile.fd);
       } finally {
         if (srcFile !== undefined) {
           fileIo.closeSync(srcFile);
         }
         if (desFile !== undefined) {
           fileIo.closeSync(desFile);
         }
       }
       return true;
     } catch (err) {
       const error = err as BusinessError;
       Logger.error(TAG, `saveToFileWithDialog failed code=${error.code}, message=${error.message}`);
       return false;
     }
   }
   ```

   **说明** 

   使用showAssetsCreationDialog()让用户确认保存位置，无需申请媒体库写入权限；用户取消保存时方法返回false，页面可根据返回值进行相应提示。IMAGE\_PACK\_QUALITY为自定义常量，表示图片打包质量，取值为100。

## PDF文档添加水印

### 场景描述

在PDF预览页面单击添加水印按钮，生成带水印的PDF文档，并显示在预览页面中，效果图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/25UkSMjZTPaOU19_p5ICng/en-us_image_0000003600141856.png?HW-CC-KV=V1&HW-CC-Date=20261229T025652Z&HW-CC-Expire=31536000000&HW-CC-Sign=30F0F22E332706BB5BA8C4E8EE2932BF3BB3EF03B4F667FEFFEDA07B74919CB8)

### 实现原理

**关键技术**

pdfService模块（参考[pdfService（PDF服务）](../harmonyos-references/pdf-arkts-pdfservice.md)）为应用提供统一管理PDF页面的页眉页脚、水印、背景、批注、书签的能力。[TextWatermarkInfo](../harmonyos-references/pdf-arkts-pdfservice.md#textwatermarkinfo)类和[ImageWatermarkInfo](../harmonyos-references/pdf-arkts-pdfservice.md#imagewatermarkinfo)类分别提供创建文本水印和图片水印的能力。[PdfDocument](../harmonyos-references/pdf-arkts-pdfservice.md#pdfdocument)类提供与文档相关能力，其中[addWatermark()](../harmonyos-references/pdf-arkts-pdfservice.md#addwatermark)方法用于添加水印。

**开发流程**

1. 将应用侧PDF文件写入沙箱中。
2. 使用pdfService模块相关API（参考[pdfService（PDF服务）](../harmonyos-references/pdf-arkts-pdfservice.md)）加载指定沙箱路径的PDF并添加水印。

### 开发步骤

1. 使用[getRawFileContentSync()](../harmonyos-references/js-apis-resource-manager.md#getrawfilecontentsync10)方法获取resource/rawfile目录下的PDF文件内容，使用[writeSync()](../harmonyos-references/js-apis-file-fs.md#writesync10)方法写入沙箱中。

   ```typescript
   savePdfToSandbox(): string {
     const filePath = this.getPdfSandboxPath();
     try {
       fileIo.accessSync(filePath);
       const content: Uint8Array =
         this.getUIContext().getHostContext()?.resourceManager.getRawFileContentSync('watermark.pdf') as Uint8Array;
       const file = fileIo.openSync(filePath,
         fileIo.OpenMode.WRITE_ONLY | fileIo.OpenMode.CREATE | fileIo.OpenMode.TRUNC);
       fileIo.writeSync(file.fd, content.buffer);
       fileIo.closeSync(file.fd);
     } catch (e) {
       let err = e as BusinessError;
       Logger.error(TAG, `savePdfToSandbox failed code=${err.code}, message=${err.message}`);
     }
     return filePath;
   }
   ```
2. 使用[PdfController](../harmonyos-references/pdf-arkts-pdfviewmanage.md#pdfcontroller)控制器中的[loadDocument()](../harmonyos-references/pdf-arkts-pdfservice.md#loaddocument)方法通过沙箱路径加载文件，显示到PDF预览组件PdfView（参考[PdfView（PDF预览组件）](../harmonyos-references/pdf-arkts-pdfview-component.md)）中。

   ```typescript
   private controller: pdfViewManager.PdfController = new pdfViewManager.PdfController();
   // ...
   aboutToAppear(): void {
     const filePath = this.savePdfToSandbox();
     this.controller.loadDocument(filePath);
     if (this.isPC) {
       /*
        * PC has no system status bar overlay, so full-screen immersion is not applied;
        * the fold gesture and blur effect are the same as on other devices, driven by touch.
        */
       return;
     }
     /*
      * Non-PC devices use unified full-screen immersion (phones and foldables in expanded /
      * large-screen split mode): content extends under the status bar and navigation bar,
      * and the page avoids them itself.
      */
     this.setImmersiveLayout(true, () => {
       if (this.pageDisposed) {
         return;
       }
       this.immersiveActive = true;
       this.loadAvoidHeights();
       AppStorage.setOrCreate('watermark_pdfImmersiveActive', true);
     });
   }

   /*
    * Foldable single-screen / large-screen hot switch: keep the immersive layout and only
    * reload the avoid-area heights (the status bar/navigation bar heights may differ between
    * the two screens).
    */
   onSplitChange(): void {
     if (this.isPC) {
       return;
     }
     this.loadAvoidHeights();
   }

   aboutToDisappear(): void {
     AppStorage.setOrCreate('watermark_pdfPageActive', false);
     this.pageDisposed = true;
     try {
       this.controller.releaseDocument();
     } catch (e) {
       let err = e as BusinessError;
       Logger.error(TAG, `releaseDocument failed code=${err.code}, message=${err.message}`);
     }
     if (this.isPC) {
       return;
     }
     this.immersiveActive = false;
     AppStorage.setOrCreate('watermark_pdfImmersiveActive', false);
     this.setImmersiveLayout(false);
   }

   /*
    * Restore the non-full-screen layout before popping, so the home page is not rendered
    * with full-screen geometry at the moment of the window switch and misplaced as a whole.
    */
   private navigateBack(): void {
     if (this.isPC || this.isSplit || !this.immersiveActive) {
       this.pathStack.pop();
       return;
     }
     this.immersiveActive = false;
     AppStorage.setOrCreate('watermark_pdfImmersiveActive', false);
     this.setImmersiveLayout(false, () => {
       this.topAvoidHeight = 0;
       this.bottomAvoidHeight = 0;
       this.pathStack.pop();
     });
   }

   private setImmersiveLayout(enable: boolean, onSettled?: () => void): void {
     try {
       window.getLastWindow(this.getUIContext().getHostContext()).then((win: window.Window) => {
         win.setWindowLayoutFullScreen(enable).then(() => {
           if (onSettled !== undefined) {
             onSettled();
           }
         }).catch((e: BusinessError) => {
           Logger.error(TAG, `setWindowLayoutFullScreen(${enable}) failed code=${e.code}, message=${e.message}`);
           if (onSettled !== undefined) {
             onSettled();
           }
         });
       }).catch((e: BusinessError) => {
         Logger.error(TAG, `getLastWindow failed code=${e.code}, message=${e.message}`);
         if (onSettled !== undefined) {
           onSettled();
         }
       });
     } catch (error) {
       const err = error as BusinessError;
       Logger.error(TAG, `setWindowLayoutFullScreen failed code=${err.code}, message=${err.message}`);
       if (onSettled !== undefined) {
         onSettled();
       }
     }
   }

   private loadAvoidHeights(): void {
     try {
       window.getLastWindow(this.getUIContext().getHostContext()).then((win: window.Window) => {
         const systemArea: window.AvoidArea = win.getWindowAvoidArea(window.AvoidAreaType.TYPE_SYSTEM);
         this.topAvoidHeight = this.getUIContext().px2vp(systemArea.topRect.height);
         const indicatorArea: window.AvoidArea =
           win.getWindowAvoidArea(window.AvoidAreaType.TYPE_NAVIGATION_INDICATOR);
         this.bottomAvoidHeight = this.getUIContext().px2vp(indicatorArea.bottomRect.height);
       }).catch((error: BusinessError) => {
         Logger.error(TAG, `getLastWindow failed code=${error.code}, message=${error.message}`);
       });
     } catch (error) {
       const err = error as BusinessError;
       Logger.error(TAG, `getLastWindow failed code=${err.code}, message=${err.message}`);
     }
   }
   updatePcGap(contentWidth: number): void {
     if (!this.isPC) {
       return;
     }
     const gap: number = (contentWidth - Constants.PDF_CARD_MAX_WIDTH) / 2;
     this.pcGap = Math.min(Constants.PDF_CARD_GAP_MAX, Math.max(Constants.PC_CONTENT_SIDE_PADDING, gap));
   }

   /*
    * Collapsed-state foreground color progress: follows the fold gesture continuously,
    * consistent across devices.
    */
   private getCollapseProgress(): number {
     return this.scrollCollapse;
   }

   /*
    * Total header collapse distance: status bar + NavBar top margin + NavBar height + the
    * 32 gap between content and title; on PC the custom title bar height is the baseline.
    */
   private getHeaderCollapseDistance(): number {
     if (this.isPC) {
       return this.pcTitleBarHeight + Constants.PC_TITLE_BAR_BOTTOM_SPACING +
         HEADER_NAV_HEIGHT + HEADER_CONTENT_GAP;
     }
     return this.topAvoidHeight + HEADER_NAV_TOP_PADDING + HEADER_NAV_HEIGHT + HEADER_CONTENT_GAP;
   }

   /*
    * When not collapsed, the content sits below the title bar (keeping a 32 gap); after
    * swiping up to collapse it moves to the top, consistent across devices.
    */
   private getContentTopPadding(): number {
     return (1 - this.scrollCollapse) * this.getHeaderCollapseDistance();
   }

   /*
    * PC keyboard/mouse/touchpad: wheel, two-finger swipe up and touch swipe share the same
    * fold logic (axis values are positive when scrolling up).
    */
   private handleAxisEvent(event: AxisEvent): void {
     if (!this.isPC) {
       return;
     }
     const vertical: number = event.getVerticalAxisValue();
     if (vertical === 0) {
       return;
     }
     const distance: number = this.getHeaderCollapseDistance();
     if (distance <= 0) {
       return;
     }
     /*
      * Axis values report vertical scrolling in vp: accumulate continuously in proportion
      * to the fold distance, the same fold progress as the touch swipe.
      */
     let progress: number = this.scrollCollapse + vertical / distance;
     if (progress < 0) {
       progress = 0;
     }
     if (progress > 1) {
       progress = 1;
     }
     this.scrollCollapse = progress;
     this.titleBlurRadius = progress * TITLE_GRADIENT_BLUR_MAX_RADIUS;
   }
   // ...
   build() {
     // ...
     }
     .hideTitleBar(true)
     .backgroundColor($r('app.color.page_background_color'))
     .onBackPressed(() => {
       this.navigateBack();
       return true;
     })
     .onReady((ctx: NavDestinationContext) => {
       this.pathStack = ctx.pathStack;
       const param = ctx.pathInfo.param as NavTitleParam;
       this.pageTitle = param?.title ?? '';
     })
     .onShown(() => {
       AppStorage.setOrCreate('watermark_pdfPageActive', true);
     })
     .onHidden(() => {
       AppStorage.setOrCreate('watermark_pdfPageActive', false);
     })
   }
   ```
3. 通过文本水印类TextWatermarkInfo创建水印对象，设置水印内容、字体、颜色、位置等相关属性；图片水印对象通过ImageWatermarkInfo创建。

   ```typescript
   getWatermarkInfo() {
     const watermarkInfo: pdfService.TextWatermarkInfo = new pdfService.TextWatermarkInfo();
     watermarkInfo.watermarkType = pdfService.WatermarkType.WATERMARK_TEXT;
     watermarkInfo.content = 'This is Watermark';
     watermarkInfo.textSize = WATERMARK_TEXT_SIZE;
     watermarkInfo.textColor = WATERMARK_TEXT_COLOR;
     watermarkInfo.rotation = WATERMARK_ROTATION;
     watermarkInfo.opacity = WATERMARK_OPACITY;
     return watermarkInfo;
   }
   ```

   **说明** 

   其中WATERMARK\_TEXT\_SIZE、WATERMARK\_TEXT\_COLOR、WATERMARK\_ROTATION、WATERMARK\_OPACITY为页面中定义的常量，取值分别为32、200、45、0.3。
4. 通过PDF文档类PdfDocument创建文档对象，使用文档对象的loadDocument()方法加载文档，addWatermark()方法添加水印、[saveDocument()](../harmonyos-references/pdf-arkts-pdfservice.md#savedocument)方法将添加水印后的文档保存到沙箱中，最后调用[releaseDocument()](../harmonyos-references/pdf-arkts-pdfservice.md#releasedocument)方法释放文档资源。

   ```typescript
   addWatermark() {
     const filePath = this.getPdfSandboxPath();
     let pdfDocument: pdfService.PdfDocument = new pdfService.PdfDocument();
     try {
       pdfDocument.loadDocument(filePath);
       pdfDocument.addWatermark(this.getWatermarkInfo(), 0, pdfDocument.getPageCount() - 1, true, true);
       const watermarkFilePath = this.getAddedWatermarkPdfSandboxPath();
       pdfDocument.saveDocument(watermarkFilePath);
       this.showInPdfView(watermarkFilePath);
     } catch (e) {
       let err = e as BusinessError;
       Logger.error(TAG, `addWatermark failed code=${err.code}, message=${err.message}`);
     } finally {
       pdfDocument.releaseDocument();
     }
   }
   ```
5. 将沙箱中添加水印后的文档加载到PDF预览器中。

   ```typescript
   async showInPdfView(filePath: string) {
     this.hasWatermark = true;
     // release before reload avoid crash.
     this.controller.releaseDocument();
     await this.controller.loadDocument(filePath);
     this.controller.setPageFit(pdfService.PageFit.FIT_WIDTH);
   }
   ```

## 示例代码

* [实现添加水印功能](https://gitcode.com/harmonyos_samples/watermark)
