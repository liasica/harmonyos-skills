---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/image-kit-faq-0003
title: 图片数据转换裁剪与黑白处理常见问题
breadcrumb: FAQ > 媒体开发 > 拍照和图片 > 图片处理（Image） > 常见问题 > 图片数据转换裁剪与黑白处理常见问题
category: harmonyos-faqs
scraped_at: 2026-12-17T09:27:29+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:d48d6bf0b8ef62e38080fa5d6b54f7ff0843e267301dbfafef3fb74c3172dda2
---

**Q：如何实现PixelMap和base64的相互转换？**

**A**：PixelMap是无压缩的位图对象，包含像素数据以及基本的图片信息（如图片尺寸、像素密度、像素格式等）。

Base64编码是一种将二进制数据转换为ASCII字符串的编码方式，用于存储、传输。一般不会对PixelMap做Base64编码，而是将PixelMap编码成Uint8Array后，再对文件的二进制数据进行Base64编码。

* PixelMap文件转Base64：
  1. 将PixelMap编码成ArrayBuffer数据：需要通过ImagePacker的packToData方法从PixelMap对象中获取到ArrayBuffer类型数据。需要注意，使用ImagePacker对PixelMap进行编码，得到的图片文件和原始图片文件不能保证完全一致，这是因为编码算法、编码参数不同都会导致文件存在差异。如：原始图片文件在最初编码时设置的quality参数仅为80甚至更低，使用ImagePacker编码时将quality设为100，就会导致图片文件体积明显增大。
  2. 从ArrayBuffer数据获取到Uint8Array类型数据：直接通过ArrayBuffer数据new出Uint8Array类型数据即可，例如：let uint8buffer = new Uint8Array(arrayBuffer)，其中arraybuffer为原始ArrayBuffer类型数据，uint8buffer为获取到的Uint8Array类型数据。
  3. 将ArrayBuffer数据转换成Base64类型：HarmonyOS的util工具函数提供了Base64Helper类，Base64Helper类中的encodeToStringSync方法可以将Uint8Array转换为Base64编码。如果要保证Base64编码后的结果仍能够解码成原始的图片文件，请直接使用Base64Helper类进行二进制数据转换操作，避免增加图片编解码相关操作。
* Base64转PixelMap文件：
  1. 将Base64类型数据解析成ArrayBuffer类型：同样的，可以通过Base64Helper类中的decodeSync方法可以将Base64数据解析成Uint8Array类型数据。
  2. 将Uint8Array类型数据转换成ArrayBuffer数据：可以通过slice方法从Uint8Array数据获取到ArrayBuffer数据，例如：const arraybuffer: ArrayBuffer = uint8array.buffer.slice(0)，其中uint8buffer为原始Uint8Array类型数据，arraybuffer为获取到的ArrayBuffer类型数据。
  3. 将ArrayBuffer数据转换成PixelMap类型：可以通过ImageSource实现ArrayBuffer数据到PixelMap类型的转化。首先通过Image模块的createImageSource方法从ArrayBuffer中构造出ImageSource实例，然后通过ImageSource的createPixelMap方法解码出PixelMap类型数据。

