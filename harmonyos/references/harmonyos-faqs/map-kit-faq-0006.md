---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/map-kit-faq-0006
title: 坐标转换与定位偏差问题排查
breadcrumb: FAQ > 应用服务开发 > 地图服务（Map Kit） > 常见问题 > 坐标转换与定位偏差问题排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:56+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:cc3c042bca4f84618e11d8092c0f38057d74c0eea347d60b1156de591673c1d2
---

**Q：除了[convertCoordinate](../harmonyos-references/map-map-functions.md#convertcoordinate)方法可以转换坐标，还有什么方式可以把WGS84坐标系转为GCJ02坐标系？**

**A：**使用[rectifyCoordinate](../harmonyos-references/map-map-functions.md#rectifycoordinate)接口可以解决原始坐标与华为地图展示偏转的问题，且仅支持WGS84坐标系转为GCJ02坐标系。

**Q：convertCoordinateSync和rectifyCoordinate两种坐标纠偏接口有什么差异？**

**A：**[convertCoordinateSync](../harmonyos-references/map-map-functions.md#convertcoordinatesync)接口仅固定的将输入坐标数据进行WGS84坐标系转GCJ02坐标系。[rectifyCoordinate](../harmonyos-references/map-map-functions.md#rectifycoordinate)接口会判断输入坐标数据信息，自动决定是否进行坐标系转换纠偏，如应用涉及海外使用地图场景，建议使用该接口。
