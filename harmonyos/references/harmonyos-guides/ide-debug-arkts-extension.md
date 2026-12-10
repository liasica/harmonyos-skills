---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-extension
title: extension调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > extension调试
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:47+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:c62c4bc577f73595dac48bf789318902b5391fe86978db459edff7d4f0974785
---

开发者可通过两种方式对[Extension Ability](extensionability-overview.md)生命周期函数进行调试。

* 应用安装到设备上后，通过等待调试方式进行调试。
* 修改运行调试配置项，指定当前运行或调试的Ability为Extension Ability。

## 等待调试方式

1. 参考[等待调试](ide-debug-arkts-attach-to-process.md)对当前调试工程进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/l5McED4wTA2Ds0frdpmt-Q/zh-cn_image_0000002821743603.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E287D1283F1800F66E49AF3C4C8968E85C53A8001CF64F995AE07AE0DCAE3D0)
2. 在Extension Ability生命周期内设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/bGnz92DFRQ6HZcdwFFyy5A/zh-cn_image_0000002792863698.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6605CAF0648E8940C3584E54F76301075B057C04143C57792F190E933A4E067)
3. 等待Extension Ability生命周期函数代码调用从而命中断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/DLKulTT4TvmB7BXNb_EGaQ/zh-cn_image_0000002792863696.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C4ABBBC264A3DE0A400E704E8647869D92F6B310C5BCB8F30BCB1A8B941B998)

## 修改运行配置方式

1. 在运行调试窗口，运行配置项**Launch Options**选择**Specified Ability**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/P4TcAQocSC2EbM0OleWG8A/zh-cn_image_0000002821743609.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=C991B67C378AAEB7F3C779A9E9DA12F3377AE0D63E22E408187BE9037234A1AB)
2. 选择需要进行调试的Extension Ability。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/Cm7XgoLMSsuvbnp8eRB6QQ/zh-cn_image_0000002821743607.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=46C90F2F007E3293CBC1903894F1E6A3D9C854BEDD02B2212E2357A87D5679F2)
3. 点击**OK**保存配置后，点击调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/9_7VdTJrSOy2tgWoojjnAQ/zh-cn_image_0000002792863706.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=17F9CE6C97293D14E50571732A542426B45C1783BA19DCC4128BF8018BB213D5)，启动调试即可命中 Extension Ability 中的生命周期函数断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/LGyBPFEXQiCmYdfTEi9e5A/zh-cn_image_0000002792863702.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6415461C3FCC6570CB5620A154B52E93AA88FBA0D3FC5A704702C87F97D34D4)
