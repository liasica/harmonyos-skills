---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-location-division
title: 区划选择
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 地图Picker > 区划选择
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:36+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:1b1db50cf9fe4fe1646e65d1c664c0e3f143058930c6ceb8dcb99976b69dab66
---

## 场景介绍

从6.1.1(24)开始，支持区划选择控件最大显示层级。

本章节将介绍如何集成区划选择控件。该控件不支持在Wearable设备中调用。

区划选择控件可加载全球或指定国家的区划信息，支持以树状结构化选择，支持功能：

* 支持查看选中区划的下级区划。
* 支持推荐热门区划。
* 支持子窗拉起区划控件，适合宽屏设备使用。

**图1** 选择国家

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/uIpnxLj8RBy6AUqhmAZGRQ/zh-cn_image_0000002840626037.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000036Z&HW-CC-Expire=31536000000&HW-CC-Sign=65DCEDDAC4A6E88BBDC6D3DCAE9797C370D653F1C7D1F1AA5CE30A94E9921AAE "单击放大")

**图2** 选择省市

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/I29426WUQ-OCrZJXUixGqQ/zh-cn_image_0000002812586182.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000036Z&HW-CC-Expire=31536000000&HW-CC-Sign=40ADC3950E65E31A8CD6F8C63ED64306713016DB8131DA38F4FEF735B293277F "单击放大")

**图3** 搜索地区

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/_nb-2vHWT7eqztSFCrbtkg/zh-cn_image_0000002812746186.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000036Z&HW-CC-Expire=31536000000&HW-CC-Sign=48ABD428987FFD4BFD65BF0DE67D1B3FDAC8002D6A622F2D57DA460937A82476 "单击放大")

**图4** 子窗拉起区划控件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/1laeo9q7SaGD98jBXQVZew/zh-cn_image_0000002840746029.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000036Z&HW-CC-Expire=31536000000&HW-CC-Sign=8975DD25BF2659EBEF81BDE764C1ED27A297F1CF9E38E4818A6E5D4C557498E2 "单击放大")

## 约束与限制

使用该功能需满足以下条件：

* 区划选择功能支持Phone、Tablet、PC/2in1设备；从API版本26.0.1开始，新增支持Car设备。

## 接口说明

区划选择控件功能主要由[sceneMap](../harmonyos-references/map-scenemap.md)命名空间下的[selectDistrict](../harmonyos-references/map-scenemap.md#selectdistrict)方法提供，更多接口及使用方法请参见[接口文档](../harmonyos-references/map-scenemap.md)。

| 接口名 | 描述 |
| --- | --- |
| [DistrictSelectOptions](../harmonyos-references/map-scenemap.md#districtselectoptions) | 区划选择页面初始选项。 |
| [selectDistrict](../harmonyos-references/map-scenemap.md#selectdistrict)(context: [common.Context](../harmonyos-references/js-apis-inner-application-context.md), options: [DistrictSelectOptions](../harmonyos-references/map-scenemap.md#districtselectoptions)): Promise<[DistrictSelectResult](../harmonyos-references/map-scenemap.md#districtselectresult)> | 调出区划选择页面。 |
| [DistrictSelectResult](../harmonyos-references/map-scenemap.md#districtselectresult) | 区划选择结果。 |

## 开发步骤

1. 导入相关模块。

   ```typescript
   import { sceneMap } from '@kit.MapKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   ```
2. 创建区划选择请求参数，调用[selectDistrict](../harmonyos-references/map-scenemap.md#selectdistrict)方法拉起区划选择页。

   ```typescript
   let districtSelectOptions: sceneMap.DistrictSelectOptions = {
     countryCode: "CN",
     // 使用子窗拉起方式
     subWindowEnabled: true,
     // 区划选择控件的最大显示层级
     maxAdminLevel: 3
   };
   // 拉起区划选择页
   sceneMap.selectDistrict(this.getUIContext().getHostContext(), districtSelectOptions).then((data) => {
     console.info("SelectDistrict", "Succeeded in selecting district.");
   }).catch((err: BusinessError) => {
     console.error("SelectDistrict", `Failed to select district, code: ${err.code}, message: ${err.message}`);
   });
   ```
