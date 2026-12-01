---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/image-transformation
title: 使用PixelMap完成图像变换
breadcrumb: 指南 > 媒体 > Image Kit（图片处理服务） > 图片开发指导(ArkTS) > 图片编辑和处理 > 使用PixelMap完成图像变换
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:14+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:6022afc1af03e9577eb7dad66b3a23a42c511ec800976bf5ad4a0f384f76363c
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/r9H9Me-LRQCh4HU3dXAiVA/zh-cn_image_0000002826632221.jpeg?HW-CC-KV=V1&HW-CC-Date=20261201T092014Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD88AF6F130A9598A36529E9D3C9F4095B2F4A6F99641D092C231905357B650E)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/pbbHdDUjQbqIfDiSFAEhoA/zh-cn_image_0000002826512281.jpeg?HW-CC-KV=V1&HW-CC-Date=20261201T092014Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFAC1BD31A45D52E1C1EB1EB32028F3FC5D51CC34760488DBB2C32ED170D0D92)
   * 缩放

     ```typescript
     // 宽为原来的0.5倍。
     // 高为原来的0.5倍。
     this.pixelMap.scale(0.5, 0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/2PUFG6X8QP64TmSLwV7EAg/zh-cn_image_0000002798152284.jpeg?HW-CC-KV=V1&HW-CC-Date=20261201T092014Z&HW-CC-Expire=31536000000&HW-CC-Sign=88EA264AB11BAE100E36B3289310ED6EA0805F46538C4532FC55D8AFE6A65DC2)
   * 平移

     ```typescript
     // 向右平移100像素并向下平移100像素。
     this.pixelMap.translate(100, 100).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/WaDmdHdERSi0FvnLB_cElg/zh-cn_image_0000002797992356.jpeg?HW-CC-KV=V1&HW-CC-Date=20261201T092014Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEA52577036B0AA666A054132DF0934342132285CEEBFCD9BCA4E1B838EE2FA4)
   * 旋转

     ```typescript
     // 顺时针旋转90°。
     this.pixelMap.rotate(90).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/l93rDRrPTpaOkiEM9-My5w/zh-cn_image_0000002826632223.jpeg?HW-CC-KV=V1&HW-CC-Date=20261201T092014Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF140F4DCF9AB7DA1B6681858C93C3C67D8887762933F3F8C760B1BB8A1753C6)
   * 翻转

     ```typescript
     // 垂直翻转。
     this.pixelMap.flip(false, true).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/ikG_0_aTRGeidjWNlUXVcQ/zh-cn_image_0000002826512283.jpeg?HW-CC-KV=V1&HW-CC-Date=20261201T092014Z&HW-CC-Expire=31536000000&HW-CC-Sign=82533D36213EAEF29C827E2C3F9CF9D33DA7CC1F1875934A37DB593C08B3989B)

     ```typescript
     // 水平翻转。
     this.pixelMap.flip(true, false).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/gMqlNEzBSgm_MlHiUCilDg/zh-cn_image_0000002798152286.jpeg?HW-CC-KV=V1&HW-CC-Date=20261201T092014Z&HW-CC-Expire=31536000000&HW-CC-Sign=F75D59FB7CF283826BC0811457E639154FC4C1112E03A5216C81EB581A1E5550)
   * 透明度

     ```typescript
     // 将所有像素的透明度改为0.5。
     this.pixelMap.opacity(0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/x73ttMOhQ-KftqhJ_iD9qQ/zh-cn_image_0000002797992358.png?HW-CC-KV=V1&HW-CC-Date=20261201T092014Z&HW-CC-Expire=31536000000&HW-CC-Sign=59A163C381D0E7ADC8F6708D5FF23E7E1EAE8EB7B5611F7314558DE46DE4108D)
