---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/image-transformation
title: 使用PixelMap完成图像变换
breadcrumb: 指南 > 媒体 > Image Kit（图片处理服务） > 图片开发指导(ArkTS) > 图片编辑和处理 > 使用PixelMap完成图像变换
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:12+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:2a22e121c43c4292ac0d878b63043f83a6a9d618d9b17585858aac8588596256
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/BmhCv_u_TfyO0E9h9Y0A2A/zh-cn_image_0000002840625515.jpeg?HW-CC-KV=V1&HW-CC-Date=20261225T000012Z&HW-CC-Expire=31536000000&HW-CC-Sign=643C32C84AF801D4BD1E85E9EA1E2F62D557B5905D7CD77B0A29E898A2927E26)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/efzRKATsSW2xfGZIOx4bcw/zh-cn_image_0000002812585658.jpeg?HW-CC-KV=V1&HW-CC-Date=20261225T000012Z&HW-CC-Expire=31536000000&HW-CC-Sign=518B6F6A383E07818B7F00C6700C25B6EC568D3DC87FFF7F07BF1FFAB67D7D03)
   * 缩放

     ```typescript
     // 宽为原来的0.5倍。
     // 高为原来的0.5倍。
     this.pixelMap.scale(0.5, 0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/R9MjxfJoS2-wbFvVKu8YKw/zh-cn_image_0000002812745662.jpeg?HW-CC-KV=V1&HW-CC-Date=20261225T000012Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5DCD4C118D76DC22DA68A9B1C26D429512FDE063FC6247DFFEBEDAC7E407E78)
   * 平移

     ```typescript
     // 向右平移100像素并向下平移100像素。
     this.pixelMap.translate(100, 100).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/GZHAzuXpT6eWRYaTtyr8jw/zh-cn_image_0000002840745505.jpeg?HW-CC-KV=V1&HW-CC-Date=20261225T000012Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC124354886E8E33DF6555273C31EAF5534D721A46B9FB6EF48895B1DC4CCEE6)
   * 旋转

     ```typescript
     // 顺时针旋转90°。
     this.pixelMap.rotate(90).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/sA9jxRcRQMCWvuQg8bCa6g/zh-cn_image_0000002840625517.jpeg?HW-CC-KV=V1&HW-CC-Date=20261225T000012Z&HW-CC-Expire=31536000000&HW-CC-Sign=36BE4EE66D76EF1F968914396B9C3B3226A353F1BE0A0B3113869FA89065A55D)
   * 翻转

     ```typescript
     // 垂直翻转。
     this.pixelMap.flip(false, true).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/ZnbGBSk5QV-o9yV6-dr0jw/zh-cn_image_0000002812585660.jpeg?HW-CC-KV=V1&HW-CC-Date=20261225T000012Z&HW-CC-Expire=31536000000&HW-CC-Sign=C82F2F6C0AD00D90E925DDFC4C6DC1E2D6420CA17321601259C7477305DFD953)

     ```typescript
     // 水平翻转。
     this.pixelMap.flip(true, false).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/Pt5tnjfhTtm__HAnHq7EWg/zh-cn_image_0000002812745664.jpeg?HW-CC-KV=V1&HW-CC-Date=20261225T000012Z&HW-CC-Expire=31536000000&HW-CC-Sign=B32367A1FFF0D500D9F28201DD642CF66D87EDB38646E9C61D7385DBDF1CEA60)
   * 透明度

     ```typescript
     // 将所有像素的透明度改为0.5。
     this.pixelMap.opacity(0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/OOiWa4hZQ26sPQbu6OIJyA/zh-cn_image_0000002840745507.png?HW-CC-KV=V1&HW-CC-Date=20261225T000012Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDDFDBB82256204E34956CB3DB47EC367BA3D46EE0751ED49FB0EC78FA88B1D7)
