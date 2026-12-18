---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-type
title: 切换地图类型
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 创建地图 > 切换地图类型
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:43+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:7337f68f1e7762914cfd47fa8be71c9036539d86d225f53908e436fe33d390f8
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/FudV99lDQcqwuzDFFBK5sQ/zh-cn_image_0000002838524889.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8B17AC3F3BC519A6E152648CB12EB675781460B20A747C04AD0CB38C4310656 "单击放大")

**图2** 空地图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/4eiU98xGTreyvv0v-YCGLw/zh-cn_image_0000002810524986.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=444EAAB3D7EFF899751E9FE005CBC81D704E3B7E6C3AC8DA083AC810578CB5CF "单击放大")

**图3** 地形图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/GQFv1Vs3T169K14d-8Mx_A/zh-cn_image_0000002838484919.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=F97268C26EB50F24C0F4C1007F9DC463E3B61F26358984B8EEE3733779CBAC1A "单击放大")

**图4** 卫星图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/G3VfmOaTQZ6OfC1E5Jsqwg/zh-cn_image_0000002810364992.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF32B7F414E9F80E050A7BB8F8413A871D9FF179C8CA7A46A392667A348DA210 "单击放大")

**图5** 混合地图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/CyEDexcjRpSNBzfaKVKOBA/zh-cn_image_0000002838524891.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=807D8C10DDB5FE37348292DA9B3406B14D1EF9CF41655421F0FB3849358B251A "单击放大")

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/WWNnHn7WQdSkD5_7m5JP1g/zh-cn_image_0000002810524988.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=137BB11BE8945A09A67F5B16C60BCCB0ACBE5612CD3818B160A5AC474C583FD8 "单击放大")

   方式二：地图创建后，调用[setMapType](../harmonyos-references/map-map-mapcomponentcontroller.md#setmaptype)方法设置地图类型为地形图。设置为地形图时，为了获得最佳显示效果，推荐将地图缩放层级保持在5至14之间。

   ```typescript
   this.mapController.setMapType(mapCommon.MapType.TERRAIN);
   ```

   显示效果如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/kvcD2YR0RnW5z5K3WyciDw/zh-cn_image_0000002838484921.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E66CC64A73C14A1D6A595B18A6A09C60B684B809610B504E70099F9E3137494 "单击放大")
