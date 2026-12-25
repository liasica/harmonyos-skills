---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-polyline
title: 折线
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 在地图上绘制 > 折线
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:35+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:1101bc09b88cbc63e52f5a24ffc7fd2086ef43a4da8a18f0de7f998b5432dbb6
---

## 场景介绍

本章节将向您介绍如何在地图上绘制折线、设置折线分段颜色、设置折线可渐变、绘制纹理。

折线主要用于展示步行、驾车、骑行等各类导航路线，同时可记录并呈现用户的运动轨迹及历史行程信息。此外，在区域边界标注、距离测量、管网线路布局以及活动路径可视化等场景中也有广泛应用。

5.0.3(15)开始，支持折线绘制纹理功能；26.0.0开始，支持折线添加文字。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/7jXF9LNjQgGxUnl4EtSt6A/zh-cn_image_0000002840626017.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A4BE024ACA1AD4FBD91C9BB1A41A992B5052B415F026603246316F6A3612133 "单击放大")

## 接口说明

添加折线功能主要由[MapPolylineOptions](../harmonyos-references/map-common.md#mappolylineoptions)、[addPolyline](../harmonyos-references/map-map-mapcomponentcontroller.md#addpolyline)和[MapPolyline](../harmonyos-references/map-map-mappolyline.md)提供，更多接口及使用方法请参见[接口文档](../harmonyos-references/map-map-mappolyline.md)。

| 接口名 | 描述 |
| --- | --- |
| [MapPolylineOptions](../harmonyos-references/map-common.md#mappolylineoptions) | 折线参数。 |
| [addPolyline](../harmonyos-references/map-map-mapcomponentcontroller.md#addpolyline)(options: [mapCommon.MapPolylineOptions](../harmonyos-references/map-common.md#mappolylineoptions)): Promise<[MapPolyline](../harmonyos-references/map-map-mappolyline.md)> | 在地图上添加一条折线。 |
| [MapPolyline](../harmonyos-references/map-map-mappolyline.md) | 折线，支持更新和查询相关属性。 |

## 开发步骤

### 添加折线

1. 导入相关模块。

   ```typescript
   import { MapComponent, mapCommon, map } from '@kit.MapKit';
   import { AsyncCallback } from '@kit.BasicServicesKit';
   ```
2. 添加折线，在callback方法中创建初始化参数并新建[MapPolyline](../harmonyos-references/map-map-mappolyline.md)。

   ```typescript
   @Entry
   @Component
   struct MapPolylineDemo {
     // ...
     private mapOptions?: mapCommon.MapOptions;
     private mapController?: map.MapComponentController;
     private callback?: AsyncCallback<map.MapComponentController>;
     private mapPolyline?: map.MapPolyline;

     aboutToAppear(): void {
       // 地图初始化参数
       this.mapOptions = {
         position: {
           target: {
             latitude: 31.98,
             longitude: 118.78
           },
           zoom: 14
         }
       };
       this.callback = async (err, mapController) => {
         if (!err) {
           this.mapController = mapController;

           // polyline初始化参数
           let polylineOption: mapCommon.MapPolylineOptions = {
             points: [
               { longitude: 118.78, latitude: 31.975 },
               { longitude: 118.78, latitude: 31.982 },
               { longitude: 118.79, latitude: 31.985 }
             ],
             clickable: true,
             startCap: mapCommon.CapStyle.BUTT,
             endCap: mapCommon.CapStyle.BUTT,
             geodesic: false,
             jointType: mapCommon.JointType.BEVEL,
             visible: true,
             width: 10,
             zIndex: 10,
             gradient: false
           }
           // 创建polyline
           try {
             this.mapPolyline = await this.mapController.addPolyline(polylineOption);
           } catch (e) {
             console.error(`Failed to create the mapPolyline, code is：${e.code}, message is ${e.message}`);
           }
         } else {
           console.error(`Failed to initialize the map, code is：${err.code}, message is ${err.message}`);
         }
       };
     }

     build() {
       // ...
         Stack() {
           Column() {
             MapComponent({ mapOptions: this.mapOptions, mapCallback: this.callback });
           }.width('100%')
         }.height('100%')

         // ...
     }
   }
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/CAawtU3GQn6ITnFkxic8jQ/zh-cn_image_0000002812586162.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3D802A54564901E898E65D9077F7F901D6B04904197973B387116A46F490834 "单击放大")

### 设置折线分段颜色

方法一：新建折线时在[MapPolylineOptions](../harmonyos-references/map-common.md#mappolylineoptions)的colors属性中设置折线分段颜色值。

```typescript
let polylineOption: mapCommon.MapPolylineOptions = {
  points: [
    { longitude: 118.78, latitude: 31.975 },
    { longitude: 118.78, latitude: 31.982 },
    { longitude: 118.79, latitude: 31.985 }
  ],
  clickable: true,
  startCap: mapCommon.CapStyle.BUTT,
  endCap: mapCommon.CapStyle.BUTT,
  geodesic: false,
  jointType: mapCommon.JointType.BEVEL,
  visible: true,
  width: 10,
  zIndex: 10,
  // 设置颜色
  colors: [0xffffff00, 0xff000000],
  gradient: false
};
```

方法二：调用[MapPolyline](../harmonyos-references/map-map-mappolyline.md)的[setColors](../harmonyos-references/map-map-mappolyline.md#setcolors)()方法。

```typescript
let colors = [0xffffff00, 0xff000000];
this.mapPolyline.setColors(colors);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/WOHhaHUVRz6__8MN15WZQg/zh-cn_image_0000002812746166.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF8BB00A14B87A5EFB594919565D0C5F76D8D6C4D326870AFA2372FF00E70895 "单击放大")

### 设置折线可渐变

方法一：[MapPolylineOptions](../harmonyos-references/map-common.md#mappolylineoptions)的gradient属性设置为true。

```typescript
let polylineOption: mapCommon.MapPolylineOptions = {
  points: [
    { longitude: 118.78, latitude: 31.975 },
    { longitude: 118.78, latitude: 31.982 },
    { longitude: 118.79, latitude: 31.985 }
  ],
  clickable: true,
  startCap: mapCommon.CapStyle.BUTT,
  endCap: mapCommon.CapStyle.BUTT,
  geodesic: false,
  jointType: mapCommon.JointType.BEVEL,
  visible: true,
  width: 10,
  zIndex: 10,
  colors: [0xffffff00, 0xff000000],
  // 设置颜色折线可渐变
  gradient: true
};
```

方法二：调用[MapPolyline](../harmonyos-references/map-map-mappolyline.md)的[setGradient](../harmonyos-references/map-map-mappolyline.md#setgradient)()方法。

```typescript
this.mapPolyline.setGradient(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/7cAvNmReTQy6MlNU_A7tQw/zh-cn_image_0000002840746009.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=186340D02EA56CF12CA4CBB64939512BEED5276FAEA7426A8545772A16ABCC66 "单击放大")

### 绘制纹理

方法一：新建折线时在[MapPolylineOptions](../harmonyos-references/map-common.md#mappolylineoptions)的customTexture属性设置折线纹理。

```typescript
let polylineOption: mapCommon.MapPolylineOptions = {
  points: [
    { latitude: 32.220750, longitude: 118.788765 },
    { latitude: 32.120750, longitude: 118.788765 },
    { latitude: 32.020750, longitude: 118.788765 },
    { latitude: 31.920750, longitude: 118.788765 },
    { latitude: 31.820750, longitude: 118.788765 }
  ],
  clickable: true,
  jointType: mapCommon.JointType.DEFAULT,
  width: 20,
  // 图标需存放在resources/rawfile目录下
  customTexture: 'icon/naviline_arrow.png'
}
```

方法二：调用[MapPolyline](../harmonyos-references/map-map-mappolyline.md)的[setCustomTexture](../harmonyos-references/map-map-mappolyline.md#setcustomtexture)方法。

```typescript
await this.mapPolyline.setCustomTexture('icon/naviline_arrow.png');
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/zZZbH9ZcSTG485TYXNeeJQ/zh-cn_image_0000002840626019.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=722F92833C3EE2BB04739FEF1F4631E8FDE3BD53182BB61850C65CF79063B9FD "单击放大")

### 折线设置分段纹理

新建折线时利用在[MapPolylineOptions](../harmonyos-references/map-common.md#mappolylineoptions)的customTextures和customTextureIndexes属性设置折线分段纹理。

```typescript
import { image } from '@kit.ImageKit';

// ...
// 数组存放图片内容
let customTextures: (ResourceStr | image.PixelMap)[] = [];
// 图标存放在resources/rawfile，'icon/img.png'参数值传入rawfile文件夹下的相对路径
customTextures.push('icon/img.png');
customTextures.push('icon/img_1.png');
let cusIndexNumber: number[] = [];
// customTextureIndexes数组长度必须与points数组长度相同，每个值对应customTextures中的索引，图片从数组第二个元素开始
cusIndexNumber.push(0, 0, 1);
// polyline初始化参数
let polylineOption: mapCommon.MapPolylineOptions = {
  points: [
    { longitude: 118.78, latitude: 31.975 },
    { longitude: 118.78, latitude: 31.982 },
    { longitude: 118.79, latitude: 31.985 }
  ],
  clickable: true,
  startCap: mapCommon.CapStyle.BUTT,
  endCap: mapCommon.CapStyle.BUTT,
  jointType: mapCommon.JointType.BEVEL,
  width: 30,
  // 图标需存放在resources/rawfile目录下
  customTextures: customTextures,
  customTextureIndexes: cusIndexNumber
};
let mapPolyline = await this.mapController.addPolyline(polylineOption);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/gNeK3jeKQ_a5F68GR7ozzQ/zh-cn_image_0000002812586164.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=C981CA8F69390053218B1E4925165E585189E5A067225A93A3BF95B2656C1DAA "单击放大")

### 折线添加文字

新建折线后可调用[MapPolyline](../harmonyos-references/map-map-mappolyline.md)的[addLineText](../harmonyos-references/map-map-mappolyline.md#addlinetext)方法给折线添加文字，通过[removeLineText](../harmonyos-references/map-map-mappolyline.md#removelinetext)方法可删除折线文字。

```typescript
// 添加折线文字
let textLine: mapCommon.LineText = {
  lineNames: ['第一段文字', '第二段文字'],
  lineNameIndexes: [0, 1, 1, 2],
  nameOnRight: false,
  color: 0xFF000000,
  fontSize: 15,
  strokeColor: 0xFFFFFFFF,
  fontStyle: 0
};
this.mapPolyline.addLineText(textLine);
// ...

// 删除折线文字
this.mapPolyline.removeLineText();
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/Z3N79rJFTnWqM46bSXXF3w/zh-cn_image_0000002812746168.png?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECFA8F62F79161DFCF511ACE5626425EF1AD6143362404FDEFAA8962A450519A "单击放大")
