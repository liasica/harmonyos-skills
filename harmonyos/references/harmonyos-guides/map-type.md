---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-type
title: 切换地图类型
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 创建地图 > 切换地图类型
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:35+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:a222693ba3ca66f4aa59f0b206e097a5850741193277cdc4148ef38b2c28ae80
---

## 场景介绍

从6.0.0(20)开始，支持卫星图和混合地图功能。

Map Kit支持以下地图类型：

* STANDARD：标准地图，展示道路、建筑物以及河流等重要的自然特征。
* NONE：空地图，没有加载任何数据的地图。
* TERRAIN：地形图，在保留了行政区划边界、POI、楼块等地图要素的基础上，呈现完整清晰描绘地形走势的标准地图。
* SATELLITE：卫星图，显示卫星照片的地图，只支持中国。适用于需要高精度地理信息的场景。
* HYBRID：混合地图，在显示卫星照片的同时也显示路网信息。适用于需要结合卫星图像与路网信息的导航应用等，以增强实用性与指导性。

**图1** 标准地图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/M5HASbOuSCWj0Ot9h2O8JA/zh-cn_image_0000002812586136.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9DD64C6F99DA90583C3E453B5551E6E611FE3A346A0487B5B802DEA7EF90E74 "单击放大")

**图2** 空地图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/XPAt7dFJQ9KIy0vjEUihsw/zh-cn_image_0000002812746140.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=377AFB752E1B97C7EACFD41C628A507707021F69EB2CBCD0AB888EF407EDD5C7 "单击放大")

**图3** 地形图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/3Rf6z9cQSwmey8i4W45O2w/zh-cn_image_0000002840745983.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=40AA8883C5AB51F5C8E06EDDAFB82B9FD2453F45F3CB86AEB3C965BB5751B4FD "单击放大")

**图4** 卫星图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/UiSO-KdDTOy8RgBJQESCMw/zh-cn_image_0000002840625993.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9E3BADF18D5DE690981E1C4E4611DB26E213ABB0D111544D99CB6C214D5351F "单击放大")

**图5** 混合地图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/V5qoumzOQQO5u8HbSI7oIw/zh-cn_image_0000002812586138.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BB018986F50B6D5732F5B295529BF68C7DA766445BDCA8FBB59871D4CE03420 "单击放大")

## 接口说明

Map Kit提供2种方式设置地图类型：

方式一：在初始化的时候，通过设置[MapOptions](../harmonyos-references/map-common.md#mapoptions)中的mapType属性来控制展示不同地图类型。

| 属性名 | 描述 |
| --- | --- |
| mapCommon.MapOptions.mapType | 地图初始化参数中的MapType地图类型。 |

方式二：地图创建后，可通过[setMapType](../harmonyos-references/map-map-mapcomponentcontroller.md#setmaptype)方法动态设置地图类型。

| 接口名 | 描述 |
| --- | --- |
| [setMapType](../harmonyos-references/map-map-mapcomponentcontroller.md#setmaptype)(mapType: [mapCommon.MapType](../harmonyos-references/map-common.md#maptype)): void | 设置地图类型。 |

## 开发步骤

1. 导入相关模块。

   ```typescript
   import { mapCommon } from '@kit.MapKit';
   ```
2. 设置地图类型。

   方式一：

   在地图初始化的时候，在mapOptions参数中新增mapType属性：[mapCommon.MapType](../harmonyos-references/map-common.md#maptype).STANDARD（标准地图）。

   ```typescript
   this.mapOptions = {
     position: {
       target: {
         latitude: 31.984410259206815,
         longitude: 118.76625379397866
       },
       zoom: 15
     },
     mapType: mapCommon.MapType.STANDARD
   };
   ```

   显示效果如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/G5AZp-NlTyC_tf-priqbcg/zh-cn_image_0000002812746142.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFD80D54317B7CBBB74CD2B09FD9A311198E8084D2F5E48B3AA3E470BDED79BB "单击放大")

   方式二：地图创建后，调用[setMapType](../harmonyos-references/map-map-mapcomponentcontroller.md#setmaptype)方法设置地图类型为地形图。设置为地形图时，为了获得最佳显示效果，推荐将地图缩放层级保持在5至14之间。

   ```typescript
   this.mapController.setMapType(mapCommon.MapType.TERRAIN);
   ```

   显示效果如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/WXuXgTamQgaGR47HmdSrKw/zh-cn_image_0000002840745985.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=65EA05AD83F25C2677DED3070B2CA8B740C8B0426FC2A4DC9498D08EBC6EE47C "单击放大")
