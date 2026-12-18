---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-controls-and-interaction
title: 控件交互
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 地图交互 > 控件交互
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:43+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:11e64fe7e90c7167bf9b92a7c46aef038925df6091aa972cd18c589ebca43d63
---

## 场景介绍

从6.1.0(23)开始，支持在地图左下角设置审图号。

本章节将向您介绍如何使用地图的控件。

控件是指浮在地图组件上的一系列用于操作地图的组件，例如缩放按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/14AtGi3OQkamOhUP8yMLUw/zh-cn_image_0000002810365002.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=060970CD9CB99D461E1BB4FCF6D473B8A00EC046AEF7E79296F17D834BEEB0C0)、定位按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/MC-Pq9U1R4S0HuRw2fSrpg/zh-cn_image_0000002838524901.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5842F09E249CDBCA382D5BE604C72CC0946F1380CC4C6D8B06791E6EC05C8E3)、比例尺![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/upXSy9RnRP2D8EX0DkAKWg/zh-cn_image_0000002810524998.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=31AE0CEC51C458EB49394E810DCA66628F45899BFD46B7C8824932EC4ABFE467)等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/uzSsLHXzSG-t0vpT9LM-1g/zh-cn_image_0000002838484931.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB16200918486A9F012E733F9BC087B2C2860AC3FEE56E3B50269CEAD04583FD "单击放大")

## 接口说明

以下是地图的控件相关接口，该功能有2种实现方式：

