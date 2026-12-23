---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-asan
title: 使用ASan检测内存错误
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 使用ASan检测内存错误
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:45+08:00
doc_updated_at: 2026-12-22
content_hash: sha256:fc5f805c9481ed9cc374428c259b7b21241a64e064916fdc125d0a4ad3812242
---

为追求C/C++的极致性能，编译器和OS(Windows/Linux/Mac)运行框架不会对内存操作进行安全检测。针对该场景，DevEco Studio集成ASan（Address-Sanitizer）为开发者提供面向C/C++的地址越界检测能力，并通过FaultLog展示错误的堆栈详情及导致错误的代码行。关于ASan的检测原理请参考[ASan检测原理](../doccenter-app-quality/bpta-stability-address-sanitizer-principle.md#asan检测原理)。

## 使用约束

* 如果应用内的任一模块开启ASan，那么entry模块需同时开启ASan。如果entry模块未开启ASan，该应用在启动时将闪退，出现CPP Crash报错。
* ASan、TSan、UBSan、HWASan不能同时开启，只能开启其中一个。

## 开启ASan

可通过以下两种方式开启ASan。

### 方式一

1. 点击**Run > Edit Configurations >** **Diagnostics**，勾选**Address Sanitizer**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/S4OlJBbUSvOgmtANYfeH3A/zh-cn_image_0000002810592242.png?HW-CC-KV=V1&HW-CC-Date=20261223T001545Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB16A5469D5EB88977FC301F26A6A3EB5D3ADF80B822620E0D9C4109CA7B6E08)
2. 如果有引用本地library，需在library模块的build-profile.json5文件中，配置arguments字段值为“-DOHOS\_ENABLE\_ASAN=ON”，表示以ASan模式编译so文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/Zy0BTgYsTTSPCeHMkgQYqQ/zh-cn_image_0000002838592159.png?HW-CC-KV=V1&HW-CC-Date=20261223T001545Z&HW-CC-Expire=31536000000&HW-CC-Sign=32DE3775530AFE17CFBE751894F49FF554640B51FC0B1C039A0C668E640DF827)

### 方式二

1. 修改工程目录下AppScope/app.json5，添加ASan配置开关。

   ```json5
    "asanEnabled": true
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/ywoqhaw_SZiVzvOduwN89w/zh-cn_image_0000002838712177.png?HW-CC-KV=V1&HW-CC-Date=20261223T001545Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B3FB6CAEDA353A28FBC33E38512B7586B72C1CE4AB335F9228AD5E4DE25EB2A)
2. 设置模块级构建ASan插桩。

   在需要开启ASan的模块中，通过添加构建参数开启ASan检测插桩，在对应模块的模块级build-profile.json5中添加命令参数：

   ```screen
   "arguments": "-DOHOS_ENABLE_ASAN=ON"
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/8KMxorhrSeuYtXlZA9zVBA/zh-cn_image_0000002810592244.png?HW-CC-KV=V1&HW-CC-Date=20261223T001545Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8CBD85890516E360C9D47E406A889A44F2D8C7EC6D54859CC5B6D37D08A36D5)

   **说明** 

   该参数未配置不会报错，但是除包含malloc和free函数等少数内存错误外，出现其他需要插桩检测的内存错误时，ASan无法检测到错误。

## 配置参数（可选）

ASAN\_OPTIONS用于在运行时配置ASan的行为，包括设置检测级别、输出格式、内存错误报告的详细程度等。ASAN\_OPTIONS支持在app.json5中配置，也支持在Run/Debug Configurations中配置。app.json5的优先级更高，即两种方式都配置后，以app.json5中的配置为准。关于ASAN\_OPTIONS的配置方式和常用参数请参考[配置参数](../doccenter-app-quality/bpta-stability-asan-detection.md#配置参数)。

## 使用ASan

1. 运行或调试当前应用。
2. 当程序出现内存错误时，弹出ASan log信息，点击信息中的链接即可跳转至引起内存错误的代码处。日志中各字段的说明请参考[ASan日志规格](address-sanitizer-guidelines.md#asan日志规格)，异常检测类型请参考[ASan异常检测类型](../doccenter-app-quality/bpta-stability-asan-detection.md#asan异常检测类型)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/MHvg8zJ7Qfy6CQlCnGjzTw/zh-cn_image_0000002810432246.png?HW-CC-KV=V1&HW-CC-Date=20261223T001545Z&HW-CC-Expire=31536000000&HW-CC-Sign=50EEBE26D60F0EECB80F593473BDB68596A704B6EFBA3C949C60F0F896FBA47F)
