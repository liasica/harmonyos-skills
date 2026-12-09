---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/image-transformation
title: 使用PixelMap完成图像变换
breadcrumb: 指南 > 媒体 > Image Kit（图片处理服务） > 图片开发指导(ArkTS) > 图片编辑和处理 > 使用PixelMap完成图像变换
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:23+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:52fbb01fbc1cd9b1c63e2bf9510719b919a6624df904abc09b8127d5c8ab1c30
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/KU2NPzg3Qcu_V6F3QSLSzg/zh-cn_image_0000002829707623.jpeg?HW-CC-KV=V1&HW-CC-Date=20261209T043822Z&HW-CC-Expire=31536000000&HW-CC-Sign=446FB731A5504CC6925663FAC683E446E029DE077EF332461638A9C8241287D5)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/OvFiwVK7TAOrvoY_pzsTFA/zh-cn_image_0000002829747563.jpeg?HW-CC-KV=V1&HW-CC-Date=20261209T043822Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEE7531AED2357DA2B373F5894341D1045A2679152EA1ACB235AAD0F83DF13B7)
   * 缩放

     ```typescript
     // 宽为原来的0.5倍。
     // 高为原来的0.5倍。
     this.pixelMap.scale(0.5, 0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/PbfNEKlqRNuV2PjXRFrwpQ/zh-cn_image_0000002801307712.jpeg?HW-CC-KV=V1&HW-CC-Date=20261209T043822Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0CB97B6E0EE217EECB4F0BD8BFE068736DFFCB1476156E5D27ABFC8F0FD4C40)
   * 平移

     ```typescript
     // 向右平移100像素并向下平移100像素。
     this.pixelMap.translate(100, 100).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/rrA2qp0FS4ab9wx845629g/zh-cn_image_0000002801147766.jpeg?HW-CC-KV=V1&HW-CC-Date=20261209T043822Z&HW-CC-Expire=31536000000&HW-CC-Sign=758003EA2D8E99C78E41BBDD1D314C5F924F694F5DF217965C69E3F54D53DCEC)
   * 旋转

     ```typescript
     // 顺时针旋转90°。
     this.pixelMap.rotate(90).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/NeVqHTzaR1muuFfXiRvaUw/zh-cn_image_0000002829707625.jpeg?HW-CC-KV=V1&HW-CC-Date=20261209T043822Z&HW-CC-Expire=31536000000&HW-CC-Sign=23ADCEB897F2B21B7DD2E6D47B1D4C0110E1FFD5811F9DE0F1F33834D0C646E9)
   * 翻转

     ```typescript
     // 垂直翻转。
     this.pixelMap.flip(false, true).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/KQ2AwZdqTA-YT7ZnAYQ-MQ/zh-cn_image_0000002829747565.jpeg?HW-CC-KV=V1&HW-CC-Date=20261209T043822Z&HW-CC-Expire=31536000000&HW-CC-Sign=62E9C63F084ED49E8A7736C21CF5412BF03D2E910E6B20E174E968E5B10593B1)

     ```typescript
     // 水平翻转。
     this.pixelMap.flip(true, false).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/u_wN9-e1QKSi2NDLX5NYOw/zh-cn_image_0000002801307714.jpeg?HW-CC-KV=V1&HW-CC-Date=20261209T043822Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC3BD2AB049572AF05121C3A18A6297CAE1B081D3E2BC641386FDCC89F3DC91F)
   * 透明度

     ```typescript
     // 将所有像素的透明度改为0.5。
     this.pixelMap.opacity(0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/D9SpinsqR12ISMLMCPehJw/zh-cn_image_0000002801147768.png?HW-CC-KV=V1&HW-CC-Date=20261209T043822Z&HW-CC-Expire=31536000000&HW-CC-Sign=8750628C07680B24166EAF4DB33AFFD1B2618A532750E1FBBE66CE109C858912)
