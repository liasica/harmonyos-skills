---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-asan
title: 使用ASan检测内存错误
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 使用ASan检测内存错误
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:38+08:00
doc_updated_at: 2026-12-22
content_hash: sha256:18430ca6c3d0fe95b3624e0c56ecf17fd83853ac1339f0cd3dfa5e573347b1d4
---

为追求C/C++的极致性能，编译器和OS(Windows/Linux/Mac)运行框架不会对内存操作进行安全检测。针对该场景，DevEco Studio集成ASan（Address-Sanitizer）为开发者提供面向C/C++的地址越界检测能力，并通过FaultLog展示错误的堆栈详情及导致错误的代码行。关于ASan的检测原理请参考[ASan检测原理](../doccenter-app-quality/bpta-stability-address-sanitizer-principle.md#asan检测原理)。

## 使用约束

* 如果应用内的任一模块开启ASan，那么entry模块需同时开启ASan。如果entry模块未开启ASan，该应用在启动时将闪退，出现CPP Crash报错。
* ASan、TSan、UBSan、HWASan不能同时开启，只能开启其中一个。

## 开启ASan

可通过以下两种方式开启ASan。

### 方式一

1. 点击**Run > Edit Configurations >** **Diagnostics**，勾选**Address Sanitizer**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/eUxdXey0RCaZFlKOxhAqzQ/zh-cn_image_0000002821823221.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=E53C2F47D3024CFD8427246F7FA52A5DB3E94602D3A6B45344FA4559265A1E4C)
2. 如果有引用本地library，需在library模块的build-profile.json5文件中，配置arguments字段值为“-DOHOS\_ENABLE\_ASAN=ON”，表示以ASan模式编译so文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/w5huT-PySiuNuFEa9hTqmw/zh-cn_image_0000002793023276.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=D01A6E06C25A2042A76D88D75E09DF8359696ECA15A9AC475B007ECBF55AFF14)

### 方式二

1. 修改工程目录下AppScope/app.json5，添加ASan配置开关。

   ```json5
    "asanEnabled": true
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/kn9mMBl2Sieo9OqlHpHFEw/zh-cn_image_0000002792863318.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=A61529064C7D7D86DC806F6756AAFDC3B2AD669AC747436D403282E91617EF02)
2. 设置模块级构建ASan插桩。

   在需要开启ASan的模块中，通过添加构建参数开启ASan检测插桩，在对应模块的模块级build-profile.json5中添加命令参数：

   ```screen
   "arguments": "-DOHOS_ENABLE_ASAN=ON"
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/TFHwuB2zQuG9-wudGqaiJA/zh-cn_image_0000002793023280.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=80F2A58B331E8DA844A6E54C4376E2E01057854F4F002BCF5849B480EAEF178A)

   **说明** 

   该参数未配置不会报错，但是除包含malloc和free函数等少数内存错误外，出现其他需要插桩检测的内存错误时，ASan无法检测到错误。

## 配置参数（可选）

ASAN\_OPTIONS用于在运行时配置ASan的行为，包括设置检测级别、输出格式、内存错误报告的详细程度等。ASAN\_OPTIONS支持在app.json5中配置，也支持在Run/Debug Configurations中配置。app.json5的优先级更高，即两种方式都配置后，以app.json5中的配置为准。关于ASAN\_OPTIONS的配置方式和常用参数请参考[配置参数](../doccenter-app-quality/bpta-stability-asan-detection.md#配置参数)。

## 使用ASan

1. 运行或调试当前应用。
2. 当程序出现内存错误时，弹出ASan log信息，点击信息中的链接即可跳转至引起内存错误的代码处。日志中各字段的说明请参考[ASan日志规格](address-sanitizer-guidelines.md#asan日志规格)，异常检测类型请参考[ASan异常检测类型](../doccenter-app-quality/bpta-stability-asan-detection.md#asan异常检测类型)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/4j8WB7IhSy-l9FgWqnHDPQ/zh-cn_image_0000002821743223.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=F36D1D0367096B83C6EE2FDD08155BF1492B90D8B864CA3AECDCC6E33DCC2F1B)
