---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-compile-build
title: 构建产物说明
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 构建应用 > 概述 > 构建产物说明
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:47+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:29037dbce331e9601f5ad01b4b37ba55c9e470e1a3a2d9c215d08f454c011c6c
---

## HAP/HSP构建产物说明

以HAP为例，release模式的构建产物一般包含以下文件：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/o0NoQJhZR0iKbu1rUco6Ug/zh-cn_image_0000002838447197.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=F09472BF1F7BFE6D2E13B01367FED9A6290DBEFB40584E8F6784D5E0467C8127)

* resources：构建产物中的资源文件目录，如图片、媒体资源、配置文件等。
* modules.abc：构建产物中通过源码编译出的字节码文件。
* module.json：构建产物中通过模块src目录中的module.json5处理后的运行时配置文件，具体参考[module.json5配置文件](module-configuration-file.md)。
* resources.index：构建产物中的资源索引文件，包含模块中所有的资源ID、资源名称、资源类型以及资源值等信息。
* pack.info：构建产物中的包内容描述文件，在安装升级时提供相关信息。
* pkgContextInfo.json：构建产物中的语境信息表文件，用于运行时查找依赖库信息。

**说明** 

* resources.index文件中可以看到明文信息，为防止泄露，请勿将敏感信息直接明文配置在如string.json等资源文件中。
* 模块的src/main/ets目录，编译时仅处理.ets/.ts/.js文件，其他文件会被当作资源文件打包进产物中，不会进行混淆或加密，因此请勿将敏感信息存放在该目录下。
* 以debug模式构建的HAP/HSP包中的ets目录下存在sourceMaps.map文件，此文件包含源码映射等信息。sourceMaps.map文件格式及解析流程请参考[ArkTS堆栈解析原理](ide-exception-stack-parsing-principle.md)。

## HAR构建产物说明

详情请参考[构建HAR](ide-hmos-hvigor-build-har.md)。

## App构建产物说明

APP构建产物如下，其中包名取决于个人项目中的模块名，与下图可能不同：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/h6Vcl7nHRsOj6Qm6pmRflQ/zh-cn_image_0000002838367189.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=68E413177258903DCB5A2814B054826BAFC6585AF8E5E121C3E4CEFD5D912328)

* entry-default.hap：由字节码、资源、三方库、配置文件等打包生成的entry类型的hap包，是App应用安装和运行的基本单元，application-default.hap是feature类型的hap。
* library1-default.hsp：由字节码、资源、三方库、配置文件等打包生成的动态共享包，可实现代码和资源共享。
* pack.info：应用App构建产物中的包内容描述文件，提供应用市场发布上架所需信息。
* pac.json：应用App构建产物中的隐私清单文件，文件中可配置的字段请参考[pac.json5隐私清单文件](agc-pac.md)，用于提供应用市场发布上架所需信息。
