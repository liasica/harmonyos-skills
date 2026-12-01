---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-multi-process
title: 多进程调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 多进程调试
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:17+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:f2c782958987076aec33dacc5f9a22c1df49e44c5581a88acb7218ad9d384d28
---

部分设备上，UIAbility支持以独立进程的方式运行并调试，详细请参考[动态指定进程](isolation-process-development-guideline.md#动态指定进程)，可按照以下步骤对UIAbility进行调试。

## 编译构建配置

1. 新建一个Ability，该Ability继承AbilityStage，作为独立进程的入口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/ZgifYlTGR8GUaEnmsKCgJA/zh-cn_image_0000002821742625.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=6198112E6FC61992DE9F0AC5CA6537FF7DB3DD45B9EC8A388F22F58BDBEEFEAA)
2. 右键ets目录，新建其它需要作为独立进程启动的UIAbility。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/JrC8aYH0QdSEyzTjeM6F4g/zh-cn_image_0000002792862712.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E3DB5973D574C011410DEF19A1FB135AD3261A98FCB06F42B5422C6DB8F037D "点击放大")
3. 修改module.json5配置文件，增加独立进程入口及isolationProcess配置项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/xE3FL7E3SCeqMPeQ8n3PKA/zh-cn_image_0000002793022676.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=99250192E6253F5A0BE1408AB6046C8A20BFE6ED0F016ADD7AD760544AD4356C)

## 调试

1. 编写跳转UIAbility的代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/xyJkINqRRviS2PX44wWdFA/zh-cn_image_0000002821742619.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E19119F7B44788AAE113324E839602FD60448DF7F55E4F43DB2DC09AC165A74)
2. 在跳转的UIAbility中或独立进程入口处设置断点，启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/wVMDcj3mR6azzRD4zqbJnw/zh-cn_image_0000002793022682.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AA4B3D5682A8012F1BBBEFD92B3D7F7B3F7F33CFA17EB05EE9F13C0CE980076)

   跳转到以独立进程启动的UIAbility时将会新启动一个调试会话窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/fN9SpAEuQ--227LHwUjKkQ/zh-cn_image_0000002821822615.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=B05CAE5A98967504246DD02ED41427C216CF41884D6EE359E24F0311B0670BE5)
