---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ubsan
title: 使用UBSan检测未定义行为
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 使用UBSan检测未定义行为
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:48+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:df81fecd8b23055844d1fef2b0d45482d9f2f9b630a9e3c2a49977a76b06e582
---

代码中出现未定义行为，最初可能不会产生任何问题，但是随着代码的复杂度提高，未定义行为可能造成程序崩溃或发生错误，检测出根源会变得更加困难。UBSan（Undefined Behavior Sanitizer）可以检测代码中出现的未定义行为，帮助用户清除未定义行为引起的运行时错误。

常见的未定义行为有：

* 除数为零。
* 使用未对齐的指针，或未对齐的引用。
* 浮点数转换导致的溢出。
* 访问空指针。

该功能从DevEco Studio 5.1.0 Release版本开始支持。

## 使用约束

ASan、TSan、UBSan、HWASan不能同时开启，只能开启其中一个。

## 开启UBSan

可通过以下两种方式开启UBSan。

### 方式一

点击****Run > Edit Configurations >** Diagnostics**，勾选**Undefined Behavior Sanitizer**开启检测。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/RiJRMnXASM6447gFG3sXMA/zh-cn_image_0000002793023242.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=854C57CCC466C0C1CF20E5E7908DD45E758939463927A9CF1880C8C3869AEEBE)

### 方式二

在需要开启UBSan的模块中，通过添加构建参数开启UBSan检测插桩，在对应模块的模块级build-profile.json5中添加命令参数：

```json5
"arguments": "-DOHOS_ENABLE_UBSAN=ON"
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/wcNKKZzUQreHY_lxngfy6w/zh-cn_image_0000002793023240.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=5134F8B733975F14FA24E7EC2EF73C5F78B8586F21999888CCC5A16CAA73B800)

## 使用UBSan

1. 运行或调试当前应用。
2. 当检测出未定义行为时，弹出UBSan log信息，点击信息中的链接即可跳转到未定义行为的代码处。日志中的异常检测类型请参考[UBSan异常检测类型](../best-practices/bpta-stability-ubsan-detection.md#section124211321406)。

   **说明** 

   无论[编译模式](ide-hvigor-compilation-options-customizing-guide.md#section192461528194916)是debug或release，均有链接可直接跳转至源码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/hCtm0SfpQM6oZ-xhRkODZg/zh-cn_image_0000002821823189.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=669FDB2E28BD4B33781E58DA36C779156ECF412E6C60756E997A1D36FA98BEA1)
