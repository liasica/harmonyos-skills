---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/image-kit-faq-0002
title: ArkUI图片数据转换与显示问题排查
breadcrumb: FAQ > 媒体开发 > 拍照和图片 > 图片处理（Image） > 常见问题 > ArkUI图片数据转换与显示问题排查
category: harmonyos-faqs
scraped_at: 2026-12-14T17:04:52+08:00
doc_updated_at: 2026-12-14
content_hash: sha256:173b465b282df2b42554a73182a333c7490e32424866b5954f2e75aca1f6dd11
---

**Q：HarmonyOS中视频流格式转换成的RGB格式的图像文件，如何以图片的形式展示？**

**A**：RGB格式的文件无法直接用Image组件显示，需要使用RGB格式的文件中的数据来创建PixelMap，再使用Image组件来显示，步骤如下：

1. 读取RGB格式的文件中的数据。
2. 图像数据存入到ArrayBuffer中。
3. 设置创建像素的属性，包括透明度、尺寸、缩略值、像素格式和是否可编辑。
4. 通过图像像素数据和像素的属性[image.createPixelMap](../harmonyos-references/arkts-apis-image-f.md#imagecreatepixelmap8-1)创建PixelMap。
5. 使用Image组件显示创建的PixelMap。

```ts
import { resourceManager } from '@kit.LocalizationKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { image } from '@kit.ImageKit';
import { common } from '@kit.AbilityKit';

@Entry
@Component
struct Index {
  @State pixelMap: image.PixelMap | null = null;
  context: Context = this.getUIContext().getHostContext() as common.UIAbilityContext;
  resourceMgr: resourceManager.ResourceManager = this.context.resourceManager;
  openRGB(file: string) {
    // 1、读取RGB格式的文件
    this.resourceMgr.getRawFileContent(file).then((fileData: Uint8Array) => {
      // 2、获取到文件的数据，存储成ArrayBuffer
      const buffer = fileData.buffer.slice(0);
      console.info(`buffer.bytelength:${buffer.byteLength}`);
      // 3、设置创建PixelMap的配置，srcPixelFormat是原数据的格式（即RGB文件的格式），pixelFormat是创建出来的PixelMap格式，size是分辨率
      let opts: image.InitializationOptions = {
        editable: true,
        srcPixelFormat: 4,
        pixelFormat: 3,
        size: { height: 1080, width: 1920 }
      };
      // 4、创建PixelMap
      image.createPixelMap(buffer, opts).then((pixelMap: image.PixelMap) => {
        this.pixelMap = pixelMap;
        console.info('Succeeded in creating pixelmap.');
      }).catch((error: BusinessError) => {
        console.error(`Failed to create pixelmap. code is ${error.code}, message is ${error.message}`);
      });
    }).catch((err: BusinessError) => {
      console.error(`Failed to get RawFileContent,error code:${err.code}`);
    });
  }
  build() {
    RelativeContainer() {
      Column() {
        // 示例文件仅作参考，实际开发请以本地文件为准
        Button('打开RGB').onClick(() => {
          this.openRGB('imageData.rgb');
        })
        // 5、将PixelMap通过Image组件显示出来
        Image(this.pixelMap).objectFit(ImageFit.Contain);
      }
    }
    .height('100%')
    .width('100%')
  }
}
```

**Q：使用BGRA8888的格式创建PixelMap后，将其B和R颜色通道数据互换为RGBA8888格式后打印的像素格式应该为更换后的RGBA8888但仍为BGRA8888。**

**A**：图像的像素数据储存在buffer中，创建PixelMap设置PixelMapFormat时就是指定以什么方式去解析读取像素数据。手动更改buffer里面的数据后没有改变PixelMap去解析buffer的方式，所以仍然是原本的格式，需要重新更改PixelMapFormat去读取数据。

**Q：使用C API的OH\_PixelmapNative\_CreatePixelmap创建PixelMap时，传入RGBA\_8888格式的buffer数据后，为什么新PixelMap的R和B通道被交换？**

**A：**[OH\_PixelmapNative\_CreatePixelmap](../harmonyos-references/capi-pixelmap-native-h.md#oh_pixelmapnative_createpixelmap)传入的像素数据默认按BGRA\_8888格式解析，如果buffer源数据为RGBA\_8888格式，需要通过[OH\_PixelmapInitializationOptions\_SetSrcPixelFormat](../harmonyos-references/capi-pixelmap-native-h.md#oh_pixelmapinitializationoptions_setsrcpixelformat)设置源像素格式为RGBA\_8888。[OH\_PixelmapInitializationOptions\_SetPixelFormat](../harmonyos-references/capi-pixelmap-native-h.md#oh_pixelmapinitializationoptions_setpixelformat)设置的是输出PixelMap的格式，而非源数据的格式。

**Q：通过其他三方库生成的SVG字符串，需要使用Image组件进行加载，如何实现？**

**A**：需要显示的SVG图片样例如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/DY3-9WL1Tq2nILzc59qM9Q/zh-cn_image_0000002760057440.png?HW-CC-KV=V1&HW-CC-Date=20261214T090452Z&HW-CC-Expire=31536000000&HW-CC-Sign=11400CCCF30B73E9955279A7D93421C78985A0D893D4C9AC82CC774081057D3C "单击放大")

首先可以使用[TextEncoder](../harmonyos-references/js-apis-util.md#textencoder)类的[encodeInto](../harmonyos-references/js-apis-util.md#encodeinto9)方法，将SVG字符串转化为Uint8Array类型，然后使用[createImageSource](../harmonyos-references/arkts-apis-image-f.md#imagecreateimagesource9-2)通过buffer创建ImageSource实例，最后使用[createPixelMap](../harmonyos-references/arkts-apis-image-imagesource.md#createpixelmap7)返回结果，参考代码如下：

```ts
import { image } from '@kit.ImageKit';
import { util } from '@kit.ArkTS';

@Entry
@Component
struct Index {
  @State pixelMap: image.PixelMap | undefined = undefined;
  // 将以下内容替换成从三方库得到的SVG字符串
  svgContent = '';

  async uint8ArrayToPixelMap(svg: string): Promise<image.PixelMap> {
    let encoder = new util.TextEncoder();
    const uint8Array = encoder.encodeInto(svg);
    const iconArray: ArrayBuffer = uint8Array.buffer.slice(0);
    let source = image.createImageSource(iconArray);
    const pixelMap = await source.createPixelMap();
    source.release();
    return pixelMap;
  }

  build() {
    Column() {
      Button('点击根据字符串加载SVG图片')
        .onClick(() => {
          this.uint8ArrayToPixelMap(this.svgContent).then((data: PixelMap) => {
            this.pixelMap = data;
          });
        })
        .margin({ top: 30, bottom: 30 })
      Image(this.pixelMap)
        .width('50%').height('50%')
        .alignRules({
          center: { anchor: '__container__', align: VerticalAlign.Center },
          middle: { anchor: '__container__', align: HorizontalAlign.Center }
        })
        .margin({ top: 30, bottom: 30 })
    }
    .height('100%')
    .width('100%')
  }
}
```

**Q：如何将YUV格式图片转换为RGB格式并展示？比如YUV422采样格式，NV16或者YUYV存储格式的YUV图片。**

**A：**展示YUV格式的图片，首先要确认YUV的采样格式，存储格式，以及YUV与RGB的转换公式。将YUV数据转为RGB数据，再将RGB数据编码为pixelMap。比如YUV图片是YUV422采样格式，NV16或者YUYV的存储格式，BT601 full range的转换公式。

1. 将YUV数据转为RGB数据，示例代码如下：

   ```ts
   // nv16数据转为rgba数据
     convertNv16ToRgba(nv16Data: Uint8Array, width: number, height: number): Uint8Array {
       const rgbaData = new Uint8Array(width * height * 4);
       const yPlaneSize = width * height;

       for (let i = 0; i < width * height; i++) {
         const row = Math.floor(i / width);
         const col = i % width;
         // Y分量
         const y = nv16Data[i];
         // UV分量 (NV16水平2:1下采样)
         const uvRow = row;
         const uvCol = Math.floor(col / 2) * 2;
         const uvIndex = yPlaneSize + (uvRow * width) + uvCol;

         let u = 0, v = 0;
         if (col % 2 === 0) {
           u = nv16Data[uvIndex];
           v = nv16Data[uvIndex + 1];
         } else {
           u = nv16Data[uvIndex - 2];
           v = nv16Data[uvIndex - 1];
         }
         // 使用查找表快速转换
         const rgb = this.fastYuvToRgb(y, u, v);
         // 填充RGBA
         const rgbaIndex = i * 4;
         rgbaData[rgbaIndex] = rgb.b;
         rgbaData[rgbaIndex + 1] = rgb.g;
         rgbaData[rgbaIndex + 2] = rgb.r;
         rgbaData[rgbaIndex + 3] = 255;
       }
       return rgbaData;
     }

     // yuyv数据转为rgba数据
     convertYuyvToRgba(yuyvArray: Uint8Array, width: number, height: number): Uint8Array {
       const evenWidth = width % 2 === 0 ? width : width + 1;
       // 创建RGBA缓冲区
       const rgbaBuffer = new ArrayBuffer(evenWidth * height * 4);
       const rgbaArray = new Uint8Array(rgbaBuffer);

       for (let y = 0; y < height; y++) {
         for (let x = 0; x < evenWidth; x += 2) {
           const yuyvIdx = (y * evenWidth + x) * 2;
           // 获取YUYV分量
           const y1 = yuyvArray[yuyvIdx]; // Y1
           const u = yuyvArray[yuyvIdx + 1]; // U
           const y2 = yuyvArray[yuyvIdx + 2]; // Y2
           const v = yuyvArray[yuyvIdx + 3]; // V
           // 转换为RGB
           const rgb1 = this.fastYuvToRgb(y1, u, v);
           const rgb2 = this.fastYuvToRgb(y2, u, v);
           // 填入RGBA数组
           const idx1 = (y * evenWidth + x) * 4;
           const idx2 = (y * evenWidth + x + 1) * 4;
           if (x < width) {
             rgbaArray[idx1] = rgb1.b; // B
             rgbaArray[idx1 + 1] = rgb1.g; // G
             rgbaArray[idx1 + 2] = rgb1.r; // R
             rgbaArray[idx1 + 3] = 255; // A（完全不透明）
           }
           if ((x + 1) < width) {
             rgbaArray[idx2] = rgb2.b;
             rgbaArray[idx2 + 1] = rgb2.g;
             rgbaArray[idx2 + 2] = rgb2.r;
             rgbaArray[idx2 + 3] = 255;
           }
         }
       }
       return rgbaArray;
     }

     /**
      * 快速YUV转RGB (整数运算)
      */
     fastYuvToRgb(y: number, u: number, v: number): rgbInfo {
       // 使用整数运算的近似公式
       const c = y - 16;
       const d = u - 128;
       const e = v - 128;

       // 使用整数运算 (乘以1000避免浮点数运算)
       let r = (1164 * c + 1596 * e) / 1000;
       let g = (1164 * c - 392 * d - 812 * e) / 1000;
       let b = (1164 * c + 2016 * d) / 1000;

       // 限制范围
       r = Math.min(255, Math.max(0, Math.round(r)));
       g = Math.min(255, Math.max(0, Math.round(g)));
       b = Math.min(255, Math.max(0, Math.round(b)));

       return { r, g, b };
     }
   ```
2. 完整示例代码如下：

   ```ts
   import { resourceManager } from '@kit.LocalizationKit';
   import { image } from '@kit.ImageKit';

   export class rgbInfo {
     r: number = 0;
     g: number = 0;
     b: number = 0;
   }

   @Entry
   @Component
   struct YuvTogrba {
     @State pixelMapNv16: PixelMap | undefined = undefined;
     @State pixelMapYuyv: PixelMap | undefined = undefined;
     private context: Context = this.getUIContext().getHostContext() as Context;

     // nv16数据转为rgba数据
     convertNv16ToRgba(nv16Data: Uint8Array, width: number, height: number): Uint8Array {
       const rgbaData = new Uint8Array(width * height * 4);
       const yPlaneSize = width * height;

       for (let i = 0; i < width * height; i++) {
         const row = Math.floor(i / width);
         const col = i % width;
         // Y分量
         const y = nv16Data[i];
         // UV分量 (NV16水平2:1下采样)
         const uvRow = row;
         const uvCol = Math.floor(col / 2) * 2;
         const uvIndex = yPlaneSize + (uvRow * width) + uvCol;

         let u = 0, v = 0;
         if (col % 2 === 0) {
           u = nv16Data[uvIndex];
           v = nv16Data[uvIndex + 1];
         } else {
           u = nv16Data[uvIndex - 2];
           v = nv16Data[uvIndex - 1];
         }
         // 使用查找表快速转换
         const rgb = this.fastYuvToRgb(y, u, v);
         // 填充RGBA
         const rgbaIndex = i * 4;
         rgbaData[rgbaIndex] = rgb.b;
         rgbaData[rgbaIndex + 1] = rgb.g;
         rgbaData[rgbaIndex + 2] = rgb.r;
         rgbaData[rgbaIndex + 3] = 255;
       }
       return rgbaData;
     }

     // yuyv数据转为rgba数据
     convertYuyvToRgba(yuyvArray: Uint8Array, width: number, height: number): Uint8Array {
       const evenWidth = width % 2 === 0 ? width : width + 1;
       // 创建RGBA缓冲区
       const rgbaBuffer = new ArrayBuffer(evenWidth * height * 4);
       const rgbaArray = new Uint8Array(rgbaBuffer);

       for (let y = 0; y < height; y++) {
         for (let x = 0; x < evenWidth; x += 2) {
           const yuyvIdx = (y * evenWidth + x) * 2;
           // 获取YUYV分量
           const y1 = yuyvArray[yuyvIdx]; // Y1
           const u = yuyvArray[yuyvIdx + 1]; // U
           const y2 = yuyvArray[yuyvIdx + 2]; // Y2
           const v = yuyvArray[yuyvIdx + 3]; // V
           // 转换为RGB
           const rgb1 = this.fastYuvToRgb(y1, u, v);
           const rgb2 = this.fastYuvToRgb(y2, u, v);
           // 填入RGBA数组
           const idx1 = (y * evenWidth + x) * 4;
           const idx2 = (y * evenWidth + x + 1) * 4;
           if (x < width) {
             rgbaArray[idx1] = rgb1.b; // B
             rgbaArray[idx1 + 1] = rgb1.g; // G
             rgbaArray[idx1 + 2] = rgb1.r; // R
             rgbaArray[idx1 + 3] = 255; // A（完全不透明）
           }
           if ((x + 1) < width) {
             rgbaArray[idx2] = rgb2.b;
             rgbaArray[idx2 + 1] = rgb2.g;
             rgbaArray[idx2 + 2] = rgb2.r;
             rgbaArray[idx2 + 3] = 255;
           }
         }
       }
       return rgbaArray;
     }

     /**
      * 快速YUV转RGB (整数运算)
      */
     fastYuvToRgb(y: number, u: number, v: number): rgbInfo {
       // 使用整数运算的近似公式
       const c = y - 16;
       const d = u - 128;
       const e = v - 128;

       // 使用整数运算 (乘以1000避免浮点数运算)
       let r = (1164 * c + 1596 * e) / 1000;
       let g = (1164 * c - 392 * d - 812 * e) / 1000;
       let b = (1164 * c + 2016 * d) / 1000;

       // 限制范围
       r = Math.min(255, Math.max(0, Math.round(r)));
       g = Math.min(255, Math.max(0, Math.round(g)));
       b = Math.min(255, Math.max(0, Math.round(b)));

       return { r, g, b };
     }

     build() {
       Row() {
         Column() {
           Row() {
             Column() {
               Image(this.pixelMapNv16)
                 .margin({ bottom: 10 })
                 .width('45%')
                 .height(140)
               Button('nv16转rgba')
                 .onClick(() => {
                   const resourceMgr: resourceManager.ResourceManager = this.context.resourceManager;
                   let rawBuf = resourceMgr.getRawFileContentSync('test_nv16.yuv'); // 需要替换为rawfile目录下实际nv16存储格式的yuv数据
                   let readBuffer = this.convertNv16ToRgba(rawBuf, 550, 400); // 像素宽高要根据实际的yuv数据填写
                   let opts: image.InitializationOptions =
                     { editable: true, pixelFormat: 3, size: { height: 400, width: 550 } }; // 像素宽高要根据实际的yuv数据填写
                   this.pixelMapNv16 = image.createPixelMapSync(readBuffer.buffer, opts);
                 })
             }.margin({ right: 5 })

             Column() {
               Image(this.pixelMapYuyv)
                 .margin({ bottom: 10 })
                 .width('45%')
                 .height(140)
               Button('yuyv转rgba')
                 .onClick(() => {
                   const resourceMgr: resourceManager.ResourceManager = this.context.resourceManager;
                   let rawBuf = resourceMgr.getRawFileContentSync('test_yuyv.yuv'); // 需要替换为rawfile目录下实际yuyv存储格式的yuv数据
                   let readBuffer = this.convertYuyvToRgba(rawBuf, 550, 400); // 像素宽高要根据实际的yuv数据填写
                   let opts: image.InitializationOptions =
                     { editable: true, pixelFormat: 3, size: { height: 400, width: 550 } }; // 像素宽高要根据实际的yuv数据填写
                   this.pixelMapYuyv = image.createPixelMapSync(readBuffer.buffer, opts);
                 })
             }.margin({ left: 5 })
           }
         }.width('100%')
       }.height('100%')
     }
   }
   ```

**Q：使用YUV格式拍照时，拍摄的图片边缘出现固定绿边？**

**A：**YUV拍照出现绿边的原因是处理YUV数据时未正确处理行跨距对齐。当RowStride大于图像实际宽度时，多出的padding数据填充为0，在YUV中对应绿色，因此边缘出现固定绿边。正确做法是在YUV转RGB时使用RowStride进行内存寻址，使用实际宽度进行像素遍历和创建PixelMap。

YUV转RGBA转换函数（考虑RowStride对齐，以BT.709转换矩阵转换）：

```c
// YUV布局：Y分量按rowStride逐行存储，UV交替存储在Y之后
static void YuvToRGBAWithStride(const uint8_t *yuvData, int32_t pixelFormat, uint8_t *rgbaData,
                                uint32_t width, uint32_t height,
                                uint32_t yRowStride, uint32_t uvRowStride)
{
    for (uint32_t row = 0; row < height; row++) {
        for (uint32_t col = 0; col < width; col++) {
            // 使用yRowStride进行内存寻址，使用width进行像素遍历
            uint32_t yIndex = row * yRowStride + col;
            uint32_t uvIndex = (height * yRowStride) + (row / 2) * uvRowStride + (col / 2) * 2;

            int32_t y = yuvData[yIndex];
            int32_t u = 0;
            int32_t v = 0;
            // NV21/NV12的UV分量位置相反，需要区别处理
            if (pixelFormat == PIXEL_FORMAT_NV21) {
                u = yuvData[uvIndex] - 128;
                v = yuvData[uvIndex + 1] - 128;
            } else {
                v = yuvData[uvIndex] - 128;
                u = yuvData[uvIndex + 1] - 128;
            }

            // 以BT.709转换矩阵转换
            int32_t r = y + static_cast<int32_t>(1.5748f * v);
            int32_t g = y - static_cast<int32_t>(0.1873f * u) - static_cast<int32_t>(0.4681f * v);
            int32_t b = y + static_cast<int32_t>(1.8556f * u);

            // 使用实际宽度width计算RGBA索引，而非rowStride
            uint32_t rgbaIndex = (row * width + col) * 4;
            rgbaData[rgbaIndex] = static_cast<uint8_t>(std::clamp(r, 0, 255));
            rgbaData[rgbaIndex + 1] = static_cast<uint8_t>(std::clamp(g, 0, 255));
            rgbaData[rgbaIndex + 2] = static_cast<uint8_t>(std::clamp(b, 0, 255));
            rgbaData[rgbaIndex + 3] = 255;
        }
    }
}
```

完整的YUV拍照回调处理：

```c
void OnYUVPhotoAvailable(Camera_PhotoOutput* photoOutput, OH_PhotoNative* photo)
{
    OH_PictureNative* picture;
    Camera_ErrorCode errCode = OH_PhotoNative_GetUncompressedImage(photo, &picture);
    if (errCode != CAMERA_OK || picture == nullptr) {
        OH_LOG_ERROR(LOG_APP, "OH_PhotoNative_GetUncompressedImage failed: %{public}d", errCode);
        return;
    }

    // 读取主图Pixelmap
    OH_PixelmapNative* mainPixelmap;
    Image_ErrorCode imageErr = OH_PictureNative_GetMainPixelmap(picture, &mainPixelmap);
    if (imageErr != IMAGE_SUCCESS || mainPixelmap == nullptr) {
        OH_LOG_ERROR(LOG_APP, "GetMainPixelmap failed: %{public}d", imageErr);
        return;
    }

    // 获取主图图像像素信息
    OH_Pixelmap_ImageInfo* imageInfo;
    OH_PixelmapImageInfo_Create(&imageInfo);
    OH_PixelmapNative_GetImageInfo(mainPixelmap, imageInfo);

    uint32_t width = 0;
    uint32_t height = 0;
    uint32_t rowStride = 0;
    int32_t pixelFormat = PIXEL_FORMAT::PIXEL_FORMAT_UNKNOWN;
    int32_t alphaType = PIXELMAP_ALPHA_TYPE::PIXELMAP_ALPHA_TYPE_UNKNOWN;

    OH_PixelmapImageInfo_GetWidth(imageInfo, &width);
    OH_PixelmapImageInfo_GetHeight(imageInfo, &height);
    // 获取行跨距，即内存中每行像素所占的空间
    OH_PixelmapImageInfo_GetRowStride(imageInfo, &rowStride);
    OH_PixelmapImageInfo_GetPixelFormat(imageInfo, &pixelFormat);
    OH_PixelmapImageInfo_GetAlphaType(imageInfo, &alphaType);

    // 获取图像像素指针
    void *yuvPixels = nullptr;
    imageErr = OH_PixelmapNative_AccessPixels(mainPixelmap, &yuvPixels);
    if (imageErr != IMAGE_SUCCESS || yuvPixels == nullptr) {
        OH_LOG_ERROR(LOG_APP, "AccessPixels failed: %{public}d", imageErr);
        return;
    }

    // 分配RGBA缓冲区并转换
    size_t rgbaSize = width * height * 4;
    uint8_t *rgbaData = (uint8_t *)malloc(rgbaSize);
    // YUV420中Y行步长通常等于rowStride，UV行步长等于rowStride
    uint32_t yRowStride = rowStride;
    uint32_t uvRowStride = rowStride;
    // 如果rowStride为0，则回退为width
    if (yRowStride == 0) {
        yRowStride = width;
        uvRowStride = width;
    }

    if (pixelFormat == PIXEL_FORMAT_NV21 || pixelFormat == PIXEL_FORMAT_NV12) {
        YuvToRGBAWithStride((const uint8_t *)yuvPixels, pixelFormat, rgbaData,
                            width, height, yRowStride, uvRowStride);
    } else {
        OH_LOG_ERROR(LOG_APP, "Unsupported pixel format: %{public}d", pixelFormat);
        free(rgbaData);
        OH_PixelmapNative_UnaccessPixels(mainPixelmap);
        return;
    }

    OH_PixelmapNative_UnaccessPixels(mainPixelmap);

    // 使用实际宽度width创建PixelMap，而非rowStride
    OH_Pixelmap_InitializationOptions *opts = nullptr;
    OH_PixelmapInitializationOptions_Create(&opts);
    OH_PixelmapInitializationOptions_SetWidth(opts, width);
    OH_PixelmapInitializationOptions_SetHeight(opts, height);
    OH_PixelmapInitializationOptions_SetPixelFormat(opts, pixelFormat);
    OH_PixelmapInitializationOptions_SetAlphaType(opts, alphaType);

    OH_PixelmapNative *rgbaPixelmap = nullptr;
    imageErr = OH_PixelmapNative_CreatePixelmap(rgbaData, rgbaSize, opts, &rgbaPixelmap);
    if (imageErr != IMAGE_SUCCESS || rgbaPixelmap == nullptr) {
        OH_LOG_ERROR(LOG_APP, "CreatePixelmap failed: %{public}d", imageErr);
        free(rgbaData);
        return;
    }

    // 打包为JPEG并保存到文件
    OH_ImagePackerNative *packer = nullptr;
    OH_ImagePackerNative_Create(&packer);
    OH_PackingOptions *packOpts = nullptr;
    OH_PackingOptions_Create(&packOpts);

    Image_MimeType mimeType = {const_cast<char *>(MIME_TYPE_JPEG), strlen(MIME_TYPE_JPEG)};
    OH_PackingOptions_SetMimeType(packOpts, &mimeType);
    OH_PackingOptions_SetQuality(packOpts, 90);

    const char *filePath = "/data/storage/el2/base/files/photo_yuv.jpg";
    int fd = open(filePath, O_RDWR | O_CREAT | O_TRUNC, 0644);
    if (fd < 0) {
        OH_LOG_ERROR(LOG_APP, "open file failed");
        return;
    }
    OH_ImagePackerNative_PackToFileFromPixelmap(packer, packOpts, rgbaPixelmap, fd);
    close(fd);

    // 释放资源
    OH_PixelmapNative_UnaccessPixels(rgbaPixelmap);
    OH_PixelmapImageInfo_Release(imageInfo);
    OH_PixelmapNative_Release(mainPixelmap);
    OH_PictureNative_Release(picture);
    free(rgbaData);
    OH_PixelmapInitializationOptions_Release(opts);
}
```
