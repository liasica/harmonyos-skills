---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkgraphics2d-kit-faq-0003
title: Canvas图片加载绘制转换导出常见问题
breadcrumb: FAQ > 图形开发 > 2D图形（ArkGraphics 2D） > 常见问题 > Canvas图片加载绘制转换导出常见问题
category: harmonyos-faqs
scraped_at: 2026-12-25T08:08:04+08:00
doc_updated_at: 2026-12-24
content_hash: sha256:84647655b6b69155683152c1e34c4993755b8fa8bbbbf6cf10a8ef40a17ec109
---

**Q：如何在Canvas上绘制项目资源中的图片，并调整其大小以铺满整个画布？**

**A：**具体步骤如下：

1. 调用getMediaContentSync接口获取图像数据，并通过图像解码机制将其转换为PixelMap实例。
2. 利用drawImage方法将PixelMap图像绘制至Canvas画布；当图像的原始尺寸与画布尺寸完全匹配时，图像将被完整填充画布区域。

   ```ts
   import { image } from '@kit.ImageKit';

   const canvas_width = 400;
   const canvas_heigth = canvas_width / 2;

   @Entry
   @Component
   export struct Index1 {
     private settings: RenderingContextSettings = new RenderingContextSettings(true);
     private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
     private contextFull: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
     async drawImage() {
       // 获取媒体内容（这里是启动图标）
       const fileData: Uint8Array =
         this.getUIContext().getHostContext()?.resourceManager.getMediaContentSync($r('app.media.startIcon').id) as Uint8Array;
       // 将文件数据转换为缓冲区
       const buffer = fileData.buffer;
       // 创建图像源对象
       const imageSource: image.ImageSource = image.createImageSource(buffer);
       // 设置解码选项
       let opts: image.DecodingOptions = {
         // 是否可编辑
         editable: true,
         // 目标大小
         desiredSize: {
           height: 400,
           width: 400
         }
       };
       // 创建像素映射对象
       const pixelMap: image.PixelMap = await imageSource.createPixelMap(opts);
       // 完整绘制：参数对应绘制区域左上角在x/y轴的位置
       this.context.drawImage(pixelMap, 100, 0);
       // 拉伸绘制：参数对应绘制区域左上角在x/y轴的位置以及绘制区域的宽度和高度
       this.contextFull.drawImage(pixelMap, 0, 0, canvas_width, canvas_heigth);
     }
     build() {
       Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Start }) {
         Canvas(this.context)
           .backgroundColor('#F5DC62')
           .height('30%');
         Row().height('30%');
         Canvas(this.contextFull)
           .backgroundColor('#F5DC62')
           .onReady(() => {
             this.drawImage();
           })
           .width(canvas_width)
           .height(canvas_heigth);
       };
     }
   }
   ```

**Q：如何将Canvas绘制的图片转换为Base64字符串？**

**A：**具体步骤如下：

1. 使用packToData接口将PixelMap转换为ArrayBuffer格式的二进制数据。
2. 使用Uint8Array接口创建一个指向该ArrayBuffer的视图，从而获得一个无符号整数数组。
3. 通过Base64Helper的encodeToStringSync接口，将该Uint8Array编码为Base64格式的字符串。

   ```ts
   import { image } from '@kit.ImageKit';
   import { util } from '@kit.ArkTS';

   @Entry
   @Component
   struct Index2 {
     private settings: RenderingContextSettings = new RenderingContextSettings(true);
     private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
     @State picBase64: string = '';
     // PixelMap转base64实现代码
     async pixelToBase64(data: PixelMap): Promise<string> {
       const imagePackerApi: image.ImagePacker = image.createImagePacker();
       let packOpts: image.PackingOption = { format: 'image/png', quality: 100 };
       try {
         let readBuffer: ArrayBuffer = await imagePackerApi.packToData(data, packOpts);
         let bufferArr = new Uint8Array(readBuffer);
         let help = new util.Base64Helper;
         let base = help.encodeToStringSync(bufferArr);
         return base;
       } catch (err) {
         return '';
       }
     }

     build() {
       Scroll() {
         Column() {
           Canvas(this.context)
             .width(300)
             .height(300)
             .backgroundColor('#ffffff')
             .onReady(() => {
               let grad = this.context.createConicGradient(0, 50, 80);
               grad.addColorStop(0.0, '#ff0000');
               grad.addColorStop(0.5, '#ffffff');
               grad.addColorStop(1.0, '#00ff00');
               this.context.fillStyle = grad;
               this.context.fillRect(0, 30, 100, 100);
             });
           // 显示base64字符串
           Text(this.picBase64);
           // 将base64字符串显示为图片
           if (this.picBase64 != '') {
             Image('data:image/png;base64,' + this.picBase64);
           }
           Button('获取图片数据Base64')
             .onClick(async () => {
               let width = this.context.width;
               let height = this.context.height;
               let pixelmap = this.context.getPixelMap(0, 0, width, height);
               let str = await this.pixelToBase64(pixelmap);
               this.picBase64 = str;
             });
         };
       }
       .width('100%')
       .height('100%');
     }
   }
   ```

