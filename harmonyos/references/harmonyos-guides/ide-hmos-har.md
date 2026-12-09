---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-har
title: 开发静态共享包
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 开发环境搭建 > 工程创建 > 模块管理 > 开发发布与管理共享包 > 开发静态共享包
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:30+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:20af463cb9f8cb5f6684117044dfd94c0c283bc3b78b7d27360f2e91ff166a06
---

HAR（Harmony Archive）是静态共享包，可以包含代码、C++库、资源和配置文件。通过HAR可以实现多个模块或多个工程共享ArkUI组件、资源等相关代码。HAR不同于HAP，不能独立安装运行在设备上，只能作为应用模块的依赖项被引用。

接下来，将简单介绍库模块的工程结构，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/Xdf2v_NCSJ-GuQo5oiycGg/zh-cn_image_0000002827191241.png?HW-CC-KV=V1&HW-CC-Date=20261209T043929Z&HW-CC-Expire=31536000000&HW-CC-Sign=589CB4D7BD88292CB60A4CB5B5B261A73FA2F5FB3CBDEE823468E2D4693037B7 "单击放大")

相关字段的描述如下，其余字段与Entry或Feature模块相关字段相同，可参考[C++工程目录结构](ide-hmos-project-structure.md#section181711599584)。

* **libs**：用于存放.so文件。
* **src > main > cpp > types**：用于存放C++ API描述文件，子目录按照so维度进行划分。
* **src > main > cpp > types** **> liblibrary > Index.d.ts**：描述C++接口的方法名、入参、返回参数等信息。
* **src > main > cpp > types** **> liblibrary > oh-package.json5**：描述so三方包声明文件入口和so包名信息。
* **src > main > cpp >** **CMakeLists.tx****t**：CMake配置文件，提供CMake构建脚本。
* **src > main > cpp > napi\_init.cpp**：共享包C++代码源文件。
* **Index.ets**：共享包导出声明的入口。

本文将介绍如何创建库模块、如何编译共享包、如何引用共享包资源，以及如何发布共享包。

## 创建HAR模块

1. 点击菜单栏选择**新建 > 模块**，在工程中添加模块。
2. 在**新建模块**界面中，选择**Static Library。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/U9Uv1wRHS9u-QRSpvULWXg/zh-cn_image_0000002827031289.png?HW-CC-KV=V1&HW-CC-Date=20261209T043929Z&HW-CC-Expire=31536000000&HW-CC-Sign=8681F022B712EF8DC056466DE5806D98C5E004FDD05D6D7C85ACED3F563846B9 "单击放大")
3. 在**模块信息**界面中，设置新添加的模块信息，设置完成后，单击**确认**完成创建。
   * **模块名**：新增模块的名称。
   * **设备类型**：支持的设备类型。
   * **Enable Native**：是否创建一个用于调用C++代码的模块，勾选表示创建，未勾选表示不创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/mAiF2vdcRUGKWxJiPbIiyg/zh-cn_image_0000002798751312.png?HW-CC-KV=V1&HW-CC-Date=20261209T043929Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A3AB6C1C65F2C5FD5A7F9E89DBD1A099ED1DE81EDC8696765DFFA642F81F50D "单击放大")

   创建完成后，会在工程目录中生成库模块及相关文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/ltoQEPSHQZOaC6nsb0_vBw/zh-cn_image_0000002827191239.png?HW-CC-KV=V1&HW-CC-Date=20261209T043929Z&HW-CC-Expire=31536000000&HW-CC-Sign=4859E20DB713FF24BD5D04CF0340DE08F04B5EE0AAD2190B3C6FE7AB319A4809 "单击放大")

## 编译HAR模块

开发完库模块后，选中模块名，然后通过鼠标右键，点击**构建模块**，生成HAR。

HAR可用于工程其它模块的引用，或将HAR上传至ohpm仓库，供其他开发者下载使用。若部分源码文件不需要打包至HAR中，可通过[创建.ohpmignore文件](ide-hmos-hvigor-build-profile.md#section1744183710558)，配置打包时要忽略的文件/文件夹。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/9TqZT4x5Rzm-AiWNlk6w4A/zh-cn_image_0000002798591396.png?HW-CC-KV=V1&HW-CC-Date=20261209T043929Z&HW-CC-Expire=31536000000&HW-CC-Sign=F47CB313972879A6489080746103211BD1B32F8EED50BF7E1089FAAF07A02D2A "单击放大")

编译构建的HAR可在模块下的build目录下获取，包格式为\*.har。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/u8Qw-TuUQU6xS6BLIAK8rw/zh-cn_image_0000002827031291.png?HW-CC-KV=V1&HW-CC-Date=20261209T043929Z&HW-CC-Expire=31536000000&HW-CC-Sign=95A8292D25786F3922992C190286B42246CAD0026FAE7F9A7FA19C484C761B22 "单击放大")

在编译构建HAR时，请注意以下事项：

* 编译构建HAR的过程中，不会将模块中的C++代码直接打包进.har文件中，而是将C++代码编译成动态依赖库.so文件放置在.har文件中的libs目录下。
* 在编译构建HAR的过程中，会生成资源文件ResourceTable.txt，以便编辑器可以对HAR中的资源文件进行联想。因此，如果不使用鸿蒙电脑DevEco Studio对HAR进行构建，则DevEco Studio的编辑器会无法联想HAR中的资源。
