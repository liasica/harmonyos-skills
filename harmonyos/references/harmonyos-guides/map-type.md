---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-type
title: 切换地图类型
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 创建地图 > 切换地图类型
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:40+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:aa156fd06fcf938586152a346ce7c345f9704cf0d8c758fc83bdf5764efacda0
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/5bq3QYE9Ro6ixIk-k56iuQ/zh-cn_image_0000002826512757.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=76C980B8CE98BD81CDCD8B42FBB6ABF4D284293F6F06CA6A47AB8FA9C2A5F67C "点击放大")

**图2** 空地图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/r07iEE3IT4OeJdFxkWYBPQ/zh-cn_image_0000002798152762.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDA87B1E008BFA54BB4AD3947CCC5392C2365FB74E66123F0F0C73FD21D4FB47 "点击放大")

**图3** 地形图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/mnItmj0WQGiQhJv6xXTZFg/zh-cn_image_0000002797992834.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=35ECBCA5ED4FC3840820289401B35D3D40B867AB632B78BD494D458A7D1D369F "点击放大")

**图4** 卫星图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/T--gKg0dTRejUIUOiu7mIw/zh-cn_image_0000002826632701.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=07EB103904F86D96480C8F418A617EB4FC9E557616ABC224B5A9B31F89290B82 "点击放大")

**图5** 混合地图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/YFm4UMNoROuEsDc1kC0DvA/zh-cn_image_0000002826512759.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=654E82F9FE5FE434DF92736DD5F27C92DB946C10157A2431578F77F95DB8189E "点击放大")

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/5Yo0z2DcRNOmAMimpO7r8Q/zh-cn_image_0000002798152764.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=84EA23F9E3DE4304DFD4D343DDD503E9F7031FBB52EB4F048CEFE072F648AD91 "点击放大")

   方式二：地图创建后，调用[setMapType](../harmonyos-references/map-map-mapcomponentcontroller.md#setmaptype)方法设置地图类型为地形图。设置为地形图时，为了获得最佳显示效果，推荐将地图缩放层级保持在5至14之间。

   ```typescript
   this.mapController.setMapType(mapCommon.MapType.TERRAIN);
   ```

   显示效果如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/dLCBhD_tSii8JFa7Qxli9w/zh-cn_image_0000002797992836.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=735BDF0EB45F736BFD5923B0A1EC1DAAC010128C9ABC896529F7AEF592301503 "点击放大")
