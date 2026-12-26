---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-location-division
title: 区划选择
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 地图Picker > 区划选择
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:03+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:a35a6c0b25fb4705f287d8693606bb7033b70e67a8a2d1790314c87482d89b9f
---

## 场景介绍

从6.1.1(24)开始，支持区划选择控件最大显示层级。

本章节将介绍如何集成区划选择控件。该控件不支持在Wearable设备中调用。

区划选择控件可加载全球或指定国家的区划信息，支持以树状结构化选择，支持功能：

* 支持查看选中区划的下级区划。
* 支持推荐热门区划。
* 支持子窗拉起区划控件，适合宽屏设备使用。

**图1** 选择国家

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/BFQ8wQAET3aKAiE6i2gPBg/zh-cn_image_0000002815739134.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232902Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4AC607406EE9831EA6A423E67D6676879A214577435D59D985B5814D751BC48 "单击放大")

**图2** 选择省市

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/uloSz1qpQCG015N-d2mUbQ/zh-cn_image_0000002815579164.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232902Z&HW-CC-Expire=31536000000&HW-CC-Sign=866C4B495A50F64531B23DA0AA679F19F1B995FB2140B9D824061C382ADC2CA8 "单击放大")

**图3** 搜索地区

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/5D7hew_dQFS5ODvlJ1wBoQ/zh-cn_image_0000002843858907.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232902Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD23D9B288F3366AB8375AD9AD4BC4B4832BB1F76ACFA53A7111649543DDC14A "单击放大")

**图4** 子窗拉起区划控件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/VuCPfINHRtuRDukscdyPBA/zh-cn_image_0000002843778927.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232902Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2EBFD539E4A33362B24783F9DE55E0550F36F1AF8FE1D0CB0EBF60FF34787C3 "单击放大")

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
