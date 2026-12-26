---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-type
title: 切换地图类型
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 创建地图 > 切换地图类型
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:01+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:2b7d76b61ebe4e9ffbd7240e4a16d580bdbec9d42b1f64177ec687a8f56b417a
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/UVmXxnUYR8Wg93Pyo3Ie6g/zh-cn_image_0000002815579118.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=3974364DF0FD878960CD677FBC75FFD911704212CC67927DADAD577B40D95777 "单击放大")

**图2** 空地图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/_l2URcOgTsGhaXDSgxoL9g/zh-cn_image_0000002843858861.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=A35A262FCB7DC563229E4D108643C3A54D0756DDE850EE71CE2AF2A7B643494D "单击放大")

**图3** 地形图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/SnhxKrrmQCu5cBVoCKkmoA/zh-cn_image_0000002843778881.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=411BE523969FF2BF72886E8E8560A75A2FDBE482B18FDA6B15E70A0EE35D1C3C "单击放大")

**图4** 卫星图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/_sHofZcyR8W_SLmCEnxL2Q/zh-cn_image_0000002815739090.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B9DA6F2F91BADCB92064ABF4E27ED71D0ECA2B85A073D65B3AB627EAFBF0B2F "单击放大")

**图5** 混合地图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/ZkxDESrmQKaMnG1BicZQRg/zh-cn_image_0000002815579120.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CD96354B4D1AA00D6084A5576087BA427D790C9BE482A01FFE10B3FA2C3920C "单击放大")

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/Rq4OmrwrSCmQoFfghseiuQ/zh-cn_image_0000002843858863.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C66E67DBB8830C71513A23C0C78200E72CD4EF0733BDD099DFAEB8FEE9E569F "单击放大")

   方式二：地图创建后，调用[setMapType](../harmonyos-references/map-map-mapcomponentcontroller.md#setmaptype)方法设置地图类型为地形图。设置为地形图时，为了获得最佳显示效果，推荐将地图缩放层级保持在5至14之间。

   ```typescript
   this.mapController.setMapType(mapCommon.MapType.TERRAIN);
   ```

   显示效果如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/9EFKFqKPTVS46wpFanfeiQ/zh-cn_image_0000002843778883.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA6D9682E85120E3EFAB268975D6411D4AB542BA4B9C185AF66793E4C6CB198B "单击放大")
