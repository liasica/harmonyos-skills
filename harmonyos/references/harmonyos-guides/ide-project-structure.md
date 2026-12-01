---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-project-structure
title: 工程目录结构介绍
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 工程目录结构介绍
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:04+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:1071a10c57c0f85454da5759c087d4d9842601bcee932fa44708fb52eef26370
---

## ArkTS工程目录结构（Stage模型）

ArkTS Stage模型支持API Version 10及以上版本，其工程目录结构如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/uID0DMs1SmC5fFyJ4oKRmg/zh-cn_image_0000002793022800.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=45EE0A6592FEBB0017FC7B3C083E35DC5C8D45EBAF90058FDE74E995D4D31BCC)

* **AppScope > app.json5**：应用的全局配置信息。
* **entry：**应用/元服务模块，编译构建生成一个HAP。
  + **src > main > ets**：用于存放ArkTS源码。
  + **src > main > ets > entryability**：应用/元服务的入口。
  + **src > main > ets > entrybackupability**：用于提供扩展[备份恢复](app-file-backup-extension.md)能力。
  + **src > main > ets > pages**：应用/元服务包含的页面。
  + **src > main > resources：**用于存放应用/元服务模块所用到的资源文件，如图形、多媒体、字符串、布局文件等。关于资源文件的详细说明请参考[资源分类与访问](resource-categories-and-access.md)。

    | 资源目录 | 资源文件说明 |
    | --- | --- |
    | base>element | 包括字符串、整型数、颜色、样式等资源的json文件。每个资源均由json格式进行定义，例如：  - boolean.json：布尔型 - color.json：颜色 - float.json：浮点型 - intarray.json：整型数组 - integer.json：整型 - pattern.json：样式 - plural.json：复数形式 - strarray.json：字符串数组 - string.json：字符串值 |
    | base>media | 多媒体文件，如图形、视频、音频等文件，支持的文件格式包括：**.png**、**.gif**、**.mp3**、**.mp4**等。 |
    | rawfile | 用于存储任意格式的原始资源文件。rawfile不会根据设备的状态去匹配不同的资源，需要指定文件路径和文件名进行引用。 |
  + **src > main > module.json5**：Stage模型模块配置文件，主要包含HAP的配置信息、应用在具体设备上的配置信息以及应用的全局配置信息。具体请参考[module.json5配置文件](module-configuration-file.md)。
  + **src > mock****：**配置测试框架的Mock能力。具体请参考[Mock能力](ide-test-mock.md)。
  + **src > ohosTest：**存放Instrument Test测试类。具体请参考[Instrument Test](ide-instrument-test.md)。
  + **src > test：**存放Local Test测试类。具体请参考[Local Test](ide-local-test.md)。
  + **build-profile.json5：**当前的模块信息、编译信息配置项，包括buildOption、targets配置等。
  + **hvigorfile.ts**：模块级编译构建任务脚本。
  + **obfuscation-rules.txt**：混淆规则文件。混淆开启后，在使用Release模式进行编译时，会对代码进行编译、混淆及压缩处理，保护代码资产。详见[混淆加固](ide-build-obfuscation.md)。
  + **oh-package.json5**：描述三方包的包名、版本、入口文件（类型声明文件）和依赖项等信息。
* **oh\_modules**：用于存放三方库依赖信息，包含应用/元服务所依赖的第三方库文件。
* **build-profile.json5：**应用级配置信息，包括签名、产品配置等。
* **code-linter.json5：**配置代码检查规则，包括代码检查范围、生效的规则等。
* **hvigorfile.ts：**应用级编译构建任务脚本。
* **oh-package.json5：**描述全局配置，如：依赖覆盖（overrides）、依赖关系重写（overrideDependencyMap）和参数化配置（parameterFile）等。
* **oh-package-lock.json5：**用于锁定应用级依赖的版本，以及缓存依赖的元数据信息。

## C++工程目录结构（Stage模型）

C++ Stage模型支持API Version 10以上版本，支持使用ArkTS和C++进行开发，其工程目录结构如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/wwu_jBhUTDaMn3nZ1nbELg/zh-cn_image_0000002792862828.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=C10ED54DC17B0DB0EA36B7E3D424F77FD627300097B3E3C2FC040E3F39EAA23B)