**Q：如何将Canvas绘制的图片导出为PNG格式并保存至设备相册？**

**A：**具体步骤如下：

1. 使用OffscreenCanvas创建一个离屏渲染的画布，并获取其绘图上下文，用于绘制图像。
2. 通过getPixelMap方法获取指定区域的像素数据，生成PixelMap对象。
3. 利用ImagePacker中的packToData方法，将像素数据编码为PNG格式，确保未绘制区域保持透明。
4. 通过文件管理接口创建并打开一个新文件，将生成的PNG图片数据写入该文件，完成后关闭文件。
5. 调用showAssetsCreationDialog以获取相册保存权限的URI，然后将沙箱目录中的图片写入设备相册。

   ```ts
   import { image } from '@kit.ImageKit';
   import { fileIo, fileUri, ReadOptions, WriteOptions } from '@kit.CoreFileKit';
   import { photoAccessHelper } from '@kit.MediaLibraryKit';

   @Entry
   @Component
   export struct Index3 {
     message: string = 'hello world!';
     private settings: RenderingContextSettings = new RenderingContextSettings(true);
     private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
     private offCanvas: OffscreenCanvas = new OffscreenCanvas(300, 300);
     private offContext?: OffscreenCanvasRenderingContext2D;

     build() {
       Column() {
         Canvas(this.context)
           .height(300)
           .width('100%')
           .onReady(() => {
             this.offContext = this.offCanvas.getContext('2d', this.settings);
             this.offContext.fillStyle = 'rgb(255,0,0)';
             this.offContext.fillRect(0, 0, this.context.width, this.context.height);
             this.offContext.fillStyle = 'rgb(255,255,255)';
             this.offContext.font = '60px sans-serif';
             this.offContext.textAlign = 'start';
             this.offContext.textBaseline = 'top';
             this.offContext.fillText(this.message, 100, 100);
             this.context.transferFromImageBitmap(this.offCanvas.transferToImageBitmap());
           });

         Button('保存图片')
           .onClick(() => {
             this.onSave();
           });
       }
       .alignItems(HorizontalAlign.Center);
     }

     async onSave() {
       if (this.offContext) {
         const pixelMap: image.PixelMap =
           this.offContext.getPixelMap(0, 0, 300, 300);
         const imagePackerApi = image.createImagePacker();
         // 此处支持jpg、jpeg等格式
         const buffer = await imagePackerApi.packToData(pixelMap, { format: 'image/png', quality: 100 });
         const filePath = this.getUIContext().getHostContext()?.filesDir + `/${(new Date).getTime()}.png`;
         try {
           const file = fileIo.openSync(filePath, fileIo.OpenMode.READ_WRITE | fileIo.OpenMode.CREATE);
           fileIo.writeSync(file.fd, buffer);
           fileIo.closeSync(file.fd);
           const config: photoAccessHelper.PhotoCreationConfig[] = [];
           config.push({
             fileNameExtension: 'png',
             photoType: photoAccessHelper.PhotoType.IMAGE,
           });
           const phAccessHelper = photoAccessHelper.getPhotoAccessHelper(this.getUIContext().getHostContext());
           const srcUri = [fileUri.getUriFromPath(filePath)];
           const desUris = await phAccessHelper.showAssetsCreationDialog(srcUri, config);
           this.copyToPhoto(filePath, desUris[0]);

         } catch (error) {
           console.error(JSON.stringify(error));
         }
       }
     }

     // 保存到指定路径
     copyToPhoto(srcFilePath: string, destFilePath: string) {
       const srcFile = fileIo.openSync(srcFilePath, fileIo.OpenMode.READ_WRITE | fileIo.OpenMode.CREATE);
       const destFile = fileIo.openSync(destFilePath, fileIo.OpenMode.READ_WRITE | fileIo.OpenMode.CREATE);
       // 读取源文件内容并写入至目的文件
       const stat = fileIo.statSync(srcFilePath);
       const bufSize = stat.size;
       let readSize = 0;
       const buf = new ArrayBuffer(bufSize);
       const readOptions: ReadOptions = {
         offset: readSize,
         length: bufSize
       };
       let readLen = fileIo.readSync(srcFile.fd, buf, readOptions);
       while (readLen > 0) {
         readSize += readLen;
         let writeOptions: WriteOptions = {
           length: readLen
         };
         fileIo.writeSync(destFile.fd, buf, writeOptions);
         readOptions.offset = readSize;
         readLen = fileIo.readSync(srcFile.fd, buf, readOptions);
       }
       // 关闭文件
       fileIo.closeSync(srcFile);
       fileIo.closeSync(destFile);
     }
   }
   ```

