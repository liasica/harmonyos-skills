---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/map-kit-faq-0011
title: Map Kit离线地图与资源管理常见问题
breadcrumb: FAQ > 应用服务开发 > 地图服务（Map Kit） > 常见问题 > Map Kit离线地图与资源管理常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:56+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:bb8e3a9ad8d03dc383c54caeb0726efd9b09fe1616b3c5899e1ddb24c403e3a6
---

**Q：应用在使用地图时，可能存在特殊环境无网络情况，Map Kit如何实现离线地图能力？**

**A：**HarmonyOS Next从API 20版本开始支持离线地图能力。

1. 手机打开"地图"应用，选择"我的"-"离线地图"-"地图资源管理"-"地区列表"，下载"全球基础包"，如果需要更详细的城市地图，可在"地区列表"页面下载指定城市的离线地图。
2. 开发应用时，按照[地图显示](../doccenter-capabilities/map-presenting.md#地图显示)章节创建地图。应用运行后，在无网络情况下，自动使用步骤1下载的离线地图。
3. 如果自有地图瓦片资源，可通过本地加载瓦片图层方式加载对应地图瓦片数据，参考[本地加载](../harmonyos-guides/map-tile.md#本地加载)。

**Q：应用如何管理本机离线地图资源，查看已有的离线地图资源以及可下载的资源？**

**A：**调用[openMapOfflineDataManagement](../harmonyos-guides/map-petalmaps.md#打开地图应用离线地图管理页面)接口，传入离线地图管理参数，可跳转到离线地图管理页面，查看本机已有的离线地图资源以及可下载的资源。若设备未安装花瓣地图，将跳转至花瓣地图下载页面。
