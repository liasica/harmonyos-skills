---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/image-transformation
title: 使用PixelMap完成图像变换
breadcrumb: 指南 > 媒体 > Image Kit（图片处理服务） > 图片开发指导(ArkTS) > 图片编辑和处理 > 使用PixelMap完成图像变换
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:15+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:620701b3c2e6d507675c921571a5684007b020340b12a0cd5afc9bcfc0dba5de
---

图片处理指对PixelMap进行相关的操作，如获取图片信息、裁剪、缩放、偏移、旋转、翻转、设置透明度、读写像素数据等。图片处理主要包括图像变换、[位图操作](image-pixelmap-operation.md)，本文介绍图像变换。

## 开发步骤

图像变换相关API的详细介绍请参见[Interface (PixelMap)](../harmonyos-references/arkts-apis-image-pixelmap.md)。

1. 完成[图片解码](image-decoding.md)，获取PixelMap对象。
2. 获取图片信息。

   ```typescript
   // 获取图片大小。
   await this.pixelMap.getImageInfo().then((info: image.ImageInfo) => {
     this.imageInfo = info;
     Logger.info('Image width: ', info.size.width.toString());
     Logger.info('Image height: ', info.size.height.toString());
   }).catch((err: BusinessError) => {
     Logger.error('Failed to obtain the image pixel map information. The error is: ', String(err));
   });
   ```
3. 进行图像变换操作。

   原图：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/aXm3U3CrTm2dXGI3Nm-r1A/zh-cn_image_0000002810364514.jpeg?HW-CC-KV=V1&HW-CC-Date=20261218T232814Z&HW-CC-Expire=31536000000&HW-CC-Sign=C66B05B9564DDB07DA58E6BA0A8463CBCD4F7947E51B4A2160CD759D6EA58B0B)

   * 裁剪

     ```typescript
     const imageInfo = this.pixelMap.getImageInfoSync();
     const cropWidth = Math.min(400, imageInfo.size.width); // 原图宽度小于400时防止裁剪区域超出范围。
     const cropHeight = Math.min(400, imageInfo.size.height); // 原图高度小于400时防止裁剪区域超出范围。
     // x：裁剪起始点横坐标0。
     // y：裁剪起始点纵坐标0。
     // width：原图宽度不小于400时，裁剪宽度400，方向为从左到右（裁剪后的图片宽度为400）。
     // height：原图高度不小于400时，裁剪高度400，方向为从上往下（裁剪后的图片高度为400）。
     this.pixelMap.crop({ x: 0, y: 0, size: { width: cropWidth, height: cropHeight } }).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/vD3yFhrnTzG0Ox8boavDCA/zh-cn_image_0000002838524411.jpeg?HW-CC-KV=V1&HW-CC-Date=20261218T232814Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FFB8269288BC5F794DA17CFAB88C249D7D68E73A39666CF326C2C3131F8E774)
   * 缩放

     ```typescript
     // 宽为原来的0.5倍。
     // 高为原来的0.5倍。
     this.pixelMap.scale(0.5, 0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/zLg4fgWgSKqYNzZwnFX7vQ/zh-cn_image_0000002810524510.jpeg?HW-CC-KV=V1&HW-CC-Date=20261218T232814Z&HW-CC-Expire=31536000000&HW-CC-Sign=5662329B1DDDA7AB94AAE746823B6A1B58120FDD4BDC5063E08E0C72F03D96DD)
   * 平移

     ```typescript
     // 向右平移100像素并向下平移100像素。
     this.pixelMap.translate(100, 100).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/y92Yx6_-TciqAVoGiDxYnA/zh-cn_image_0000002838484443.jpeg?HW-CC-KV=V1&HW-CC-Date=20261218T232814Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AD0B64DFB39B7D52B2E5F4892E507C24958718B3C3E4FCF543D4CF399045634)
   * 旋转

     ```typescript
     // 顺时针旋转90°。
     this.pixelMap.rotate(90).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/0QVxACncRJyKNcyBIT24tQ/zh-cn_image_0000002810364516.jpeg?HW-CC-KV=V1&HW-CC-Date=20261218T232814Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AD5CF5B55720C8209DFAB7FBF04A6CD08C0D939EC73FC62F93ACC013767D692)
   * 翻转

     ```typescript
     // 垂直翻转。
     this.pixelMap.flip(false, true).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/UEBrVZicQUiusGtVFKAdYw/zh-cn_image_0000002838524413.jpeg?HW-CC-KV=V1&HW-CC-Date=20261218T232814Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF480534A9DD52D85C3474D8AE4B41710FC979DAFDAC176BD5D68CAD6980A79A)

     ```typescript
     // 水平翻转。
     this.pixelMap.flip(true, false).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/U4dKTCuSQfaoYiOh--Y3TA/zh-cn_image_0000002810524512.jpeg?HW-CC-KV=V1&HW-CC-Date=20261218T232814Z&HW-CC-Expire=31536000000&HW-CC-Sign=E40064808AD68C70FCE38043E99E43400779D5502E545F09AC0394141FAD723A)
   * 透明度

     ```typescript
     // 将所有像素的透明度改为0.5。
     this.pixelMap.opacity(0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/K5lIOpXSQH6RS0LtsNZvfw/zh-cn_image_0000002838484445.png?HW-CC-KV=V1&HW-CC-Date=20261218T232814Z&HW-CC-Expire=31536000000&HW-CC-Sign=520F58DC827EB344DCB6C52BD48422D37851D74DA2098E1AFBB395E2B66F27BF)
