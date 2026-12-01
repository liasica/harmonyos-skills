---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-location-division
title: 区划选择
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 地图Picker > 区划选择
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:42+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:c94ca9731969c5fdf10ae03558311d4e3d7bf41f2819cb80cb1d2d598689abd7
---

## 场景介绍

从6.1.1(24)开始，支持区划选择控件最大显示层级。

本章节将介绍如何集成区划选择控件。该控件不支持在Wearable设备中调用。

区划选择控件可加载全球或指定国家的区划信息，支持以树状结构化选择，支持功能：

* 支持查看选中区划的下级区划。
* 支持推荐热门区划。
* 支持子窗拉起区划控件，适合宽屏设备使用。

**图1** 选择国家

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/Dva-g27jSSWtgbKKXaWoAQ/zh-cn_image_0000002826632745.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092041Z&HW-CC-Expire=31536000000&HW-CC-Sign=43D3B678F0C51837BA69697DBF96142F084856B3210B3E5EF96C845DA48B215E "点击放大")

**图2** 选择省市

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/JQR_dKTORtq-PDNfJMutkw/zh-cn_image_0000002826512803.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092041Z&HW-CC-Expire=31536000000&HW-CC-Sign=F17A4B8BB4FA4A01DCE6EAA6A95759A0E0EFABCE95BAC9ED732AB7CB7D17C498 "点击放大")

**图3** 搜索地区

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/B9SDLVL5QbuZrKyg1HHXgw/zh-cn_image_0000002798152808.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092041Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CF0F29D6DA7A1651879DC8D31659186B7764C142AA5477B9BE21FCC83FC656E "点击放大")

**图4** 子窗拉起区划控件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/LhfQ9u7wT3uQVgHWMGZJ4Q/zh-cn_image_0000002797992880.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092041Z&HW-CC-Expire=31536000000&HW-CC-Sign=B96F9BF34ED77BD4E4B496DBD9C002D313B1C7802E48448908478F0178F49DB1 "点击放大")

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
