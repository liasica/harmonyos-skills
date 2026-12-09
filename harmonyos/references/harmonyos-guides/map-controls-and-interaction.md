---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-controls-and-interaction
title: 控件交互
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 地图交互 > 控件交互
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:46+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:a055d9d17c1ec93dc61bcb0236e3bc1b783a4c1e2e9728d4d61184ca0143c148
---

## 场景介绍

从6.1.0(23)开始，支持在地图左下角设置审图号。

本章节将向您介绍如何使用地图的控件。

控件是指浮在地图组件上的一系列用于操作地图的组件，例如缩放按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/cYONKhLCSOCIHl3I89DSjg/zh-cn_image_0000002829708117.png?HW-CC-KV=V1&HW-CC-Date=20261209T043846Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6674B618A281329F24A0ACAD9FE075339E354BFE789D8A34C297C7E7ED832AD)、定位按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/g5CPZkV2SdaEclvCW_dp2Q/zh-cn_image_0000002829748059.png?HW-CC-KV=V1&HW-CC-Date=20261209T043846Z&HW-CC-Expire=31536000000&HW-CC-Sign=C51A83DCDEBA0B127ECFE3F1A50253E17C8450EF8989D699C10BC940740703E5)、比例尺![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/TUud57o5T1ucRYLSyTLdFQ/zh-cn_image_0000002801308204.png?HW-CC-KV=V1&HW-CC-Date=20261209T043846Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC41D987D92B7B21C19DA472F11B05871C422BFC18648CBABD5428B1AC876536)等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/F3p2s2ZwSh-zh6pFggoGqQ/zh-cn_image_0000002801148264.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043846Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F061BCE1CD3E2FFAE5F48E93D7CDD28E62652D4A65576D961FF4398B8AE54A6 "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/-TW4mXACQtmQOjuhjXK8BQ/zh-cn_image_0000002829708119.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043846Z&HW-CC-Expire=31536000000&HW-CC-Sign=65C3A0697536D6D13C63CD6D55774A8E6C2D0EA0797167F6DF73A60A2AD5065F "单击放大")

### 比例尺

Map Kit提供了内置的比例尺控件，默认情况下是关闭的。

```typescript
// 开启比例尺控件
this.mapController.setScaleControlsEnabled(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/pQYX-Qv4TlKFdnoJnqPIgg/zh-cn_image_0000002829748061.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043846Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA839B217012858BCDB2079C2AF0D9983D96A4F8974A8CB3E1A86B34A7A31143 "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/imBuSZlJSSycuDtheDzLiQ/zh-cn_image_0000002801308206.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043846Z&HW-CC-Expire=31536000000&HW-CC-Sign=A86AC241D7F8405302C9EA0646566DFC59DA8749507709E40965E07195D97E5C "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/a_bW1UOySO6L7OoAYQU9Sg/zh-cn_image_0000002801148266.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043846Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D37C9CC59E8C3D6E267C46245A3ABDBBBA4A505CFC3A12160D50FE1BB946A33 "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/geVpUC7eSZyv_92kSk2lTQ/zh-cn_image_0000002829708121.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043846Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E68DAD3F77E8260A5505564681BC9513F62B672898870936708DBD99DF26AF2 "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/1sNphkDlSZ2XUG3oxEBbNQ/zh-cn_image_0000002829748063.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043846Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2BC0B9D91FB1C577C8434E96F69CB9506EADC6EF960D4D751AEE573DB10C2DE "单击放大")

### 审图号

审图号是指国家对地图产品进行审核并颁发的编号，用于标识地图已通过国家测绘地理信息局的审查。

Map Kit通过方法[setApproveNumberEnabled](../harmonyos-references/map-map-mapcomponentcontroller.md#setapprovenumberenabled)展示审图号。如图左下角：

```typescript
// 显示审图号
this.mapController.setApproveNumberEnabled(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/tqGrc_cMTUGx23RZEesvbQ/zh-cn_image_0000002801308208.png?HW-CC-KV=V1&HW-CC-Date=20261209T043846Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F0379D20BADA2DACD16B0F236D97FD6E9EB2DD0F317D0A71B4C56D4E47E7E5C "单击放大")