参考链接：[图片编码](../harmonyos-guides/image-encoding-arts.md)、[图片解码](../harmonyos-guides/image-decoding-arts.md)、[Base64Helper](../harmonyos-references/js-apis-util.md#base64helper9)。

**Q：如何对相册图片进行编辑裁剪？**

**A**：可以通过[图片处理](../harmonyos-references/js-apis-image.md)模块的[pixelMap](../harmonyos-references/arkts-apis-image-pixelmap.md)方法对图片进行编辑裁剪。

其中包括但不限于：

* [pixelMap.crop](../harmonyos-references/arkts-apis-image-pixelmap.md#crop9)方法，可以根据输入的尺寸对图片进行裁剪。
* [pixelMap.opacity](../harmonyos-references/arkts-apis-image-pixelmap.md#opacity9)方法，可以通过设置透明比率对图片设置透明效果。
* [pixelMap.scale](../harmonyos-references/arkts-apis-image-pixelmap.md#scale9)方法，可以根据输入的宽高对图片进行缩放。
* [pixelMap.rotate](../harmonyos-references/arkts-apis-image-pixelmap.md#rotate9)方法，可以根据输入的角度对图片进行旋转。
* [pixelMap.flip](../harmonyos-references/arkts-apis-image-pixelmap.md#flip9)方法，可以根据输入的条件对图片进行翻转。

以下示例代码为[pixelMap.crop](../harmonyos-references/arkts-apis-image-pixelmap.md#crop9)图片裁剪方法的使用：

```ts
// Crop 4:3
class RegionItem {
  /**
   * width coordinate.
   */
  x: number;

  /**
   * height coordinate.
   */
  y: number;

  constructor(x: number, y: number) {
    this.x = x;
    this.y = y;
  }
}

export async function cropCommon(pixelMap: PixelMap, cropWidth: number, cropHeight: number, cropPosition: RegionItem) {
  pixelMap.crop({
    size: {
      width: cropWidth,
      height: cropHeight
    },
    x: cropPosition.x,
    y: cropPosition.y
  });
}

// Pass in three parameters: image. PixelMap, image width, and image height. After obtaining the cropped image width and height,
// pass the parameters into the cropCommon method
export async function banner(pixelMap: PixelMap, width: number, height: number) {
  if (width <= height) {
    const cropWidth = width;
    const cropHeight = Math.floor(width * 0.75);
    const cropPosition = new RegionItem(0, Math.floor((height - cropHeight) / 2));
    cropCommon(pixelMap, cropWidth, cropHeight, cropPosition);
    return;
  }
  if (width * 0.75 >= height) {
    const cropWidth = Math.floor(height / 0.75);
    const cropHeight = height;
    const cropPosition = new RegionItem(Math.floor((width - cropWidth) / 2), 0);
    cropCommon(pixelMap, cropWidth, cropHeight, cropPosition);
    return;
  }
  const cropWidth = width;
  const cropHeight = Math.floor(width * 0.75);
  const cropPosition = new RegionItem(0, Math.floor((height - cropHeight) / 2));
  cropCommon(pixelMap, cropWidth, cropHeight, cropPosition);
}
```

**Q：对于深度BPP为1，或深度BPP为8的图片数据ArrayBuffer，应该如何转为图片显示？**

**A：**使用图片数据创建PixelMap对象可使用[image.createPixelMap](../harmonyos-references/arkts-apis-image-f.md#imagecreatepixelmap8)，常用的深度BPP与图片像素的关系如下所示。

| BPP | 说明 | 输出格式 |
| --- | --- | --- |
| 1 | 二值图（黑白图） | 每个像素用1位表示是黑色还是白色 |
| 8 | 灰度图 | 灰度图像，每个像素用8位表示，可表示256种灰度。 |
| 24 | RGB彩色图 | RGB 真彩色，每个像素用24位表示（8位红色+8位绿色+8位蓝色），可表示1677万种颜色，是目前最常见的图像格式之一。 |
| 32 | ARGB彩色图 | RGB真彩色加上Alpha通道（透明度），每个像素用32位表示，可以实现半透明效果。 |

将不同深度的图像数据转换为PixelMap，为了保证图片正常显示，需要确定图像数据宽度的准确性，将图像二进制数据ImageData保存在文件中并引用。参考如下。

```ts
import { image } from '@kit.ImageKit';
import { buffer } from '@kit.ArkTS';
import { imageData } from '../common/ImageData';

function convertBitmapArrayToPixels(readBuffer: ArrayBuffer, width: number, height: number, bpp: number) {
  let byteBuffer: Uint8Array = new Uint8Array(readBuffer);
  let byteBufferTemp: Uint8Array = new Uint8Array(new ArrayBuffer(readBuffer.byteLength));
  // 二值化黑白图，每个比特表示像素是黑色还是白色
  if (bpp == 1) {
    byteBufferTemp = new Uint8Array(new ArrayBuffer(byteBuffer.byteLength * 8 * 4));
    for (let index = 0; index < byteBuffer.length; index++) {
      for (let i = 0; i < 8; i++) {
        let value: number = (byteBuffer[index] >> (7 - i)) & 0x00000001;
        if (value == 1) {
          byteBufferTemp[(index * 8 + i) * 4] = 255;
          byteBufferTemp[(index * 8 + i) * 4 + 1] = 255;
          byteBufferTemp[(index * 8 + i) * 4 + 2] = 255;
          byteBufferTemp[(index * 8 + i) * 4 + 3] = 255;
        } else {
          byteBufferTemp[(index * 8 + i) * 4] = 0;
          byteBufferTemp[(index * 8 + i) * 4 + 1] = 0;
          byteBufferTemp[(index * 8 + i) * 4 + 2] = 0;
          byteBufferTemp[(index * 8 + i) * 4 + 3] = 255;
        }

      }
    }
  }
  // 灰度化灰度图，每个字节表示像素的灰度值
  if (bpp == 8) {
    byteBufferTemp = new Uint8Array(new ArrayBuffer(readBuffer.byteLength * 4));
    for (let index = 0; index < byteBuffer.length; index++) {
      let value = byteBuffer[index];
      byteBufferTemp[index * 4] = value;
      byteBufferTemp[index * 4 + 1] = value;
      byteBufferTemp[index * 4 + 2] = value;
      byteBufferTemp[index * 4 + 3] = 255;
    }
  }
  // RGB彩色图，每三个字节表示像素的rgb颜色
  if (bpp == 24) {
    byteBufferTemp = new Uint8Array(new ArrayBuffer(4 * byteBuffer.byteLength / 3));
    for (let i = 0; i < byteBuffer.length / 3; i++) {
      byteBufferTemp[i * 4] = byteBuffer[i * 3];
      byteBufferTemp[i * 4 + 1] = byteBuffer[i * 3 + 1];
      byteBufferTemp[i * 4 + 2] = byteBuffer[i * 3 + 2];
      byteBufferTemp[i * 4 + 3] = 255;
    }
  }
  let color: ArrayBuffer = byteBufferTemp.buffer as ArrayBuffer;
  let opts: image.InitializationOptions = { editable: true, pixelFormat: 3, size: { height: height, width: width } };
  let pixelMapTemp: image.PixelMap = image.createPixelMapSync(color, opts);
  return pixelMapTemp;
}

@Entry
@Component
struct BppPixelMapPage {
  @State pixelMapTemp: image.PixelMap | undefined = undefined;

  build() {
    Column() {
      Image(this.pixelMapTemp)
        .objectFit(ImageFit.Contain)
        .width('49%')
        .height(240);
      Button('读取图片')
        .width(150)
        .onClick(() => {
          // 文章图片数据仅作为示例，需要保证传入图片的宽高属性准确，否则会导致崩溃
          this.pixelMapTemp = convertBitmapArrayToPixels(buffer.from(imageData).buffer, 787, 1146, 8);
        });
    }
    .height('100%')
    .width('100%');
  }
}
```

加载显示不同深度的图片数据，可参考以下步骤：

1. 获取图片二进制数据，并写入缓冲区。
2. 根据深度（BPP）不同，采取对应的像素数据处理。
3. 将处理完成的像素数据通过image.createPixelMap创建新的PixelMap实例并展示。需要注意的是，创建PixelMap需要确保图片宽高属性正确，当宽高属性错误时，会因为跨距问题导致图像出现斜条纹。

**Q：图片处理过程中，某些场景需要将拍摄的图片进行黑白处理形成艺术性照片，如何将图片进行黑白处理、灰度处理、彩色处理？**

**A：**图片处理步骤如下：

1. 获取图片的像素数据（RGBA格式）。
2. 遍历每个像素，根据需求修改RGB值。
3. 将处理后的数据重新渲染为图片。

对于灰度图像效果，也可以使用[图像效果](../harmonyos-references/ts-universal-attributes-image-effect.md)中的[grayscale](../harmonyos-references/ts-universal-attributes-image-effect.md#grayscale18)为组件添加灰度效果，示例如下。

```ts
import { image } from '@kit.ImageKit';
import { common } from '@kit.AbilityKit';

// 获取图片ArrayBuffer（示例函数）
async function getImageArrayBuffer(context: common.Context): Promise<ArrayBuffer> {
  // 这里以资源文件为例，实际可以是网络或沙箱路径
  const resourceManager = context.resourceManager;
  const imageData = await resourceManager.getMediaContent($r('app.media.example').id);
  return imageData.buffer;
}

// 像素处理函数
async function processImageData(context: common.Context, mode: 'gray' | 'bw'): Promise<image.PixelMap> {
  // 1.获取原始ArrayBuffer
  const arrayBuffer = await getImageArrayBuffer(context);

  // 2.创建ImageSource
  const imageSource = image.createImageSource(arrayBuffer);

  // 3.创建解码选项
  const decodingOptions: image.DecodingOptions = {
    desiredSize: { width: 500, height: 500 } // 按需调整尺寸
  };

  // 4.解码获取PixelMap
  const pixelMap = await imageSource.createPixelMap(decodingOptions);
  const imageInfo = await pixelMap.getImageInfo();

  // 5.读取像素数据
  const buffer = new ArrayBuffer(1024000);
  await pixelMap.readPixelsToBuffer(buffer);
  const data = new Uint8Array(buffer);

  // 6.处理像素数据
  const processPixel = (() => {
    switch (mode) {
      case 'gray':
        return (r: number, g: number, b: number) => {
          const gray = 0.299 * r + 0.587 * g + 0.114 * b;
          return [gray, gray, gray];
        };
      case 'bw':
        return (r: number, g: number, b: number) => {
          const gray = 0.299 * r + 0.587 * g + 0.114 * b;
          const bw = gray > 128 ? 255 : 0;
          return [bw, bw, bw];
        };
      default:
        return (r: number, g: number, b: number) => [r, g, b];
    }
  })();

  // 7.遍历并修改像素
  for (let i = 0; i < data.length; i += 4) {
    const r = data[i];
    const g = data[i + 1];
    const b = data[i + 2];

    const result = processPixel(r, g, b);
    const nr = result[0];
    const ng = result[1];
    const nb = result[2];

    data[i] = nr; // R
    data[i + 1] = ng; // G
    data[i + 2] = nb; // B
    // Alpha通道保持不变(data[i+3])
  }

  // 8.创建新PixelMap
  return image.createPixelMap(data.buffer, {
    size: { width: imageInfo.size.width, height: imageInfo.size.height },
    pixelFormat: image.PixelMapFormat.RGBA_8888,
    alphaType: image.AlphaType.PREMUL
  });
}

// UI组件使用示例
@Entry
@Component
struct ImageToGrayOrBlack {
  @State grayImage: PixelMap | null = null;
  @State bwImage: PixelMap | null = null;

  aboutToAppear() {
    let context = this.getUIContext().getHostContext() as common.UIAbilityContext;

    processImageData(context, 'gray').then((gray) => {
      this.grayImage = gray;
    });

    processImageData(context, 'bw').then((bw) => {
      this.bwImage = bw;
    });
  }

  build() {
    Column() {
      // 彩色图片
      Image($r('app.media.example'))
        .width(200)
        .height(200)
        .margin(10);

      // 灰度图片
      Row() {
        Image(this.grayImage)
          .width(200)
          .height(200)
          .margin(10);
        Image($r('app.media.example'))
          .width(200)
          .height(200)
          .margin(10)
          .grayscale(1);
      };

      // 黑白图片
      Image(this.bwImage)
        .width(200)
        .height(200)
        .margin(10);
    };
  }
}
```

* 原始图片数据通常为RGBA格式，即每个像素由4个字节组成（红、绿、蓝、透明度）。
* 灰度效果通常使用加权平均法（心理学公式）将RGB转换为灰度值：

  ```ts
  const gray = 0.299 * r + 0.587 * g + 0.114 * b;
  return [gray, gray, gray];
  ```
* 黑白效果需要将灰度值与一个阈值比较，大于阈值则为白色（RGB值皆为255），小于等于阈值则为黑色（RGB值皆为0）。阈值可以取固定值（如128）或根据图片动态计算：

  ```ts
  const gray = 0.299 * r + 0.587 * g + 0.114 * b;
  const bw = gray > 128 ? 255 : 0;
  return [bw, bw, bw];
  ```
