---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/image-transformation
title: 使用PixelMap完成图像变换
breadcrumb: 指南 > 媒体 > Image Kit（图片处理服务） > 图片开发指导(ArkTS) > 图片编辑和处理 > 使用PixelMap完成图像变换
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:52+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:0a8681dfc98ec27c660b36d8f0af89e3b9542fbb9b5937cd2d7f4ffe7477a575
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/qAJedCeFQya-9eJ_X4IBMw/zh-cn_image_0000002834385731.jpeg?HW-CC-KV=V1&HW-CC-Date=20261215T145751Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD324222ABA61147073E8E91B14110B0654590251CE9D57CFE5A9C64319C84BD)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/b8e4XENwRBWWz7nqud-MRQ/zh-cn_image_0000002805986040.jpeg?HW-CC-KV=V1&HW-CC-Date=20261215T145751Z&HW-CC-Expire=31536000000&HW-CC-Sign=3287EA15B680EA0B2BEF52430B912BE980F137387B9B7ED9E531394C7DAC85D7)
   * 缩放

     ```typescript
     // 宽为原来的0.5倍。
     // 高为原来的0.5倍。
     this.pixelMap.scale(0.5, 0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/R9bkxVImQuW-4SIuUtdW8A/zh-cn_image_0000002834465723.jpeg?HW-CC-KV=V1&HW-CC-Date=20261215T145751Z&HW-CC-Expire=31536000000&HW-CC-Sign=B215555FC67A3FA7EFA30542FDD47B2382F7160495C59A22CB9B10E82869A3E4)
   * 平移

     ```typescript
     // 向右平移100像素并向下平移100像素。
     this.pixelMap.translate(100, 100).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/ToQhEmGbThu80q0SyYez8A/zh-cn_image_0000002806145972.jpeg?HW-CC-KV=V1&HW-CC-Date=20261215T145751Z&HW-CC-Expire=31536000000&HW-CC-Sign=227A45BA9204E6219A3A9B2D79968830DE9F20EB37DBE94583B86DEC2B1C8D9D)
   * 旋转

     ```typescript
     // 顺时针旋转90°。
     this.pixelMap.rotate(90).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/z6920Q_MSfy4IURjH7Piww/zh-cn_image_0000002834385733.jpeg?HW-CC-KV=V1&HW-CC-Date=20261215T145751Z&HW-CC-Expire=31536000000&HW-CC-Sign=25C771F3F1E1334E95572297D0CAADB8682887D6B1822C323CBC7CDC0DA5DCF9)
   * 翻转

     ```typescript
     // 垂直翻转。
     this.pixelMap.flip(false, true).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/26Hm6PX6TCSIIzXuYWmRlQ/zh-cn_image_0000002805986042.jpeg?HW-CC-KV=V1&HW-CC-Date=20261215T145751Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F764C818BBAD16B84F0EF314C875FC9F36EF71420C49DCC2D70A48DE7DCB1DB)

     ```typescript
     // 水平翻转。
     this.pixelMap.flip(true, false).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/lzFt3y5pSgW6W-ZjVnviHQ/zh-cn_image_0000002834465725.jpeg?HW-CC-KV=V1&HW-CC-Date=20261215T145751Z&HW-CC-Expire=31536000000&HW-CC-Sign=B39FBAFE21D5D4CE89D6731C0D0AF96051BDA6AB8CFC7AEC00C82D50E359884D)
   * 透明度

     ```typescript
     // 将所有像素的透明度改为0.5。
     this.pixelMap.opacity(0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/zUQKZ5yWT62opCKuim7d9A/zh-cn_image_0000002806145974.png?HW-CC-KV=V1&HW-CC-Date=20261215T145751Z&HW-CC-Expire=31536000000&HW-CC-Sign=037A5B6061CEE1DC09B281D293B9DA5AF7C34C86718199326F799D6223BDA3DC)
