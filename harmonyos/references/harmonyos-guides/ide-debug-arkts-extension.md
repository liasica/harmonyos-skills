---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-extension
title: extension调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > extension调试
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:18+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:6a4b37bae9ba354cac87529d39063435b2e8d6fc88a6971fa5d24262381ff4aa
---

开发者可通过两种方式对[Extension Ability](extensionability-overview.md)生命周期函数进行调试。

* 应用安装到设备上后，通过等待调试方式进行调试。
* 修改运行调试配置项，指定当前运行或调试的Ability为Extension Ability。

## 等待调试方式

1. 参考[等待调试](ide-debug-arkts-attach-to-process.md)对当前调试工程进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/Wyaoo5SOT52yTqLRGO2LYw/zh-cn_image_0000002821743603.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=8884F3491FBEE35BA973BB0CBB8A4C417FA0F24AD99AD8BAE784182F1DA8496C)
2. 在Extension Ability生命周期内设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/zyOOCWe1TmSXzs8P7lXNTw/zh-cn_image_0000002792863698.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=021CE8606A6DB061146D548A5491582B984C23256DC94B898845A9355F11FFC1)
3. 等待Extension Ability生命周期函数代码调用从而命中断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/FLT7Bet1QZ2Y-Vipk_pBug/zh-cn_image_0000002792863696.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AB45BF1D7F4904F0C61C150B94619BEB6819CA53C6206FB2DF1042945F37414)

## 修改运行配置方式

1. 在运行调试窗口，运行配置项**Launch Options**选择**Specified Ability**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/p7rBIlwqQN-j4JRhpbSdaw/zh-cn_image_0000002821743609.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C22544C23A9745CA3750340A702E9A552496097ED864EE6985059C7F1E9D52D)
2. 选择需要进行调试的Extension Ability。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/8ZPOJ0OyRUmZr8ZIePa6cA/zh-cn_image_0000002821743607.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC2FEEDC2B94DA120FB97EC81DE9BEAE595CA7F1C21A9A614178F987DB8859C9)
3. 点击**OK**保存配置后，点击调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/vLny4oqnQy6GGAmFHXVqWQ/zh-cn_image_0000002792863706.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFA1F702AF3ED1265241EF81F30A938ADF1E23FB56B08DD99DDDDC1F3C28106F)，启动调试即可命中 Extension Ability 中的生命周期函数断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/c77rg9UWQziSCjkNtuk6Tw/zh-cn_image_0000002792863702.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=55669A638F24E9F6B8FFF328535E211A0DB4261395BC1535A9C3A9C60F0C0E05)
