---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-controls-and-interaction
title: 控件交互
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 地图交互 > 控件交互
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:15+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:709ad464ab306bf766bda3b43598a6ce8ccf51ddd8cb4e2a0190111260d55933
---

## 场景介绍

从6.1.0(23)开始，支持在地图左下角设置审图号。

本章节将向您介绍如何使用地图的控件。

控件是指浮在地图组件上的一系列用于操作地图的组件，例如缩放按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/wQmENzoHQ7W4abCFGVTBlw/zh-cn_image_0000002834386221.png?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A5E97DDE7B876D386431B954B79234416E7CD80C754E1C7CFF3A8ACF5615250)、定位按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/f0F8i2dfROWxAv1uZRA1Ng/zh-cn_image_0000002805986534.png?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE8FE666D2387E12978EAA69E8C879122242CE8F0EEC4BBCCA64FDB7526AC930)、比例尺![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/RtqHA1wTTcqLzCX7qTpBjA/zh-cn_image_0000002834466217.png?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AD03289C9B51EA19E4AE0B68CFFA835BAC85EE5FBA4333400DD71E1E1CC033C)等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/jOx17hY5RzyqLZbjqR9DUw/zh-cn_image_0000002806146464.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFDBB53640C2D02ADC3561F172DEFD38C769305C140D47691F2A8321E4757B0A "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/NMFEyFeRTvGdHmsjMaOm8w/zh-cn_image_0000002834386223.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=19FE31A73F04BE28B7EA8F6EA4B72E641A19E8E83891BA3D8DDDA656BF4C1CFE "单击放大")

### 比例尺

Map Kit提供了内置的比例尺控件，默认情况下是关闭的。

```typescript
// 开启比例尺控件
this.mapController.setScaleControlsEnabled(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/hgyNJxw_ROW8gWlNfcCNmA/zh-cn_image_0000002805986536.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=75A450D81C4BE385D71A8A0112F2A5655723DB826131C2EE7886E059E2A0E8E9 "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/1f0XC9bzSB6j4UoEEVZDVA/zh-cn_image_0000002834466219.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=80E98C48D1866521C032A0E59DBF613C8836E2B93D4E259E63BDFA7D44C6C248 "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/wzhHqmAITSCVVS8jaZyYbg/zh-cn_image_0000002806146466.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEF5270024911896F50AE8F3DB2D602602825BB394A6E9927B95F02A7724699C "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/4KQ5t5AKTXeV_CBNP3HLHQ/zh-cn_image_0000002834386225.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1034CC19AFF659C7510BAC395080ADDE619C9F64ED211F95A460539E613D03B "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/-RvvK8eBQE2815___AKhHw/zh-cn_image_0000002805986538.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C205178F7CBC420AE6B024BC1F4EE2D31DF9ACFD5F06FE3FFBDA01D2D2FFCC4 "单击放大")

### 审图号

审图号是指国家对地图产品进行审核并颁发的编号，用于标识地图已通过国家测绘地理信息局的审查。

Map Kit通过方法[setApproveNumberEnabled](../harmonyos-references/map-map-mapcomponentcontroller.md#setapprovenumberenabled)展示审图号。如图左下角：

```typescript
// 显示审图号
this.mapController.setApproveNumberEnabled(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/QDh-yci7QZa7KC8q3sAb8w/zh-cn_image_0000002834466221.png?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BBF8FE7E930D5181DB7D085D745206031C691BD83F8B94FF903613ADBF091EE "单击放大")
