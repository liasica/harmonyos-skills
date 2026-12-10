---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hsp
title: 开发动态共享包
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 开发环境搭建 > 工程创建 > 模块管理 > 开发发布与管理共享包 > 开发动态共享包
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:58+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:1b522577c48ed5f7073bd9ea4d83c9525f79d9fb15cfc833b6573f6fbbef171f
---

鸿蒙电脑DevEco Studio支持开发动态共享包[HSP（Harmony Shared Package）](in-app-hsp.md)。在应用/元服务开发过程中部分功能按需动态下载，或开发元服务场景时需要分包加载，可使用HSP实现相应功能。当有多个安装包需要资源共享时，也可利用HSP减少公共资源和代码重复打包。

**说明** 

HSP只支持在应用内共享，不支持跨应用共享。

HSP及其使用方都必须使用[模块化编译](ide-hmos-hvigor-esmodule-compile.md)模式。

## 创建HSP模块

1. 点击菜单栏选择**新建 > 模块**，在工程中添加模块。
2. 模板类型选择**Shared Library**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/cQ_P00QATSilD0X4StYpug/zh-cn_image_0000002798591128.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=93A2644D3200F9E9B5182CED6DB4D62B934ACBB2A258E98BABB6960B717F65D2 "单击放大")
3. 在**模块信息**界面中，设置新添加的模块信息，设置完成后，单击**确认**完成创建。
   * **模块名**：新增模块的名称，如设置为sharedlibrary。
   * **设备类型**：支持的设备类型。
   * **Enable Native**：是否创建一个用于调用C++代码的模块，勾选表示创建，未勾选表示不创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/avgw7Uw_SqGRll8k9ypvpw/zh-cn_image_0000002827190967.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2950030505A40ABB9F3BBAF4454AB574ED8F4435DC10685ACE9F1F1ECF448AC "单击放大")

   创建完成后，会在工程目录中生成库模块及相关文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/CcKmBCcITg6cUsPZj4jhZQ/zh-cn_image_0000002827031017.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B4C96372A2DC4C15605D457920AC363B46D4ED90BBACA82BFB72F39828FD8BD "单击放大")

## 编译HSP模块

**说明** 

如果HSP未开启[混淆](ide-hmos-build-obfuscation.md)，则后续HSP被集成使用时，将不会再对HSP包进行混淆。

参考[应用内HSP开发指导](../doccenter-getting-started/in-app-hsp.md)开发完库模块后，选中模块名，然后通过鼠标右键点击**构建****模块**，进行编译构建，生成HSP。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/wPV9gFuHRhmdOb_Riu-8dA/zh-cn_image_0000002827031015.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=A40D0A7B56842EAAD6AA03565CAD5D8AF2810BAF097405FD8C74E9F048A03308 "单击放大")

打包HSP时，会同时默认打包出HAR，在模块下build目录下可以看到\*.har和\*.hsp。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/YkD3mysWTzyZG1iJQ69Xrw/zh-cn_image_0000002798591126.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=931FB69D659F1F584FA0141E460ADC7DF11BB6B034A9C29B07919AB9C4F94E79 "单击放大")
