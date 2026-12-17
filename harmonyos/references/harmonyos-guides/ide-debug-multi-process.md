---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-multi-process
title: 多进程调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 多进程调试
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:33+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:e2bcf9dad2240c1fc068674b4772ee15fcef154a36a50772d33908ea2d52ff75
---

部分设备上，UIAbility支持以独立进程的方式运行并调试，详细请参考[动态指定进程](isolation-process-development-guideline.md#动态指定进程)，可按照以下步骤对UIAbility进行调试。

## 编译构建配置

1. 新建一个Ability，该Ability继承AbilityStage，作为独立进程的入口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/dFvc5cPFSIKm_oFV3O92EA/zh-cn_image_0000002821742625.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=B41D701B02DDCCBF2A0AEA438FDA0869597F128BBD1F8060D8C48FB4D7E380F2)
2. 右键ets目录，新建其它需要作为独立进程启动的UIAbility。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/DrdzMIDOQZKkQ5-gAO3Y9Q/zh-cn_image_0000002792862712.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BD6319B1DC26C7C25F45F313B1C9C90C14686FC8C14E4F9EF5E229F954F3B7F "单击放大")
3. 修改module.json5配置文件，增加独立进程入口及isolationProcess配置项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/NAZcTOa7Q8ubx41lTjw0ww/zh-cn_image_0000002793022676.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE1E2BA86AE75A919C193188D2597B858600870166F7A18DA4964A2C90B5B2BD)

## 调试

1. 编写跳转UIAbility的代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/vKNMcJrESSu_eYdR6uu4UQ/zh-cn_image_0000002821742619.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=247FCB98DDF8A561AE2FB6FDC7E0B3AECC887987285A6D8CC67571082B5AA0C0)
2. 在跳转的UIAbility中或独立进程入口处设置断点，启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/8F_SH_2fR8mUbcJ7v98u4A/zh-cn_image_0000002793022682.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=F737BAAD62BAA0E52929A0B6926BAF372CDF0080FC9346F322063970685BB020)

   跳转到以独立进程启动的UIAbility时将会新启动一个调试会话窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/ejVlWa-RREisnI2Vw5WwLQ/zh-cn_image_0000002821822615.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=659AAADA85B046114A1C5C32FC36A7725D5E01E4177731F14A48433CF0EE5F0B)
