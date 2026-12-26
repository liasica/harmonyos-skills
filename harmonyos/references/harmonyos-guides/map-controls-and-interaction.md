---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-controls-and-interaction
title: 控件交互
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 地图交互 > 控件交互
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:01+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:1ba199fc2fe8752172294af89280d190a298e045228887d895efc99bb2aee8c2
---

## 场景介绍

从6.1.0(23)开始，支持在地图左下角设置审图号。

本章节将向您介绍如何使用地图的控件。

控件是指浮在地图组件上的一系列用于操作地图的组件，例如缩放按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/BZS4R38rSnudr8KSIeaQJw/zh-cn_image_0000002815739100.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=571EB4BD20C58E37B7BE4B41A1C21C4127A2CCE4C89C2D04307990E00343D474)、定位按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/D-8f9uqLQvOyu70N4mfLRA/zh-cn_image_0000002815579130.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=4735876583D249DDFDA35EEED3B585B180B2739BA6B4133CE7859703FA294790)、比例尺![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/9gG7Vjg0RgW-ODrVoAKGUg/zh-cn_image_0000002843858873.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=6069AB573C0EED3A136EC1B1470CE68FB44BA636F12844CA3920BF5DA02AA1DE)等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/nfN0znegQO2RPrkNCpt4LA/zh-cn_image_0000002843778893.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=F75B395C2A064E9B4FE373774A48B72795A20A0F7ADB4CB6FC77CDAD83370047 "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/2QEw0c6HRXaJSz7McLJLWA/zh-cn_image_0000002815739102.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EBF8FA993801B8F471C4DA4FFE682D5DAD6B49BB325AAA3606D20F4FE3396D6 "单击放大")

### 比例尺

Map Kit提供了内置的比例尺控件，默认情况下是关闭的。

```typescript
// 开启比例尺控件
this.mapController.setScaleControlsEnabled(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/Ye1LDc6LQWWXGNJh_wJ4VA/zh-cn_image_0000002815579132.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB01E210A34079085990D25E657B6A4E41F80644F07654C9BFE12EE912EDFCDF "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/QgEtJ1vbT-KIHRMJSnEDdg/zh-cn_image_0000002843858875.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9F32A78C739DBF3D15E650937518FF1386405D9F802D1E1DEEDC4230D554120 "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/5SiS0IyVTvePINugmSRbRw/zh-cn_image_0000002843778895.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=71C01FBEFF6272AE8E3297AE503BE392F7E1B8D3D659FCEA4DD547361E38C07E "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/d1lZ0GMcSBqdX9E_x188Vw/zh-cn_image_0000002815739104.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=A17206E334DF2BE07F6BCD700F13572AA5AD4732454724FC10AD7053F1F10AB8 "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/FHB-zXydSv-6N70BTrojdQ/zh-cn_image_0000002815579134.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=1469B5BE9833DFED6A2F94780DD0C12DA67C343D5FA2D54110DFFA10F364EE31 "单击放大")

### 审图号

审图号是指国家对地图产品进行审核并颁发的编号，用于标识地图已通过国家测绘地理信息局的审查。

Map Kit通过方法[setApproveNumberEnabled](../harmonyos-references/map-map-mapcomponentcontroller.md#setapprovenumberenabled)展示审图号。如图左下角：

```typescript
// 显示审图号
this.mapController.setApproveNumberEnabled(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/b71IrjGDTPO403p70a5WrQ/zh-cn_image_0000002843858877.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=2012B70554663C72842F1A98389B966A62F805A0E4F679186C9E0C58E6DE3790 "单击放大")
