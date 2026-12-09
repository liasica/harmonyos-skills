---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-type
title: 切换地图类型
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 创建地图 > 切换地图类型
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:46+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:5a8db4f3fcad7cdc739eea27b1df51aaa1a3a8e847e15a6e526e6d4a9e4ea1e1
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/JKy6pWzfSOuDdBW7RsIQSg/zh-cn_image_0000002829748047.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED3EB80520F6FF5FC95FDA0D9A0EBF77FCF405B93843CA9CBBB689A02D210602 "单击放大")

**图2** 空地图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/FfTehuQrTbukV79_xIT-Pw/zh-cn_image_0000002801308192.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1295201214CDD80A2B0AF2B8BE1EC9204ACD941EB8E2097A89E817F3922BB5B "单击放大")

**图3** 地形图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/KZNu2hrGSYuPxogTIBr3Pw/zh-cn_image_0000002801148252.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC6215AE8E3380073E4C97CFDD7DE2BE128A0E3BB7C2FCB25CA491103A1D429F "单击放大")

**图4** 卫星图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/ofzHr5IqRuaLDJ6G5OgzFw/zh-cn_image_0000002829708107.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=2439C40ED785C030250CEA7E3321B8ED032CA1CD71648BA268076B4D77176334 "单击放大")

**图5** 混合地图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/BDlDWcU1RjueAVN8NwdiFA/zh-cn_image_0000002829748049.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=76461DBB09B60A4FB45D1666676FEF3DDD0B58055954CD8C6E7E5EE5EC301B42 "单击放大")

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/i4q5jvOXQL2URUrSADOLOQ/zh-cn_image_0000002801308194.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D11BD3D935D3D0652EA3181830579B2198D737C618507214711493D77FBBEAC "单击放大")

   方式二：地图创建后，调用[setMapType](../harmonyos-references/map-map-mapcomponentcontroller.md#setmaptype)方法设置地图类型为地形图。设置为地形图时，为了获得最佳显示效果，推荐将地图缩放层级保持在5至14之间。

   ```typescript
   this.mapController.setMapType(mapCommon.MapType.TERRAIN);
   ```

   显示效果如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/ZbtQojkEQeu0Uuw1IpEGsA/zh-cn_image_0000002801148254.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=94F6DDCB956789E11474878C8C81266B9E153ED72AF75F7F86CC929F0432E2D6 "单击放大")
