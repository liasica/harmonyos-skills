---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ubsan
title: 使用UBSan检测未定义行为
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 使用UBSan检测未定义行为
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:19+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:0b5a70f692c2ea1ec8ca0b99d71e299ad6276e8edb4ed891733c3733e1e84c0f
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/suaj9yFRRiGaF3belINmmw/zh-cn_image_0000002793023242.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=0524335E934BEFEE24D2F668A119AC459AB0AB0386EA9C1749EFBD7A69A5E4D9)

### 方式二

在需要开启UBSan的模块中，通过添加构建参数开启UBSan检测插桩，在对应模块的模块级build-profile.json5中添加命令参数：

```json5
"arguments": "-DOHOS_ENABLE_UBSAN=ON"
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/6lJBmXw6THuQHrZvgRJybg/zh-cn_image_0000002793023240.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=80DFD78680CFB2C65CB036FA4FF8744CE81E86C7F0CB011297B1EB7D72D18363)

## 使用UBSan

1. 运行或调试当前应用。
2. 当检测出未定义行为时，弹出UBSan log信息，点击信息中的链接即可跳转到未定义行为的代码处。日志中的异常检测类型请参考[UBSan异常检测类型](../best-practices/bpta-stability-ubsan-detection.md#section124211321406)。

   **说明** 

   无论[编译模式](ide-hvigor-compilation-options-customizing-guide.md#section192461528194916)是debug或release，均有链接可直接跳转至源码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/mguk_q7PQa-kWd0x-e_-iw/zh-cn_image_0000002821823189.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=802F56E8511CB60193501387E191C37CE41DFFC443CAC8EE16CA5237A71701F4)
