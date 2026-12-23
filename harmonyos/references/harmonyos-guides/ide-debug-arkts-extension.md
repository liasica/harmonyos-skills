---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-extension
title: extension调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > extension调试
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:44+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:517c3c25686b8661963ec69eb9c6a814f33874d88c5f520972d52ddd123245f7
---

开发者可通过两种方式对[Extension Ability](extensionability-overview.md)生命周期函数进行调试。

* 应用安装到设备上后，通过等待调试方式进行调试。
* 修改运行调试配置项，指定当前运行或调试的Ability为Extension Ability。

## 等待调试方式

1. 参考[等待调试](ide-debug-arkts-attach-to-process.md)对当前调试工程进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/63vVYZFFQcyfNiPjPRTRzw/zh-cn_image_0000002810432282.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BB5070529119DDBDFD357B1E3638D97F06EB3E6B418A2AFD64B86C5902629C0)
2. 在Extension Ability生命周期内设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/gNSN6yM7RoKTygO8u3DERA/zh-cn_image_0000002810592276.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9AC099D375C868FC064439E8663D2DF81587F86DD34269E3687E5678752E7D8)
3. 等待Extension Ability生命周期函数代码调用从而命中断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/C8NduxKNSHqElqqVykJ5mg/zh-cn_image_0000002838592193.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=3183D6C14D2C6E1330BA759BD8DDC323D63EE679296EA9ED6E459C2C03E40542)

## 修改运行配置方式

1. 在运行调试窗口，运行配置项**Launch Options**选择**Specified Ability**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/8Gb5qLjuQm2QrEpUDYgdWw/zh-cn_image_0000002810592278.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=011C3E91402D58A3D2D4B4AFE66A0D1C845C7A0678AB6E818AA0A7C27D75FC3A)
2. 选择需要进行调试的Extension Ability。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/AIJl7BaXRfWTd3OBI9aabg/zh-cn_image_0000002810592280.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE13F3A26666D70250026AF8198314055860951033F0A57F636E23052BA94FFD)
3. 点击**OK**保存配置后，点击调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/EZm4y6c4R6OOlWbgKADOkA/zh-cn_image_0000002838712211.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=64A5CD1366F5DE1F996D882CF113D695A47CDD65A832155B83017E26C7CE446B)，启动调试即可命中 Extension Ability 中的生命周期函数断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/E46blVglQhu-HJsS7T-4fA/zh-cn_image_0000002838712213.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A515E0A789C9E0C70F1ED2C26A770C42C08EE9606C4656B6C9DABD6ED0B64E9)
