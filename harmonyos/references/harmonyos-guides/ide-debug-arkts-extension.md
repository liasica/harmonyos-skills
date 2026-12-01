---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-extension
title: extension调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > extension调试
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:17+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:a23f25056a3540efeb8856b6bfd5c4dcfe4ddd1a22fc9a32fb3299e98fb01463
---

开发者可通过两种方式对[Extension Ability](extensionability-overview.md)生命周期函数进行调试。

* 应用安装到设备上后，通过等待调试方式进行调试。
* 修改运行调试配置项，指定当前运行或调试的Ability为Extension Ability。

## 等待调试方式

1. 参考[等待调试](ide-debug-arkts-attach-to-process.md)对当前调试工程进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/zpDMJr1hR0qLmex0NBvTVg/zh-cn_image_0000002821743603.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AE763EEC42A6CEA39A522030CC16C2779009085C02D556E92C0D6BD73B3E022)
2. 在Extension Ability生命周期内设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/_xu9tRsFSam64dj-zEwg_w/zh-cn_image_0000002792863698.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6BD673C412529BFDF70B464DC21824B2E728FA0DE50BA2E167BF810E60A7116)
3. 等待Extension Ability生命周期函数代码调用从而命中断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/jJxVkC3GRnSiYP6sstGsEw/zh-cn_image_0000002792863696.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=43A92E0104B24C02117ED86F7CBE354F5967210169CCD6E21A9FBB8AFD5DB1FC)

## 修改运行配置方式

1. 在运行调试窗口，运行配置项**Launch Options**选择**Specified Ability**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/qvo8T-x9Ta-8lbh_eI3pxg/zh-cn_image_0000002821743609.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A73873C2A70D7DDA033AE985E02A3B6DA1908797311206612A1F1987928B160)
2. 选择需要进行调试的Extension Ability。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/hFTMJj3qRWe90Cp-zuCQ0Q/zh-cn_image_0000002821743607.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=B893EF9EDC1DD47CF46BF37C94F40DA40DCAE00ED27C220CDC77E093AECD4526)
3. 点击**OK**保存配置后，点击调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/5Z4XmmWPSq6VG17Y1hfyVQ/zh-cn_image_0000002792863706.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=C69C31E7E17CBE1B1B37692A55A6220E89E16D7B7D951C21F44DD8D7356A66AB)，启动调试即可命中 Extension Ability 中的生命周期函数断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/PAI0BBi8SZ6_meU6L2MaHw/zh-cn_image_0000002792863702.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=0851CAEF0B8C60809E5D39BF796644E7FE8C175FB3E697CDA558B040159B7BB3)
