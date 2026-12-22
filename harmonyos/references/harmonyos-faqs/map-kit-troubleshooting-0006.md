---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/map-kit-troubleshooting-0006
title: 搜索的地理位置信息不符合用户期望
breadcrumb: FAQ > 应用服务开发 > 地图服务（Map Kit） > 故障排查 > 搜索的地理位置信息不符合用户期望
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:57+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:2084914d25d1f25e55e34378ba15dd21348de64c5900b4c0b34b1c7ad8bddf93
---

## 问题现象

打开应用进入相关位置搜索界面，输入关键词搜索对应位置信息，返回结果不符合用户实际预期。如在特定的地区搜索，但返回的位置信息不在该地区等现象。

## 定位过程

1. 对于位置搜索异常，分析其位置搜索实现原理，主要分为直接请求预设位置数据和[Map Kit（地图服务）](../harmonyos-guides/map-introduction.md)提供的位置搜索。
2. 位置信息由本地数据或云端请求数据获取，根据场景分析是否满足用户需求。
3. 位置搜索能力是[Map Kit（地图服务）](../harmonyos-guides/map-introduction.md)提供，根据实际搜索场景需求，检查POI搜索是否设置正确。
   * 查询诸如旅游景点、企业和学校之类的地点场景，检查SearchByTextParams参数设置。
   * 用户传入自己的位置，返回周边地点列表场景，检查NearbySearchParams参数设置，可以通过提供关键字或指定要搜索的地点的类型来优化搜索结果。
   * 自动补全能力，检查QueryAutoCompleteParams参数设置。根据输入的关键字，将最有可能的搜索词呈现给用户，以减少用户输入信息，提升用户体验。

## 分析结论

位置搜索能力是[Map Kit（地图服务）](../harmonyos-guides/map-introduction.md)提供，其POI搜索相关能力的参数不正确，导致不满足用户实际需求或故障。

## 修改建议

设置合适正确的搜索参数，并满足用户需求。参考[关键词搜索](../harmonyos-guides/map-site-search.md#关键字搜索)，通过指定的关键字和可选的地理范围，查询诸如旅游景点、企业和学校之类的地点。更多详情请参考[位置搜索](../harmonyos-guides/map-location-services.md)。
