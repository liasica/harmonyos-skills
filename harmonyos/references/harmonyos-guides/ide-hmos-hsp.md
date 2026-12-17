---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hsp
title: 开发动态共享包
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 开发环境搭建 > 工程创建 > 模块管理 > 开发发布与管理共享包 > 开发动态共享包
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:41+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:2fc5dc21cb6a9057d2ba36acdbb7fd8106faf4ce1dc5589cdc08548276128caf
---

鸿蒙电脑DevEco Studio支持开发动态共享包[HSP（Harmony Shared Package）](in-app-hsp.md)。在应用/元服务开发过程中部分功能按需动态下载，或开发元服务场景时需要分包加载，可使用HSP实现相应功能。当有多个安装包需要资源共享时，也可利用HSP减少公共资源和代码重复打包。

**说明** 

HSP只支持在应用内共享，不支持跨应用共享。

HSP及其使用方都必须使用[模块化编译](ide-hmos-hvigor-esmodule-compile.md)模式。

## 创建HSP模块

1. 点击菜单栏选择**新建 > 模块**，在工程中添加模块。
2. 模板类型选择**Shared Library**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/KjGypVv8ScqO4LuwSmXx7Q/zh-cn_image_0000002810326992.png?HW-CC-KV=V1&HW-CC-Date=20261217T232741Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF2DAC26893F7E45A0C76D3AE237ED89F712DCF215E90D8600BC4E6B6032F27A "单击放大")
3. 在**模块信息**界面中，设置新添加的模块信息，设置完成后，单击**确认**完成创建。
   * **模块名**：新增模块的名称，如设置为sharedlibrary。
   * **设备类型**：支持的设备类型。
   * **Enable Native**：是否创建一个用于调用C++代码的模块，勾选表示创建，未勾选表示不创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/LWurb8U8RiSeGNEuySVZtw/zh-cn_image_0000002838366923.png?HW-CC-KV=V1&HW-CC-Date=20261217T232741Z&HW-CC-Expire=31536000000&HW-CC-Sign=F07F965A69E4C4921A3B91E507F0DC8226B768A379D3D722C83A36FBD59D89E4 "单击放大")

   创建完成后，会在工程目录中生成库模块及相关文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/FC1DbIiATwKAsFX_e8kvfg/zh-cn_image_0000002838366925.png?HW-CC-KV=V1&HW-CC-Date=20261217T232741Z&HW-CC-Expire=31536000000&HW-CC-Sign=94B1E730DEE2A08756988A56182B2877AB377DACA043240143AF9B11CADE9BC9 "单击放大")

## 编译HSP模块

**说明** 

如果HSP未开启[混淆](ide-hmos-build-obfuscation.md)，则后续HSP被集成使用时，将不会再对HSP包进行混淆。

参考[应用内HSP开发指导](../doccenter-getting-started/in-app-hsp.md)开发完库模块后，选中模块名，然后通过鼠标右键点击**构建****模块**，进行编译构建，生成HSP。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/vgnB0uZ0QEmdV2rHtApHjA/zh-cn_image_0000002810167004.png?HW-CC-KV=V1&HW-CC-Date=20261217T232741Z&HW-CC-Expire=31536000000&HW-CC-Sign=F58C1E6BE80EFAB92AF121CB95A09B3FE38E8C43997968AEAE0BC8104BD1C962 "单击放大")

打包HSP时，会同时默认打包出HAR，在模块下build目录下可以看到\*.har和\*.hsp。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/4e6KfI8iQmmVgOCwCC1JDQ/zh-cn_image_0000002838446935.png?HW-CC-KV=V1&HW-CC-Date=20261217T232741Z&HW-CC-Expire=31536000000&HW-CC-Sign=7266EC51D50577701C767986D37CF0E3F5D6006F329E58DCC0842A6D71230F6E "单击放大")