* **entry**：应用模块，编译构建生成一个HAP。
  + **libs > {abi}**：用于存放.so文件，此目录下.so文件默认打包到产物包中。其中，{abi}为设备CPU架构类型（如arm64-v8a）。
  + **src > main > cpp > types**：用于存放C++的API接口描述文件。
  + **src > main > cpp > types** **> libentry > index.d.ts**：描述C++ API接口行为，如接口名、入参、返回参数等。
  + **src > main > cpp > types** **> libentry> oh-package.json5**：配置.so三方包声明文件的入口及包名。
  + **src > main > cpp > CMakeLists.txt**：CMake配置文件，提供CMake构建脚本。
  + **src > main > cpp > napi\_init.cpp：**定义C++ API接口的文件**。**
  + **src > main > ets：**用于存放ArkTS源码。
  + **src > main > resources：**用于存放应用所用到的资源文件，如图形、多媒体、字符串、布局文件等。关于资源文件的详细说明请参考[资源分类与访问](resource-categories-and-access.md)。

    | 资源目录 | 资源文件说明 |
    | --- | --- |
    | base>element | 包括字符串、整型数、颜色、样式等资源的json文件。每个资源均由json格式进行定义，例如：  - boolean.json：布尔型 - color.json：颜色 - float.json：浮点型 - intarray.json：整型数组 - integer.json：整型 - pattern.json：样式 - plural.json：复数形式 - strarray.json：字符串数组 - string.json：字符串值。 |
    | base>media | 多媒体文件，如图形、视频、音频等文件，支持的文件格式包括：**.png**、**.gif**、**.mp3**、**.mp4**等。 |
    | rawfile | 用于存储任意格式的原始资源文件。rawfile不会根据设备的状态去匹配不同的资源，需要指定文件路径和文件名进行引用。 |
  + **src > main > module.json5：**Stage模块配置文件，主要包含HAP的配置信息、应用在具体设备上的配置信息以及应用的全局配置信息。具体请参考[module.json5配置文件](module-configuration-file.md)。
  + **build-profile.json5：**当前的模块信息、编译信息配置项，包括buildOption、targets配置等。
  + **hvigorfile.ts：**模块级编译构建任务脚本。
  + **obfuscation-rules.txt**：混淆规则文件。混淆开启后，在使用Release模式进行编译时，会对代码进行编译、混淆及压缩处理，保护代码资产。详见[混淆加固](ide-build-obfuscation.md)。
  + **oh-package.json5**：描述三方包的包名、版本、入口文件（类型声明文件）和依赖项等信息。
  + **oh-package-lock.json5：**用于锁定当前模块依赖的版本，以及缓存依赖的元数据信息。
* **oh\_modules**：用于存放三方库依赖信息，包含应用/元服务所依赖的第三方库文件。
* **build-profile.json5：**应用级配置信息，包括签名、产品配置等。
* **code-linter.json5：**配置代码检查规则，包括代码检查范围、生效的规则等。
* **hvigorfile.ts：**应用级编译构建任务脚本。
* **oh-package.json5：**描述全局配置，如：依赖覆盖（overrides）、依赖关系重写（overrideDependencyMap）和参数化配置（parameterFile）等。
* **oh-package-lock.json5：**用于锁定应用级依赖的版本，以及缓存依赖的元数据信息。

## JS工程目录结构（FA模型）

JS工程只支持FA模型，其工程目录结构如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/g1DFqcIuRFe08DhA9NmtfA/zh-cn_image_0000002793022798.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=7750A1951087EA09CE606B3C531CFCB3A7E61E5AF8FAFF541F3559FE6E7FBB9A)

