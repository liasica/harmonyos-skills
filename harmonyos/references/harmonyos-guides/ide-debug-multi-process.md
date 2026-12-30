---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-multi-process
title: 多进程调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 多进程调试
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:37+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:754307957fea17949e1af66b8287cbefdf5ae3e00c773f48998ab8a18c6ca27b
---

部分设备上，UIAbility支持以独立进程的方式运行并调试，详细请参考[动态指定进程](isolation-process-development-guideline.md#动态指定进程)，可按照以下步骤对UIAbility进行调试。

## 编译构建配置

1. 新建一个Ability，该Ability继承AbilityStage，作为独立进程的入口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/XSZ5Mq-cSfO3RMvBgkDO0w/zh-cn_image_0000002821742625.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=75873E44AAB8B891AB5F484A66D245E8D9FB1D65F9020E6E7D2D0F410E62FE7E)
2. 右键ets目录，新建其它需要作为独立进程启动的UIAbility。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/1yediAyfSOiWjfUGUG770A/zh-cn_image_0000002792862712.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=76AB86D78EE5D19A49146D06032E285306E2565645F97EF0A452F2E429A0D22B "单击放大")
3. 修改module.json5配置文件，增加独立进程入口及isolationProcess配置项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/TfxVSSt0R0--dSlH_EzOPw/zh-cn_image_0000002793022676.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBB7801375B774FECC1D99B4678A9BAC400722D5342522F25A627B5995973044)

## 调试

1. 编写跳转UIAbility的代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/d_o5CvKpQVmco0o1FmD0zA/zh-cn_image_0000002821742619.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=E51A5A6D109E4AE078F36BA5A3D5771FC5DF2C31C40FBF16CE257F74A49C9207)
2. 在跳转的UIAbility中或独立进程入口处设置断点，启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/J_pncE5LRKCMlX0mGKylAQ/zh-cn_image_0000002793022682.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=F49AA3F7B2A3D9A41C8E475A9A52D070B94197F4C231C860E4A3EC4D464E2AB4)

   跳转到以独立进程启动的UIAbility时将会新启动一个调试会话窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/xCQjMwGlRxmBiM4GLlDLjg/zh-cn_image_0000002821822615.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=F061C6CD46554487E6CBB479F33ECED013BC1F813905463B2B2AD6D6B3BF1E31)
