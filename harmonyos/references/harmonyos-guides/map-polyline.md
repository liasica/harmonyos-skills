---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-polyline
title: 折线
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 在地图上绘制 > 折线
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:41+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:7e227aeba3362d814538ae4e1bb64d4415653839f388eaeddb7dd1cab649fb5d
---

## 场景介绍

本章节将向您介绍如何在地图上绘制折线、设置折线分段颜色、设置折线可渐变、绘制纹理。

折线主要用于展示步行、驾车、骑行等各类导航路线，同时可记录并呈现用户的运动轨迹及历史行程信息。此外，在区域边界标注、距离测量、管网线路布局以及活动路径可视化等场景中也有广泛应用。

5.0.3(15)开始，支持折线绘制纹理功能；26.0.0开始，支持折线添加文字。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/KTLy1iIKQSG2fvAVgm6pKQ/zh-cn_image_0000002826632725.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=78DE162D7F0A6F4B6C2C23ED07B0D9EF6D6C8027FBC924D9EFFBA2CC0887DFF9 "点击放大")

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/Egq0e9gfRy-7e3lDmqp1bA/zh-cn_image_0000002826512783.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F8CE07ED7240C9C5F6165D99B2F296D3A6870BAA319D25806B4A3D25D82D805 "点击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/fgCeTHYLR0OSA6zP0jAS_w/zh-cn_image_0000002798152788.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FCF14069C11B5BA066B2DE2298854F6B36A02C5A53A1F120AC83F8AA38B362E "点击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/u6uw0k8xTKKc3mA3E4mtFA/zh-cn_image_0000002797992860.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=E664411E4387918DC81D96B91D969258F52BFBEAF5CAD6C8731027C2B9A3B376 "点击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/i9v-wUNeQBqaUlyjBvm2SQ/zh-cn_image_0000002826632727.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBECD91395C282B74E3D3D063FB6941676617F0274226F33AB62BC5A652EEA98 "点击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/dfwudfSRRNulmwbLLK0Byg/zh-cn_image_0000002826512785.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BAA1EB215D870C620ED325B4E6793E841E79B4F6BC4F93233F671321204401F "点击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/mm-_XDjZTKmx1CicEMQAAw/zh-cn_image_0000002798152790.png?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBC532779E97C0C43ECA7005D95C9DA171F37296486F253D571DC8791505BDC5 "点击放大")