* **entry：**应用/元服务模块，编译构建生成一个HAP。
  + **src > main > js**：用于存放js源码。
  + **src > main > js > MainAbility**：应用/元服务的入口。
  + **src > main > js > MainAbility > i18n**：用于配置不同语言场景资源内容，比如应用文本词条、图片路径等资源。
  + **src > main > js > MainAbility > pages**：MainAbility包含的页面。
  + **src > main > js > MainAbility > app.js**：承载Ability生命周期。
  + **src > main > resources：**用于存放应用/元服务所用到的资源文件，如图形、多媒体、字符串、布局文件等。关于资源文件的详细说明请参考[资源分类与访问](resource-categories-and-access.md)。

    | 资源目录 | 资源文件说明 |
    | --- | --- |
    | base>element | 包括字符串、整型数、颜色、样式等资源的json文件。每个资源均由json格式进行定义，例如：  - boolean.json：布尔型 - color.json：颜色 - float.json：浮点型 - intarray.json：整型数组 - integer.json：整型 - pattern.json：样式 - plural.json：复数形式 - strarray.json：字符串数组 - string.json：字符串值 |
    | base>media | 多媒体文件，如图形、视频、音频等文件，支持的文件格式包括：**.png**、**.gif**、**.mp3**、**.mp4**等。 |
    | rawfile | 用于存储任意格式的原始资源文件。rawfile不会根据设备的状态去匹配不同的资源，需要指定文件路径和文件名进行引用。 |
  + **src > main > config.json**：模块配置文件，主要包含HAP的配置信息、应用在具体设备上的配置信息以及应用的全局配置信息。
  + **build-profile.json5：**当前的模块信息、编译信息配置项，包括buildOption、targets配置等。
  + **hvigorfile.ts**：模块级编译构建任务脚本。
  + **oh-package.json5**：配置三方包声明文件的入口及包名。
* **build-profile.json5：**应用级配置信息，包括签名、产品配置等。
* **hvigorfile.ts：**应用级编译构建任务脚本。

## C++工程目录结构（FA模型）

从26.0.1版本开始，支持创建C++工程FA模型，其工程目录结构如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/MXp2pvIhS8StptCHZmr-KA/zh-cn_image_0000002821742735.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E1F11B3E6CA38509650026462C699641CF85EF66952C288253456B09F3FEC99)

* **entry：**应用/元服务模块，编译构建生成一个HAP。
  + **src > main > cpp**：应用so的代码存放目录，应用逻辑实现位置。
  + **src > main > cpp > CMakeLists.txt**：构建脚本，定义编译规则与链接依赖。
  + **src > main > cpp > main.c**：应用入口文件，承载生命周期回调。
  + **src > main > js**：用于存放js源码。
  + **src > main > resources：**用于存放应用/元服务所用到的资源文件，如图形、多媒体、字符串、布局文件等。关于资源文件的详细说明请参考[资源分类与访问](resource-categories-and-access.md)。

    | 资源目录 | 资源文件说明 |
    | --- | --- |
    | base>element | 包括字符串、整型数、颜色、样式等资源的json文件。每个资源均由json格式进行定义，例如：  - boolean.json：布尔型 - color.json：颜色 - float.json：浮点型 - intarray.json：整型数组 - integer.json：整型 - pattern.json：样式 - plural.json：复数形式 - strarray.json：字符串数组 - string.json：字符串值 |
    | base>media | 多媒体文件，如图形、视频、音频等文件，支持的文件格式包括：**.png**、**.gif**、**.mp3**、**.mp4**等。 |
    | rawfile | 用于存储任意格式的原始资源文件。rawfile不会根据设备的状态去匹配不同的资源，需要指定文件路径和文件名进行引用。 |
  + **src > main > config.json**：模块配置文件，主要包含HAP的配置信息、应用在具体设备上的配置信息以及应用的全局配置信息。
  + **build-profile.json5：**当前的模块信息、编译信息配置项，包括buildOption、targets配置等。
  + **hvigorfile.ts**：模块级编译构建任务脚本。
  + **oh-package.json5**：配置三方包声明文件的入口及包名。
* **build-profile.json5：**应用级配置信息，包括签名、产品配置等。
* **hvigorfile.ts：**应用级编译构建任务脚本。
* **oh-package.json5：**描述全局配置，如：依赖覆盖（overrides）、依赖关系重写（overrideDependencyMap）和参数化配置（parameterFile）等。
* **oh-package-lock.json5：**用于锁定应用级依赖的版本，以及缓存依赖的元数据信息。
