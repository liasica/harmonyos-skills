---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/image-transformation
title: 使用PixelMap完成图像变换
breadcrumb: 指南 > 媒体 > Image Kit（图片处理服务） > 图片开发指导(ArkTS) > 图片编辑和处理 > 使用PixelMap完成图像变换
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:38+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:f3cd5d6e77f5cfdd72f29d4bec8106c054aa8c291e70773bef6d9c337c0e599c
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/jzeAnL2GQg6r-5mRSFLhcQ/zh-cn_image_0000002843858383.jpeg?HW-CC-KV=V1&HW-CC-Date=20261226T232838Z&HW-CC-Expire=31536000000&HW-CC-Sign=B132F5EF3B0CE30468C2D02A06D8771CA05932888636515A410E53F01E7E07AA)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/nH_5RpUURheW1hnQi-H0zw/zh-cn_image_0000002843778403.jpeg?HW-CC-KV=V1&HW-CC-Date=20261226T232838Z&HW-CC-Expire=31536000000&HW-CC-Sign=71CF5DAA9BF75647918D7905AF3ED0AE3C341447DD9774F4B6AFBC6B6BF52161)
   * 缩放

     ```typescript
     // 宽为原来的0.5倍。
     // 高为原来的0.5倍。
     this.pixelMap.scale(0.5, 0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/idTd0gO1RoWKwG_sywnZaw/zh-cn_image_0000002815738612.jpeg?HW-CC-KV=V1&HW-CC-Date=20261226T232838Z&HW-CC-Expire=31536000000&HW-CC-Sign=A342A6C3AAF1EA93BD2458DDC09A86AE879A5D64668A441FC2BD9B9231728F0D)
   * 平移

     ```typescript
     // 向右平移100像素并向下平移100像素。
     this.pixelMap.translate(100, 100).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/az2R1o9MRYuXeT0EnNMXPg/zh-cn_image_0000002815578642.jpeg?HW-CC-KV=V1&HW-CC-Date=20261226T232838Z&HW-CC-Expire=31536000000&HW-CC-Sign=0393024C6C57A8B1ED3F7D77BCB586C1F0713372F3ED46DF3AA299BBEE9A3FB4)
   * 旋转

     ```typescript
     // 顺时针旋转90°。
     this.pixelMap.rotate(90).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/R-y7iQloSEuE3qbsvvYv9Q/zh-cn_image_0000002843858385.jpeg?HW-CC-KV=V1&HW-CC-Date=20261226T232838Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0A5759CE28F9EEBEEEDE0CE67249634C6A69CD2678FBD5F1F3CADDD28D18A17)
   * 翻转

     ```typescript
     // 垂直翻转。
     this.pixelMap.flip(false, true).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/X4PltU_6RHKZVR0jZMv_fg/zh-cn_image_0000002843778405.jpeg?HW-CC-KV=V1&HW-CC-Date=20261226T232838Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E2906E8EA07878E6952C110123E7A2DADB6D4BF4919584FBD73AAA5BF46AD2D)

     ```typescript
     // 水平翻转。
     this.pixelMap.flip(true, false).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/IeZm3AODR1CwdcMSt3Ct3A/zh-cn_image_0000002815738614.jpeg?HW-CC-KV=V1&HW-CC-Date=20261226T232838Z&HW-CC-Expire=31536000000&HW-CC-Sign=D80708ED73574A9A7B9200F1F0B6E5E84C4043FD12C617661BBBC4E38F67E8D6)
   * 透明度

     ```typescript
     // 将所有像素的透明度改为0.5。
     this.pixelMap.opacity(0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/KPcA0uG3Q9WZCUiF-j93eQ/zh-cn_image_0000002815578644.png?HW-CC-KV=V1&HW-CC-Date=20261226T232838Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA8CC629F4D6AFD8A7DE814A262DA262F5711A441FDD4BD4B40A40CC1AEE4EF2)
