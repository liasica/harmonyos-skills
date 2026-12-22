---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/map-kit-troubleshooting-0002
title: 定位结果在地图上显示时存在偏差
breadcrumb: FAQ > 应用服务开发 > 地图服务（Map Kit） > 故障排查 > 定位结果在地图上显示时存在偏差
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:56+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:deafe1ad1a35f6afd460be15fbf3f63c376d9e01a714685ff4baebf782110bcb
---

## 问题现象

应用在使用Map Kit地图服务时，地图上显示的位置标记点与实际地理位置存在偏差。

## 定位过程

1. 是否坐标来源是位置服务的[getCurrentLocation](../harmonyos-references/js-apis-geolocationmanager.md#geolocationmanagergetcurrentlocation)或[geoLocationManager.on('locationChange')](../harmonyos-references/js-apis-geolocationmanager.md#geolocationmanageronlocationchange)接口，位置服务获取的坐标为WGS84坐标系，需要转换为GCJ02坐标系。
2. 如果使用位置服务获取的坐标已经转换为GCJ02坐标，显示的位置仍不准确，可能是位置服务获取的位置不准确，需排查定位权限和定位策略是否配置正确，参见[获取当前设备位置信息不准确](https://developer.huawei.com/consumer/cn/blog/topic/03227030116345328)。
3. 如果传入Map Kit的坐标不是WGS84坐标，需确定坐标来源和坐标系，使用相应的算法转换为GCJ02坐标后，在Map Kit中使用。

## 分析结论

传入的坐标非GCJ02坐标系；未申请精准定位权限ohos.permission.LOCATION；未配置定位策略为精度优先。

## 修改建议

1. 将位置服务获取的WGS84坐标转换为GCJ02坐标，再传入地图，参见[坐标纠偏](../harmonyos-guides/map-convert-coordinate.md#坐标纠偏-1)。
2. 申请精准定位权限ohos.permission.LOCATION，配置定位策略为精度优先（LocatingPriority配置为PRIORITY\_ACCURACY），具体操作参见[获取当前设备位置信息不准确](https://developer.huawei.com/consumer/cn/blog/topic/03227030116345328)。
