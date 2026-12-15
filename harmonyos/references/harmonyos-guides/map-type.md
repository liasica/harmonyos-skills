---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-type
title: 切换地图类型
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 创建地图 > 切换地图类型
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:14+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:be9ade4c3b7d19dfc440ec3b78fa91014f3d0efd23e0b56eb5fc4efc6447a169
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/x0QH3ql0RVGqPpi5IwW7Fg/zh-cn_image_0000002805986522.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B86F9FCE36010D9CC94AA5A6BAB9820C0885E62B9EF14F3DA7D8A3785117857 "单击放大")

**图2** 空地图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/CL6kJTmNS3WedOTF-SMmIA/zh-cn_image_0000002834466205.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A1F48541A5B7C483A0B32BECE91927C103866823AFC37AE96F7F7B143D57F9D "单击放大")

**图3** 地形图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/e-yA4TStRpCDu-Z6FkFMgg/zh-cn_image_0000002806146452.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=730CDD22F030FAE8053EF5B5AD76E0434AF924318BCFA77F479F93E42054486F "单击放大")

**图4** 卫星图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/727xI8coTXy5vWWHXfWihA/zh-cn_image_0000002834386211.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=11F4824400FE2122493B65C1650447B52989AFB85E0436C917D0F4CD6BA36C40 "单击放大")

**图5** 混合地图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/z_riks8ETg-ZCg4PqSQnww/zh-cn_image_0000002805986524.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8A211A6EC64F3603F71EE41E2B424D34FBFFC1C6F80A617AAF035C255C37D42 "单击放大")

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/Tgnx8qiDTdKTiOyTFTW0OQ/zh-cn_image_0000002834466207.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C4769A026AC10F1146F033B6E35813A046EAC1FCC8E8552B2C01BAA5F213ACA "单击放大")

   方式二：地图创建后，调用[setMapType](../harmonyos-references/map-map-mapcomponentcontroller.md#setmaptype)方法设置地图类型为地形图。设置为地形图时，为了获得最佳显示效果，推荐将地图缩放层级保持在5至14之间。

   ```typescript
   this.mapController.setMapType(mapCommon.MapType.TERRAIN);
   ```

   显示效果如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/c0OtaPJHSY6hLlI3rYjJJw/zh-cn_image_0000002806146454.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=5550E7C6B6FBDCED3E8411629FECE8A2868477062A53123573376606D3913C8C "单击放大")
