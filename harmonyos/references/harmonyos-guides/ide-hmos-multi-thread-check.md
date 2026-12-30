---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-multi-thread-check
title: 方舟运行时检测
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 方舟运行时检测
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:52+08:00
doc_updated_at: 2026-12-22
content_hash: sha256:f89bda520bb1f0ffe49327109de4d80fa48512f586f23b4fafab03eb10a2edd6
---

## 方舟多线程检测

在JS运行时环境中，多线程的安全问题是一个重要的考虑因素。由于JavaScript主线程是单线程的，在主线程中创建的JS对象（尤其是DOM相关对象）只能在主线程上进行操作。如果违反了这一规则，就会导致多线程安全问题。针对该场景，鸿蒙电脑DevEco Studio集成多线程检测能力，并通过FaultLog展示错误的堆栈详情及导致错误的代码行。关于多线程检测的原理请参考[原理介绍](../doccenter-app-quality/bpta-stability-ark-runtime-detection.md#原理介绍)。

开启多线程检测会有较大性能损耗，请开发者按需开启。

### 开启方舟多线程检测

可通过以下方式开启方舟多线程检测。

* **方式一**
  1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/vNKSkx55SZuVn1PSp-9sDw/zh-cn_image_0000002810167262.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A72E1D4981F6E66D8EE769FBF662A86217BAB85B7548A4616B791C484F7E2B3)按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/1OiV0sMJTDSWZFrtr7GQ8Q/zh-cn_image_0000002838367183.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=870CBB5291EBDF62A6B8CE8C5228F739B176B9C2B439B8B7917800E5B90F2FD5 "单击放大")按钮打开配置界面。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/hnToQcltTn6dAMtliu5zow/zh-cn_image_0000002838367185.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=D880F1153E4726AF0D30625D1E4FBEB9AD9E914AEF75D0509EE94CCD5761A33D)
  2. 在配置界面点击**故障分析**，勾选**多线程检测**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/zqGT4dAMTzaA-Npn2Lj5Nw/zh-cn_image_0000002810327246.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D83824A2BEB0518F1C2DE8DA126CD9EF7466CFA7352AEC710EB3B687516ED2C)

* **方式二**

  通过命令行开启。

  ```screen
  hdc shell aa start -a {abilityName} -b {bundleName} -R
  ```

### 使用方舟多线程检测

1. 运行或调试当前应用。
2. 当程序出现多线程安全问题时，会弹出Crash log信息，点击信息中的链接即可跳转至引起多线程安全问题的代码处。关于多线程安全问题的分析方法请参考[使用Node-API接口产生的异常日志/崩溃分析](use-napi-about-crash.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/Z6rwRgISS16jxb7iCj1DHg/zh-cn_image_0000002838367181.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=551AF37CA3D4577C70024DE7A6C8C4F87E2A0046404DC3E2BEE96CEB90A9DDBA)

## 方舟native模块加载异常信息增强

在进行ArkTS项目开发中可能存在需要加载native模块的场景，开启方舟native模块加载异常信息增强功能后，可以丰富ArkTS项目中因加载native模块导致的报错信息，以便更准确地进行native问题定位。

### 开启方舟native模块加载异常信息增强

可以通过以下两种方式开启方舟native模块加载异常信息增强。

* 方式一
  1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/jPIrN1rLS1aLqldq1D_kPg/zh-cn_image_0000002838447193.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0325A2CC5A9FFF26B6C9F3C0AF608E500ACE85526B82A3C33A14ADC9277DECF)按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/b13xyzIHTJ2_qZhUwLw2QQ/zh-cn_image_0000002838447191.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=91E33BE1E9E9B7AB0A4FD5BCDAFFA23D855B58FADE70D21950B59B9863339A54 "单击放大")按钮打开配置界面。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/bmsCoECiQQO38be6lrDSPQ/zh-cn_image_0000002810167266.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=3907257FE8C8B5FFE214E5864065C58BE9117322145DF964F1950CBA5AED845E)
  2. 在配置界面点击**故障分析**，勾选**增强错误信息**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/wMBHAI0XSwyH67XlrC5sIw/zh-cn_image_0000002810327250.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C3F13D8E21787ACDE02B7C4FE08DD4A7C18701F9690D7C5C667AA829C2B8B7C)

* 方式二

  通过命令行开启。

  ```screen
  hdc shell aa start {abilityName} {bundleName} -E
  ```

### 使用方舟native模块加载异常信息增强

1. 运行或调试当前应用。
2. 当程序出现因native模块加载导致的报错信息时，会显示更详细准确的错误信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/toNsarriRpuR6AqF8x3NXQ/zh-cn_image_0000002810327248.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=90737292725C2CD62FD465BF3559C8F84847998B78B7F4E08FBFAC4662C0D20D)
