---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-arc
title: 弧线
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 在地图上绘制 > 弧线
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:35+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:b5f8f0cb88a1dba95055be94fd72df3d4e073899532c921e0fab3a75b4470ee9
---

## 场景介绍

本章节将向您介绍如何在地图上绘制弧线，通过[MapArcParams](../harmonyos-references/map-common.md#maparcparams)类设置弧线的位置、宽度、颜色等参数。

弧线主要用于展示飞机、轮船等出行路线，直观呈现弧形轨迹，同时可在交叉路口等位置指示转向方向。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/YuS7Tq1uTsGdbYSg3g3bXw/zh-cn_image_0000002812586168.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=10999D6EC852451DE18E151A08268F23005F9DAA95990EC1095C01BEA1C5BD93 "单击放大")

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/tsX5VgxyTXWFfpq5qFXPbQ/zh-cn_image_0000002812746172.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=49688448891BFB9077726A2328706AD2BC2470F7935A374B63D17A941985F75F "单击放大")
