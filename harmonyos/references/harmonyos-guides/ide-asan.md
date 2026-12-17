---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-asan
title: 使用ASan检测内存错误
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 使用ASan检测内存错误
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:34+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:172196345237046fb67629c8e3668059fdf57a4137d6e3dcb58cfa24a031fab3
---

为追求C/C++的极致性能，编译器和OS(Windows/Linux/Mac)运行框架不会对内存操作进行安全检测。针对该场景，DevEco Studio集成ASan（Address-Sanitizer）为开发者提供面向C/C++的地址越界检测能力，并通过FaultLog展示错误的堆栈详情及导致错误的代码行。关于ASan的检测原理请参考[ASan检测原理](../best-practices/bpta-stability-address-sanitizer-principle.md#section159561141247)。

## 使用约束

* 如果应用内的任一模块开启ASan，那么entry模块需同时开启ASan。如果entry模块未开启ASan，该应用在启动时将闪退，出现CPP Crash报错。
* ASan、TSan、UBSan、HWASan不能同时开启，只能开启其中一个。

## 开启ASan

可通过以下两种方式开启ASan。

### 方式一

1. 点击**Run > Edit Configurations >** **Diagnostics**，勾选**Address Sanitizer**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/XkYqZDkvSs--PqPxu9emlQ/zh-cn_image_0000002821823221.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A546138FFECE700961F3718CB4F52D2A75E2315FF2BCEFD78811079D455064F)
2. 如果有引用本地library，需在library模块的build-profile.json5文件中，配置arguments字段值为“-DOHOS\_ENABLE\_ASAN=ON”，表示以ASan模式编译so文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/KID664D2QXewm9T7BdZSzw/zh-cn_image_0000002793023276.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABDBE6FCA40FA6B39D76A2FDA80DC7C53E38062E3BB4E00030D8723F92D1E72F)

### 方式二

1. 修改工程目录下AppScope/app.json5，添加ASan配置开关。

   ```json5
    "asanEnabled": true
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/x5W6MRgqRRu6XBkPqu7Nbg/zh-cn_image_0000002792863318.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=95D718522990958A211A337FED87AB9791818AE70925A155816681D9B2F5A998)
2. 设置模块级构建ASan插桩。

   在需要开启ASan的模块中，通过添加构建参数开启ASan检测插桩，在对应模块的模块级build-profile.json5中添加命令参数：

   ```screen
   "arguments": "-DOHOS_ENABLE_ASAN=ON"
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/t8nmImpaS16gyFtQThlSJA/zh-cn_image_0000002793023280.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=B21CA288B9A9281A09D4C009C7E01FAB3FDCD6D94C26BF5DF65365B7628C526F)

   **说明** 

   该参数未配置不会报错，但是除包含malloc和free函数等少数内存错误外，出现其他需要插桩检测的内存错误时，ASan无法检测到错误。

## 配置参数（可选）

ASAN\_OPTIONS用于在运行时配置ASan的行为，包括设置检测级别、输出格式、内存错误报告的详细程度等。ASAN\_OPTIONS支持在app.json5中配置，也支持在Run/Debug Configurations中配置。app.json5的优先级更高，即两种方式都配置后，以app.json5中的配置为准。关于ASAN\_OPTIONS的配置方式和常用参数请参考[配置参数](../best-practices/bpta-stability-asan-detection.md#section1496994494018)。

## 使用ASan

1. 运行或调试当前应用。
2. 当程序出现内存错误时，弹出ASan log信息，点击信息中的链接即可跳转至引起内存错误的代码处。日志中各字段的说明请参考[ASan日志规格](address-sanitizer-guidelines.md#asan日志规格)，异常检测类型请参考[ASan异常检测类型](../best-practices/bpta-stability-asan-detection.md#section12508111110451)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/ejdjPRz6Q1eNK9_gZEXuSQ/zh-cn_image_0000002821743223.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=265CDC12594B25030CF379964F9B71AD7722BE7F4F18287B28791538DDD5457B)
