---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-multi-process
title: 多进程调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 多进程调试
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:47+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:3848ed5f97181dd78c30c001de86985188ab5e61a33535d40708e86210bff063
---

部分设备上，UIAbility支持以独立进程的方式运行并调试，详细请参考[动态指定进程](isolation-process-development-guideline.md#动态指定进程)，可按照以下步骤对UIAbility进行调试。

## 编译构建配置

1. 新建一个Ability，该Ability继承AbilityStage，作为独立进程的入口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/leWEwBk9Qkmu1RHfwUeZSA/zh-cn_image_0000002821742625.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BF10FA96E4CF91EE21EDF400B79ACDCCB4884FDE7002EA84B7F70AB9B55EB94)
2. 右键ets目录，新建其它需要作为独立进程启动的UIAbility。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/1YT5esbNRQ2jOgyJ1UUGtA/zh-cn_image_0000002792862712.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1B032E401B370833FAF6BE8C9C6CFE91F6CBB87966E651C89A54E5317D1960B "单击放大")
3. 修改module.json5配置文件，增加独立进程入口及isolationProcess配置项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/bJ91CiyUSe60HCK4Lv6tKA/zh-cn_image_0000002793022676.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=B11366BB8AC9FA4E68166F44AA80495B9A04932A1213A1A08F7A1E5FF7A313C1)

## 调试

1. 编写跳转UIAbility的代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/hPEBP4vCT0-Bm5LOb5gRug/zh-cn_image_0000002821742619.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AD87E346F3D4B543D051927BF6FABE2F32A873A25F2807DF43E211C581A4BA7)
2. 在跳转的UIAbility中或独立进程入口处设置断点，启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/-0xxRUrmSKCT6Ui8F5jYYg/zh-cn_image_0000002793022682.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CA4CE14837896DA85953BFF441D36E4636327DB42EB9342C44B42DBC57181F3)

   跳转到以独立进程启动的UIAbility时将会新启动一个调试会话窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/VJANFzj4Q4uw4gA48vkGvA/zh-cn_image_0000002821822615.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFBC3F2F51C81DEE0BD3738A8D59964331659DC5DFA2C8FBE7B09A5B1C102F53)
