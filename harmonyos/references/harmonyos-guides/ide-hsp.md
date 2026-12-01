---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hsp
title: 开发动态共享包
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 开发发布和管理共享包 > 开发动态共享包
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:04+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:6e8bdd1f3a83d1a7d11cd16f4081bab0dd3bb0aaa3fa69dc1157a0c62c59263b
---

DevEco Studio支持开发动态共享包[HSP（Harmony Shared Package）](in-app-hsp.md)。在应用/元服务开发过程中部分功能按需动态下载，或开发元服务场景时需要分包加载，可使用HSP实现相应功能。当有多个安装包需要资源共享时，也可利用HSP减少公共资源和代码重复打包。

**说明** 

* 应用内HSP：在编译过程中与应用包名（bundleName）强耦合，只能给某个特定的应用使用。
* 集成态HSP：构建、发布过程中，不与特定的应用包名耦合；使用时，工具链支持自动将集成态HSP的包名替换成宿主应用包名。

## 使用约束

* HSP及其使用方都必须是API 10及以上版本Stage模型。
* HSP及其使用方都必须使用[模块化编译](ide-hvigor-esmodule-compile.md)模式。
* 从DevEco Studio 6.0.1 Beta1开始，创建HSP模块时支持选择C++版本。

## 创建HSP模块

1. 通过如下两种方法，在工程中添加新的Module。
   * 方法1：鼠标移到工程目录顶部，单击鼠标右键，选择**New > Module**，开始创建新的Module。
   * 方法2：选中工程目录中任意文件，然后在菜单栏选择**File > New > Module**，开始创建新的Module。
2. 模板类型选择**Shared Library**，点击**Next**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/yEU8xJpqQxeDGYR9XAmDpw/zh-cn_image_0000002821822695.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=490382654312AFB8ACD4600FCC05C9365DB525CA06995F1E6726DA8AEDFB944B)
3. 在**Configure New Module**界面中，设置新添加的模块信息，设置完成后，单击**Finish**完成创建。
   * **Module name**：新增模块的名称，如设置为library。
   * **Device type**：支持的设备类型。
   * **Enable native**：是否创建一个用于调用C++代码的模块。
   * **C++ Standard：**C++标准库，取值包括：Toolchain Default、C++11、C++14。仅打开Enable native时需要配置。从DevEco Studio 6.0.1 Beta1开始支持。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/Zz7cmMjbTUGAx2Jmrt49qw/zh-cn_image_0000002793022758.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7E1E811FA05B5FC8F9971DB58438F48C9EF7F2B0DB546689000AE7D63E4FCA3)

   创建完成后，会在工程目录中生成HSP模块及相关文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/vhC7vc_KTNyTdC6IuOFMNQ/zh-cn_image_0000002821822689.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=993B023AC4D845B23FE2511E8D8A466226D31ACA3B7D385ABA9D7E8FCAA90D33)

## 编译HSP模块

**说明** 

如果HSP未开启[混淆](ide-build-obfuscation.md)，则后续HSP被集成使用时，将不会再对HSP包进行混淆。

参考[应用内HSP开发指导](in-app-hsp.md)开发完HSP模块后，选中模块名，然后通过DevEco Studio菜单栏的**Build > Make Module ${libraryName}**进行编译构建，生成HSP。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/BnFJdG2TR_-GD_JuySw0JA/zh-cn_image_0000002793022754.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3E9D23AAD345A7265E8B64D9E6473108AEA4F8A06AF8EA78D18FE1D5C5A8C13)

打包HSP时，会同时默认打包出HAR，在模块下build目录下可以看到\*.har和\*.hsp。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/fuiuUrgATsqveqJ_Z6d_KA/zh-cn_image_0000002792862786.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=365F26BF3E279E49D43DCE504162F4253986076534CC1FE1472B3DBA32E52F7E)
