---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ubsan
title: 使用UBSan检测未定义行为
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 使用UBSan检测未定义行为
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:18+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:4b4280debd27cd6a5e36d6a520e28addd6ec28e047a9f668b7c1446384607378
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/e_1NxFi_T6OVPw3f1dKh8g/zh-cn_image_0000002793023242.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=B53906ABD39C9FF48A997EAEECAF369EBD013452301319C4746B67B2A3B77A25)

### 方式二

在需要开启UBSan的模块中，通过添加构建参数开启UBSan检测插桩，在对应模块的模块级build-profile.json5中添加命令参数：

```json5
"arguments": "-DOHOS_ENABLE_UBSAN=ON"
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/0SM6-FvUSO-Y_z6wvQXFMQ/zh-cn_image_0000002793023240.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=42ACDCA831CBF1BF4E3C6EFD06FA557D813D93A420E1CC73D5C48DAEDBFB5C3E)

## 使用UBSan

1. 运行或调试当前应用。
2. 当检测出未定义行为时，弹出UBSan log信息，点击信息中的链接即可跳转到未定义行为的代码处。日志中的异常检测类型请参考[UBSan异常检测类型](../best-practices/bpta-stability-ubsan-detection.md#section124211321406)。

   **说明** 

   无论[编译模式](ide-hvigor-compilation-options-customizing-guide.md#section192461528194916)是debug或release，均有链接可直接跳转至源码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/rsXbl0o7SpqMb07D2Jz4zw/zh-cn_image_0000002821823189.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BF6453BC3188C8CC258648181F581C15439F287A3F91BB704A3EB253B756AC0)