* 地图初始化时，可在初始化参数[MapOptions](../harmonyos-references/map-common.md#mapoptions)中设置是否启用控件功能，详细讲解见[显示地图](map-presenting.md)章节。
* 通过调用[MapComponentController](../harmonyos-references/map-map-mapcomponentcontroller.md)提供的set方法实现相关控件的开启或关闭。

| 接口名 | 描述 |
| --- | --- |
| [setZoomControlsEnabled](../harmonyos-references/map-map-mapcomponentcontroller.md#setzoomcontrolsenabled)(enabled: boolean): void | 设置是否启用缩放控制器。 |
| [setMyLocationEnabled](../harmonyos-references/map-map-mapcomponentcontroller.md#setmylocationenabled)(myLocationEnabled: boolean): void | 设置是否启用我的位置图层。 |
| [setMyLocationControlsEnabled](../harmonyos-references/map-map-mapcomponentcontroller.md#setmylocationcontrolsenabled)(enabled: boolean): void | 设置是否启用我的位置按钮。 |
| [setScaleControlsEnabled](../harmonyos-references/map-map-mapcomponentcontroller.md#setscalecontrolsenabled)(enabled: boolean): void | 设置是否启用比例尺。 |
| [setScalePosition](../harmonyos-references/map-map-mapcomponentcontroller.md#setscaleposition)(point: [mapCommon.MapPoint](../harmonyos-references/map-common.md#mappoint)): void | 设置比例尺控件的位置。 |
| [setAlwaysShowScaleEnabled](../harmonyos-references/map-map-mapcomponentcontroller.md#setalwaysshowscaleenabled)(enabled: boolean): void | 设置是否始终显示比例尺。 |
| [setCompassControlsEnabled](../harmonyos-references/map-map-mapcomponentcontroller.md#setcompasscontrolsenabled)(enabled: boolean): void | 设置是否启用指南针。 |
| [setLogoAlignment](../harmonyos-references/map-map-mapcomponentcontroller.md#setlogoalignment)(alignment: [mapCommon.LogoAlignment](../harmonyos-references/map-common.md#logoalignment)): void | 设置地图Logo的对齐方式。 |
| [setApproveNumberEnabled](../harmonyos-references/map-map-mapcomponentcontroller.md#setapprovenumberenabled)(enabled: boolean): void | 设置是否显示审图号，只有路由地在中国才会显示。 |

## 开发步骤

mapController对象在初始化地图时获取，初始化地图功能在[显示地图](map-presenting.md)章节中有详细讲解。

### 缩放控件

Map Kit提供了内置的缩放控件，默认情况下是开启的。

```typescript
// 开启缩放控件
this.mapController.setZoomControlsEnabled(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/a5K-BT3wQ1ipRiKKjknkvw/zh-cn_image_0000002810365004.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BAF703E05D189E3FFD87A7FB0AD6F6047C9E329650D67C3EB2B3FA616C864D0 "单击放大")

### 比例尺

Map Kit提供了内置的比例尺控件，默认情况下是关闭的。

```typescript
// 开启比例尺控件
this.mapController.setScaleControlsEnabled(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/BBeLH9m9R9C8yMu80-gTyQ/zh-cn_image_0000002838524903.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABCDC2E835E7AAB7E82B1F8F07478E4FAB01C769A7F482415BCC8EE1DC2A12B1 "单击放大")

**调整比例尺位置：**

可通过[setScalePosition](../harmonyos-references/map-map-mapcomponentcontroller.md#setscaleposition)方法设置比例尺控件的位置。

```typescript
let point: mapCommon.MapPoint = {
  // 以当前地图组件左上角为原点，向右移动1000px
  positionX: 1000,
  // 以当前地图组件左上角为原点，向下移动1000px
  positionY: 1000
};
this.mapController.setScalePosition(point);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/ZYoeZuLURMifAMs4s1DRJA/zh-cn_image_0000002810525000.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=A273F1977158D69841211B32E89C967C8264DD1D2F64C1AC2AD5091C8199ED60 "单击放大")

**获取当前层级的比例尺大小：**

可通过[getScaleLevel](../harmonyos-references/map-map-mapcomponentcontroller.md#getscalelevel)方法获取当前层级比例尺大小。

```typescript
let level = this.mapController.getScaleLevel();
```

**获取比例尺控件宽高：**

可通过[getScaleControlsHeight](../harmonyos-references/map-map-mapcomponentcontroller.md#getscalecontrolsheight)和[getScaleControlsWidth](../harmonyos-references/map-map-mapcomponentcontroller.md#getscalecontrolswidth)方法获取当前比例尺控件宽高。

```typescript
// 获取比例尺控件的高度
let height = this.mapController.getScaleControlsHeight();
// 获取比例尺控件的宽度
let width = this.mapController.getScaleControlsWidth();
```

**设置比例尺控件常显：**

可通过[setAlwaysShowScaleEnabled](../harmonyos-references/map-map-mapcomponentcontroller.md#setalwaysshowscaleenabled)方法设置比例尺控件常显，通过[isAlwaysShowScaleEnabled](../harmonyos-references/map-map-mapcomponentcontroller.md#isalwaysshowscaleenabled)方法查询比例尺控件是否常显。

```typescript
// 设置比例尺控件常显
this.mapController.setAlwaysShowScaleEnabled(true);
// 查询比例尺控件是否常显
let scaleEnabled: boolean = this.mapController.isAlwaysShowScaleEnabled();
```

### 指南针

Map Kit提供了内置的指南针控件，默认情况下是开启的，控件位置默认显示在地图的右上角。如果是启用状态，当地图不是指向正北方向或者发生倾斜时，地图右上角会显示一个指南针图标，点击指南针可使地图旋转为正北方向并且取消倾斜；当地图为正北方向且未发生倾斜时，指南针图标隐藏。如果是禁用状态，将不会显示指南针图标。

```typescript
// 开启指南针控件
this.mapController.setCompassControlsEnabled(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/NsNGj6IDSA2ldfvTwfbgYA/zh-cn_image_0000002838484933.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAEBC36CA59ED89B162D4F7C82A5483990A1DCFBCD0D4587C612BA3B5FDF3DD6 "单击放大")

**调整指南针位置：**

可通过[setCompassPosition](../harmonyos-references/map-map-mapcomponentcontroller.md#setcompassposition)方法设置指南针控件的位置。

```typescript
let point: mapCommon.MapPoint = {
  // 以当前地图组件左上角为原点，向右移动1000px
  positionX: 1000,
  // 以当前地图组件左上角为原点，向下移动1000px
  positionY: 1000
};
this.mapController.setCompassPosition(point);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/RsvhDUElTXaGYGtenDvrxA/zh-cn_image_0000002810365006.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=8143CE3400B0C53F55C779FF4C831FB97F3240F13C5A9D4308BFCFBBB066E810 "单击放大")

### 地图Logo

Map Kit提供了调整地图Logo对齐方式的方法[setLogoAlignment](../harmonyos-references/map-map-mapcomponentcontroller.md#setlogoalignment)和调整地图边界与Logo之间的间距的方法[setLogoPadding](../harmonyos-references/map-map-mapcomponentcontroller.md#setlogopadding)。需注意，地图Logo不允许被遮挡，可通过[setLogoPadding](../harmonyos-references/map-map-mapcomponentcontroller.md#setlogopadding)方法设置地图边界区域，来避免logo被遮挡。

```typescript
// 将Logo放置在右下角位置
this.mapController.setLogoAlignment(mapCommon.LogoAlignment.BOTTOM_END);
// 设置地图边界与Logo之间的间距，单位：px
let padding: mapCommon.Padding = {
  right: 50,
  bottom: 50
};
this.mapController.setLogoPadding(padding);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/xXsuNY1WRIqmQ3NZIiBECw/zh-cn_image_0000002838524905.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4CC397329EDF40516DFC6060C226DE9E955E3C280BB21E037E47AEE0609C560 "单击放大")

### 审图号

审图号是指国家对地图产品进行审核并颁发的编号，用于标识地图已通过国家测绘地理信息局的审查。

Map Kit通过方法[setApproveNumberEnabled](../harmonyos-references/map-map-mapcomponentcontroller.md#setapprovenumberenabled)展示审图号。如图左下角：

```typescript
// 显示审图号
this.mapController.setApproveNumberEnabled(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/_cVrrgDPT4GRPtGYF8rbPg/zh-cn_image_0000002810525002.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=55F340D4B5E3ED1E209D3480CCB994440AF2B67D9D59B605FEB28AABF026566E "单击放大")