**Q：ImageBitmap如何加载不同来源的图片？例如引用资源文件夹的图片$r('app.media.icon')等路径无法正常渲染显示，该如何解决？**

**A：**ImageBitmap对象仅接受实际文件路径（如“ets/common/test.jpg”），因为/resource资源目录在编译时会被打包进应用中，其中的资源并没有实际路径，所以对于放在/resources资源目录下的图片需要使用resourceManager将图片创建为可操作的PixelMap对象。

* 对于本地路径图片，可直接将图片路径地址传入ImageBitmap中，参考如下：

  ```ts
  let img: ImageBitmap = new ImageBitmap('common/image/testImage.jpg'); // testImage.jpg仅供参考使用，开发者可替换为实际使用图片
  ```
* 对于资源目录（/resource）下的图片，需要通过图片解码将其转化为新的PixelMap实例再加载到ImageBitmap中，参考代码如下：

  ```ts
  getImageBitmapByMediaResource(context: Context, resource: Resource) {
    let fileData: Uint8Array = context.resourceManager.getMediaContentSync(resource.id);
    let imageSource: image.ImageSource = image.createImageSource(fileData.buffer);
    let options: image.DecodingOptions = { editable: true, desiredPixelFormat: image.PixelMapFormat.RGBA_8888 };
    let pixelMap: image.PixelMap = imageSource.createPixelMapSync(options);
    return new ImageBitmap(pixelMap);
  }
  ```
* 对于沙箱路径图片，保存后存放于haps中（如/data/storage/el2/base/haps/entry/files/img.png），不能直接用于ImageBitmap渲染处理，需要获取到图片沙箱路径后，使用图片编解码将其转为ImageBitmap对象，使用Canvas加载ImageBitmap示例如下：

  ```ts
  getImageBitmapByLocalFile(filePath: string) {
    const imageSource: image.ImageSource = image.createImageSource(filePath);
    const pixelMap: image.PixelMap = imageSource.createPixelMapSync();
    return new ImageBitmap(pixelMap);
  }
  ```

