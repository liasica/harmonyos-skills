---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-arc
title: 弧线
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 在地图上绘制 > 弧线
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:02+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:93942055441f3e6c35367edbae8f7cc1411715d233c73ebcce8b2196cf2fe6ef
---

## 场景介绍

本章节将向您介绍如何在地图上绘制弧线，通过[MapArcParams](../harmonyos-references/map-common.md#maparcparams)类设置弧线的位置、宽度、颜色等参数。

弧线主要用于展示飞机、轮船等出行路线，直观呈现弧形轨迹，同时可在交叉路口等位置指示转向方向。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/M4i4AFIwQjqYduKjP94jKw/zh-cn_image_0000002815579150.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232902Z&HW-CC-Expire=31536000000&HW-CC-Sign=E90B989F68E6980831F517B985076F8B4A175E26D670EF06264D6E21B0DFF812 "单击放大")

## 接口说明

添加弧线功能主要由[MapArcParams](../harmonyos-references/map-common.md#maparcparams)、[addArc](../harmonyos-references/map-map-mapcomponentcontroller.md#addarc)和[MapArc](../harmonyos-references/map-map-maparc.md)提供，更多接口及使用方法请参见[接口文档](../harmonyos-references/map-map-maparc.md)。

| 接口名 | 描述 |
| --- | --- |
| [MapArcParams](../harmonyos-references/map-common.md#maparcparams) | 弧线参数。 |
| [addArc](../harmonyos-references/map-map-mapcomponentcontroller.md#addarc)(params: [mapCommon.MapArcParams](../harmonyos-references/map-common.md#maparcparams)): [MapArc](../harmonyos-references/map-map-maparc.md) | 添加一条弧线。 |
| [MapArc](../harmonyos-references/map-map-maparc.md) | 弧线，支持更新和查询相关属性。 |

## 开发步骤

### 添加弧线

1. 导入相关模块。

   ```typescript
   import { map, mapCommon, MapComponent } from '@kit.MapKit';
   import { AsyncCallback } from '@kit.BasicServicesKit';
   ```
2. 添加弧线，在callback方法中创建初始化参数并新建MapArc。

   ```typescript
   @Entry
   @Component
   struct MapArcDemo {
     private TAG = "OHMapSDK_MapArcDemo";
     private mapOptions?: mapCommon.MapOptions;
     private mapController?: map.MapComponentController;
     private callback?: AsyncCallback<map.MapComponentController>;
     private mapArc?: map.MapArc;

     aboutToAppear(): void {
       this.mapOptions = {
         position: {
           target: {
             latitude: 34.757975,
             longitude: 113.665412
           },
           zoom: 6
         }
       }

       this.callback = async (err, mapController) => {
         if (!err) {
           this.mapController = mapController;
           if (!this.mapController) {
             console.error(this.TAG, "mapController is null");
             return;
           }
           // 设置弧线参数
           let mapArcParams: mapCommon.MapArcParams = {
             // 弧线起点坐标
             startPoint: {
               latitude: 39.913138,
               longitude: 116.415112
             },
             // 弧线终点坐标
             endPoint: {
               latitude: 28.239473,
               longitude: 112.954094
             },
             // 弧线中心点坐标
             centerPoint: {
               latitude: 33.86970399048567,
               longitude: 112.08633528544145
             },
             width: 10,
             color: 0xffff0000,
             visible: true,
             zIndex: 100
           };
           // 添加弧线
           try {
             this.mapArc = this.mapController.addArc(mapArcParams);
           } catch (e) {
             console.error(`Failed to create the mapArc, code is：${e.code}, message is ${e.message}`);
           }
         } else {
           console.error(`Failed to initialize the map, code is：${err.code}, message is ${err.message}`);
         }
       }
     }

     build() {
       Stack() {
         Column() {
           MapComponent({
             mapOptions: this.mapOptions,
             mapCallback: this.callback
           })
             .width('100%')
             .height('100%');
         }.width('100%')
       }.height('100%')
     }
   }
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/JcgZp2HDT3iplY6tLv29zQ/zh-cn_image_0000002843858893.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232902Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AC09E5393B6F52AF3C26725BE762586302A16EF510F8F56BE41178FC7FB0DD7 "单击放大")
