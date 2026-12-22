---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/map-kit-faq-0007
title: Map Kit位置搜索报错与结果范围问题排查
breadcrumb: FAQ > 应用服务开发 > 地图服务（Map Kit） > 常见问题 > Map Kit位置搜索报错与结果范围问题排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:56+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:7d71f1f56e18081a0046cacc9aa651998a4e97e4994c508c346de6cd31a9d7ba
---

**Q：使用Map Kit（地图服务）搜索附近时报错1002600001。**

**A**：错误码1002600001属于系统内部错误，通常无法通过常规日志直接获取具体原因。建议检查网络环境：

* 如果您使用了抓包代理工具（如[Charles](faqs-network-55.md)等），请尝试关闭代理后重新测试。
* 确保设备网络连接正常，建议尝试切换Wi-Fi或移动数据。

如果问题持续存在，建议提供抓包日志与复现步骤，以便进一步排查。

**Q：地图位置搜索传入经纬度后，返回的搜索地点结果与预期相差很大。**

**A**：位置搜索传入经纬度“latitude”、“longitude”值的类型，必须为number类型，否则会导致搜索结果异常。

**Q：位置搜索时，默认搜索范围是[1,50000]米，如果实现全国范围内搜索？**

**A**：使用nearbySearch搜索时，[NearbySearchParams](../harmonyos-references/map-site.md#nearbysearchparams)中location为必选项，只能在指定位置周边进行搜索。如果需要全国范围内搜索，建议使用[searchByText](../harmonyos-references/map-site.md#searchbytext)搜索的方式，不在[SearchByTextParams](../harmonyos-references/map-site.md#searchbytextparams)中填写location参数，同时指定countryCodes为“CN”，即可实现在全国范围内搜索。