* 对于相册路径图片（如file://media/Photo/5/IMG\_1750126638\_004/test.jpg）可以直接使用ImageBitmap加载路径使用。
* 对于网络路径图片，ImageBitmap不支持直接加载，需要通过网络请求下载图片并存放于沙箱中，最后使用沙箱路径渲染加载ImageBitmap的方式实现，参考[下载网络资源文件至应用文件目录](../harmonyos-guides/app-file-upload-download.md#下载网络资源文件至应用文件目录)。

ImageBitmap加载本地路径图片、资源目录图片、沙箱路径图片三种场景的完整demo如下：

```ts
import { image } from '@kit.ImageKit';
import { common } from '@kit.AbilityKit';
import fs from '@ohos.file.fs';
import { resourceManager } from '@kit.LocalizationKit';

@Entry
@Component
struct Index {
  // 用来配置CanvasRenderingContext2D对象的参数，包括是否开启抗锯齿，true表明开启抗锯齿。
  private settings: RenderingContextSettings = new RenderingContextSettings(true);
  // 用来创建CanvasRenderingContext2D对象，通过在canvas中调用CanvasRenderingContext2D对象来绘制。
  private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
  // testImage.jpg需要替换为本地资源文件
  private imageFileName: string = 'testImage.jpg';

  // 将media目录下的图片文件复制到沙箱目录
  mediaImageFileToLocalFile(fileName: Resource) {
    let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    const resourceMgr: resourceManager.ResourceManager = context.resourceManager;
    let buff = resourceMgr.getMediaContentSync(fileName.id);
    let localFileUri: string = context.filesDir + '/' + this.imageFileName;
    let file: fs.File | null = null;
    try {
      file = fs.openSync(localFileUri, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
      fs.writeSync(file.fd, buff.buffer);
      console.info('file path is :', file.path);
    } catch (e) {
      console.error('fs.openSync failed error is : ', JSON.stringify(e));
    } finally {
      if (file !== null) {
        fs.closeSync(file);
      }
    }
  }

  // 将media目录下面的图片转化为ImageBitmap
  getImageBitmapByMediaResource(context: Context, resource: Resource) {
    let fileData: Uint8Array = context.resourceManager.getMediaContentSync(resource.id);
    let imageSource: image.ImageSource = image.createImageSource(fileData.buffer);
    let options: image.DecodingOptions = { editable: true, desiredPixelFormat: image.PixelMapFormat.RGBA_8888 };
    let pixelMap: image.PixelMap = imageSource.createPixelMapSync(options);
    return new ImageBitmap(pixelMap);
  }

  // 将沙箱目录下的图片转化为ImageBitmap
  getImageBitmapByLocalFile(filePath: string) {
    const imageSource: image.ImageSource = image.createImageSource(filePath);
    const pixelMap: image.PixelMap = imageSource.createPixelMapSync();
    return new ImageBitmap(pixelMap);
  }

  aboutToAppear(): void {
    this.mediaImageFileToLocalFile($r('app.media.testImage')); // testImage仅供参考使用，开发者可替换为实际使用图片
  }

  build() {
    Column() {
      Text('ImageBitmap加载三种不同来源的图片')
        .margin({ top: 10 })
        .fontSize(20);
      Canvas(this.context)
        .width('80%')
        .height('100%')
        .onReady(async () => {
          // 加载工程目录ets/common/image下面的图片
          let img: ImageBitmap = new ImageBitmap('common/image/testImage.jpg'); // testImage.jpg仅供参考使用，开发者可替换为实际使用图片
          this.context.font = 'normal normal 60px sans-serif';
          this.context.fillText('common', 120, 15);
          this.context.drawImage(img, 0, 25);
          // 资源目录（/resource）下的图片
          let imageBitmap1 =
            this.getImageBitmapByMediaResource(this.getUIContext().getHostContext() as common.UIAbilityContext,
              $r('app.media.testImage')); // testImage仅供参考使用，开发者可替换为实际使用图片
          this.context.fillText('resource', 120, 130);
          this.context.drawImage(imageBitmap1, 0, 140);
          // 沙箱路径的图片
          let uiContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
          let filePath = uiContext.filesDir + '/' + this.imageFileName;
          let imageBitmap2 = this.getImageBitmapByLocalFile(filePath);
          this.context.fillText('沙箱路径', 120, 250);
          this.context.drawImage(imageBitmap2, 0, 260);
        });
    }
    .height('100%')
    .width('100%');
  }
}
```
