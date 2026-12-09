---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-multi-process
title: 多进程调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 多进程调试
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:18+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:9f86b859b8b3d800699945a9eb1f37d59955ba9a1a6fb738425cf82b6d1f08a7
---

部分设备上，UIAbility支持以独立进程的方式运行并调试，详细请参考[动态指定进程](isolation-process-development-guideline.md#动态指定进程)，可按照以下步骤对UIAbility进行调试。

## 编译构建配置

1. 新建一个Ability，该Ability继承AbilityStage，作为独立进程的入口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/yrb_VNRlTS6OWHRBoNPrrA/zh-cn_image_0000002821742625.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AD132C56C5F40751AAC0874BABE8766972257B4F00DF506C2D20FE6F33658BE)
2. 右键ets目录，新建其它需要作为独立进程启动的UIAbility。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/y9bb5INaSP-bO91Jr5G6sQ/zh-cn_image_0000002792862712.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=517CBAD8A638AABD1718A77B4E03A491747BCA8DEC30E46A4881A8F4D3731154 "单击放大")
3. 修改module.json5配置文件，增加独立进程入口及isolationProcess配置项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/8HCS9wASSFOk5bwn7kq3ow/zh-cn_image_0000002793022676.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=53EF2F7BE8108D77C48A2CCD4B0266D71D1BAB901ED6AC1E195EE5F059C26011)

## 调试

1. 编写跳转UIAbility的代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/-m-yIcd9ToSmHJiYA9_JnA/zh-cn_image_0000002821742619.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=21BB85D88B724EB2DA032E0369572541789A468FDDA69C1940CD02956A7DA5D3)
2. 在跳转的UIAbility中或独立进程入口处设置断点，启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/v2PLcyh8RO6xdA5a9GVpVw/zh-cn_image_0000002793022682.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE2D8C719464CDBF26CAB1BB0E9D3A429804029BE3956208F76271E4F9A3EC33)

   跳转到以独立进程启动的UIAbility时将会新启动一个调试会话窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/7if6k-aYQIiR6d-MJ3HlFg/zh-cn_image_0000002821822615.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=368FF69E4DB14C661F6EFAE18E01E010519EACD83239C459BF83B286FFB2D796)
