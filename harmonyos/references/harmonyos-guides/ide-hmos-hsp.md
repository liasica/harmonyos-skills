---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hsp
title: 开发动态共享包
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 开发环境搭建 > 工程创建 > 模块管理 > 开发发布与管理共享包 > 开发动态共享包
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:52+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:e560c9249eb5271fa6f3390de1cd6ca62be49e843fb5516eb91e64a81f6ada3d
---

鸿蒙电脑DevEco Studio支持开发动态共享包[HSP（Harmony Shared Package）](in-app-hsp.md)。在应用/元服务开发过程中部分功能按需动态下载，或开发元服务场景时需要分包加载，可使用HSP实现相应功能。当有多个安装包需要资源共享时，也可利用HSP减少公共资源和代码重复打包。

**说明** 

HSP只支持在应用内共享，不支持跨应用共享。

HSP及其使用方都必须使用[模块化编译](ide-hmos-hvigor-esmodule-compile.md)模式。

## 创建HSP模块

1. 点击菜单栏选择**新建 > 模块**，在工程中添加模块。
2. 模板类型选择**Shared Library**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/_CZjuTDES2qSJ1YTutlkDA/zh-cn_image_0000002810326992.png?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A253F5A080C599FA6514351F8E60342F3884B4964ADB78F8D858BE2899EE8DE "单击放大")
3. 在**模块信息**界面中，设置新添加的模块信息，设置完成后，单击**确认**完成创建。
   * **模块名**：新增模块的名称，如设置为sharedlibrary。
   * **设备类型**：支持的设备类型。
   * **Enable Native**：是否创建一个用于调用C++代码的模块，勾选表示创建，未勾选表示不创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/ZdWtMaVNTGuC9xsSHDSSpw/zh-cn_image_0000002838366923.png?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=912F69315F4C87D85BD3F6D7C650D88380CADF59846F8406281085584F23FF73 "单击放大")

   创建完成后，会在工程目录中生成库模块及相关文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/ZMdCmEftTr22kj3-b6PNnA/zh-cn_image_0000002838366925.png?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADF59EE4B2910DA3D70D65CF196BB0990E14F736A50E69D89A5F1087F0CAE007 "单击放大")

## 编译HSP模块

**说明** 

如果HSP未开启[混淆](ide-hmos-build-obfuscation.md)，则后续HSP被集成使用时，将不会再对HSP包进行混淆。

参考[应用内HSP开发指导](../doccenter-getting-started/in-app-hsp.md)开发完库模块后，选中模块名，然后通过鼠标右键点击**构建****模块**，进行编译构建，生成HSP。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/ZrlWRoMiT42zYXHxLyF8qw/zh-cn_image_0000002810167004.png?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=849C08C37C1962653CB1D164DA47931581465E0EFC516B827B578EB5F3DE3F7A "单击放大")

打包HSP时，会同时默认打包出HAR，在模块下build目录下可以看到\*.har和\*.hsp。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/OIJ0uMU8TRKV8R85IBPaZg/zh-cn_image_0000002838446935.png?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=90263E01069CB19B191C4A8B740EFDC2205BE4638A57EB7F61CFC423B3F5EAF2 "单击放大")
