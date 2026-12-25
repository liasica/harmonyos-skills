---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-controls-and-interaction
title: 控件交互
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 地图交互 > 控件交互
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:35+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:bddd1080897947830813d3fc6936fb0f434c6dbf4e56e063e37d8b8c61753c57
---

## 场景介绍

从6.1.0(23)开始，支持在地图左下角设置审图号。

本章节将向您介绍如何使用地图的控件。

控件是指浮在地图组件上的一系列用于操作地图的组件，例如缩放按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/8NzYDQp8T-uisTcJGdr_Sw/zh-cn_image_0000002840626003.png?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=968C2D4FDF8E515C724653682C5D274CA1B89B3493423A60F944AED0E8D0D036)、定位按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/RT0d9y2QQB2gSni9peM3Dw/zh-cn_image_0000002812586148.png?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=673C39636E54ED660DFD620B60BDCBC279CE0470026A326C016786F01ABD99BD)、比例尺![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/5W1FWLIXTHOGVpxHb98lsw/zh-cn_image_0000002812746152.png?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9514BFADCF5139DB57DF497C832A0CE27D63282E4929ADDA89C86D2D20FE248)等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/SiqcfpIoTDSgC5nhMSYr9w/zh-cn_image_0000002840745995.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E7D12D580700F5BB50F4B5714C050330B78056FC6A6BA37E1C616013D6839B5 "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/WSJNpCbmRgiznNEbrNl0Fg/zh-cn_image_0000002840626005.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBE13F74E520A47A7403379B6494DAC7BF22577E4CE775769135FBE9DFD0B1DC "单击放大")

### 比例尺

Map Kit提供了内置的比例尺控件，默认情况下是关闭的。

```typescript
// 开启比例尺控件
this.mapController.setScaleControlsEnabled(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/Lkosd8s8QtK5xnTz8XSmEg/zh-cn_image_0000002812586150.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=71EA15CEFCC8DE1F314685F163D4A43A2AF2C17A6D479BA196C483DCCEC6077D "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/rooFAzdoSl2rIQmBJmz2WQ/zh-cn_image_0000002812746154.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=5837DC0F836B48D36B50AECF0E1C5F3B3040B2EFF752323BE5089EDABEC74ED9 "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/pfaHJyDySeirTGd46wMRZQ/zh-cn_image_0000002840745997.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=B23DA24ACE5704ADF30D96BC4BF4F4AAF49C031AB8A2ED4AD14CBB0A32133FE2 "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/pIJ3zRbgQFiwOf2HTCHLUA/zh-cn_image_0000002840626007.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=379BB4926B748A581965BEEBD753E13C4B138AD3C55FF310D4466DD15CCF013B "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/bRFLY3WWQLaFQXB8RRIILA/zh-cn_image_0000002812586152.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=98F6F2D79058131D716A463F31EC267C3C5CFD72B2A8F82B73E89BD6751FD3A6 "单击放大")

### 审图号

审图号是指国家对地图产品进行审核并颁发的编号，用于标识地图已通过国家测绘地理信息局的审查。

Map Kit通过方法[setApproveNumberEnabled](../harmonyos-references/map-map-mapcomponentcontroller.md#setapprovenumberenabled)展示审图号。如图左下角：

```typescript
// 显示审图号
this.mapController.setApproveNumberEnabled(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/wYGj9rCjSlihFIGWcysGUw/zh-cn_image_0000002812746156.png?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D094FB3AD4C5468B720A7AB2DAD2EBAD5931C2F94C301ABA2E8CEBF21ED7A83 "单击放大")
