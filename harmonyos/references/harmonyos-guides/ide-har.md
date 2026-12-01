---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-har
title: 开发静态共享包
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 开发发布和管理共享包 > 开发静态共享包
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:04+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:702cbe16d40a46e5907cbaadae1a122eab5eb29a30a7bceb2a8d99ad3ee02483
---

[HAR（Harmony Archive）](har-package.md)是静态共享包，可以包含代码、C++库、资源和配置文件。通过HAR可以实现多个模块或工程共享ArkUI组件、资源等相关代码。HAR不同于HAP，不能独立安装运行在设备上，只能作为应用模块的依赖项被引用。本文将介绍如何创建HAR模块、如何编译共享包。

HAR模块的工程结构如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/HxGMpf4jQXu5UYCB1WCe1A/zh-cn_image_0000002821743337.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=33812414E6137A6A7E75342820CBCB3B6B0BDDC292934269A757653C08D5DF2C)

相关字段的描述如下，其余字段与Entry或Feature模块相关字段相同，可参考[工程介绍](ide-project-overview.md)。

* **libs**：用于存放.so文件。
* **src > main > cpp > types**：用于存放C++ API描述文件，子目录按照so维度进行划分。
* **src > main > cpp > types** **> liblibrary > Index.d.ts**：描述C++接口的方法名、入参、返回参数等信息。
* **src > main > cpp > types** **> liblibrary > oh-package.json5**：描述so三方包声明文件入口和so包名信息。
* **src > main > cpp >** **CMakeLists.txt**：CMake配置文件，提供CMake构建脚本。
* **src > main > cpp > napi\_init.cpp**：共享包C++代码源文件。
* **Index.ets**：共享包导出声明的入口。

从DevEco Studio 6.0.1 Beta1开始，创建HAR模块时支持选择C++版本。

## 创建HAR模块

1. 鼠标移到工程目录顶部，单击右键，选择**New > Module**，在工程中添加模块。
2. 在**Choose Your Ability Template**界面中，选择**Static Library**，并单击**Next**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/4Tyl-KpsSC2RqvVbCoB_aw/zh-cn_image_0000002821823341.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9908D7FEEEAA58C846DFD667BB4A5CF9207D338CEFD4355E050D2A4269E07A0)
3. 在**Configure New Module**界面中，设置新添加的模块信息，设置完成后，单击**Finish**完成创建。
   * **Module name**：新增模块的名称。
   * **Device type**：支持的设备类型。
   * **Enable native**：创建用于调用C++代码的模块。
   * **C++ Standard：**C++标准库，取值包括：Toolchain Default、C++11、C++14，仅打开Enable native时需要配置。从DevEco Studio 6.0.1 Beta1开始支持。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/UWqjnmQxTtWlGK9xsmsK3g/zh-cn_image_0000002792863422.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1225A7ADC622270092FA939C65AD10EE279C3082806E0CF22AE724983CC8C66)

   创建完成后，会在工程目录中生成HAR模块及相关文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/SgQuq2G7TSqLi3w06sBfqg/zh-cn_image_0000002821743329.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=303CC613C89F7B7C90A4460CFC994BB4116DE1C4902840317B0405E9FACE7654)

## 编译HAR模块

开发完HAR模块后，选中模块名，然后通过DevEco Studio菜单栏的**Build > Make Module ${libraryName}**进行编译构建，生成HAR。HAR可供工程其他模块引用，或将HAR上传至ohpm仓库，供其他开发者下载使用。更多使用说明请参考[构建HAR](ide-hvigor-build-har.md)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/v5zbnnRnS9S-GqTk1olQAg/zh-cn_image_0000002793023388.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B486B36D7EBEBBB946C9B823D8946B959D18755CDD272C2A5F87C0D06644EDA)

编译构建的HAR可在模块下的build目录下获取，包格式为\*.har。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/7GCo84VyRw2RgKMgeDbxWA/zh-cn_image_0000002793023390.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D6D9CCE38370E67FF0EB6018B28B51112EBF492448BD98C902E427389A07197)

在编译构建HAR时，请注意以下事项：

* 编译构建HAR的过程中，不会将模块中的C++代码直接打包进.har文件中，而是将C++代码编译成动态依赖库.so文件放置在.har文件中的libs目录下。
* 在编译构建HAR的过程中，会生成资源文件ResourceTable.txt，以便编辑器可以对HAR中的资源文件进行联想。因此，如果不使用DevEco Studio对HAR进行构建，则DevEco Studio的编辑器会无法联想HAR中的资源。
