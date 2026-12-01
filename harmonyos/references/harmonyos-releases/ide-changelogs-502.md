---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/ide-changelogs-502
title: 变更说明
breadcrumb: 版本说明 > 更多版本 > 历史版本 > 5.0.2(14) > DevEco Studio > 变更说明
category: harmonyos-releases
scraped_at: 2026-12-01T17:18:27+08:00
doc_updated_at: 2026-06-27
content_hash: sha256:b7995815224f778e75deb4ce9aa46a8f7cf52836e58acb612e8d0682fc67138b
---

## 5.0.5.315至5.0.7.100

### 编译构建对签名配置的name字段增加非空字符串校验

升级到DevEco Studio 5.0.2 Beta1（5.0.7.100）及以上版本，工程级build-profile.json5文件中signingConfigs下的name字段不允许为空字符串。

**变更影响**

如果历史工程的工程级build-profile.json5文件中signingConfigs下的name字段为空字符串，编译时会报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/w1-UQ-gtSCSbEG5WJRTHHw/zh-cn_image_0000002336615601.png?HW-CC-KV=V1&HW-CC-Date=20261201T091826Z&HW-CC-Expire=31536000000&HW-CC-Sign=6481F1B067C0ED0DCC9DF09AD399B547B487DC30617752F07E666CD5A7D42B71)

**适配指导**

将signingConfigs下的name字段配置为非空字符串。
