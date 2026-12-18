---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-location-division
title: 区划选择
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 地图Picker > 区划选择
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:44+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:f1748d23f2af85256130ee4d97b01864082331bc4c6929c2327b7285caf776fe
---

## 场景介绍

从6.1.1(24)开始，支持区划选择控件最大显示层级。

本章节将介绍如何集成区划选择控件。该控件不支持在Wearable设备中调用。

区划选择控件可加载全球或指定国家的区划信息，支持以树状结构化选择，支持功能：

* 支持查看选中区划的下级区划。
* 支持推荐热门区划。
* 支持子窗拉起区划控件，适合宽屏设备使用。

**图1** 选择国家

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/2kYKNqRsS4mRSrRnBxqCbg/zh-cn_image_0000002810365036.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232844Z&HW-CC-Expire=31536000000&HW-CC-Sign=8495AC22A36ED1ACDA46C230FA8FC737A273A0E32D6F2044C3CBE540A606184D "单击放大")

**图2** 选择省市

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/XXfugBdESkOug5aKkcECVQ/zh-cn_image_0000002838524935.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232844Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FEAE45DA003560677625EF3B55B8391AFEF941A87E06B8215766D6F838CABF8 "单击放大")

**图3** 搜索地区

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/Ux0wgWV6TWGGb5erq_2PHw/zh-cn_image_0000002810525032.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232844Z&HW-CC-Expire=31536000000&HW-CC-Sign=87FA01D5EBC94998DC97939918433DC132B8DC24AFA402313CC24876E8196ED6 "单击放大")

**图4** 子窗拉起区划控件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/GEXVe-qETOy3pOclRQgHmA/zh-cn_image_0000002838484965.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232844Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE054D0FB0DB9E13F8A9F5F703528C6F0FD0F678731EFE004F086454343A1E4A "单击放大")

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
