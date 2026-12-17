---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-native-reverse
title: 反向调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 反向调试
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:33+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:4d1f6dcae4147b7dbc37e3b99f76afd279b01f5102eaa3785e2ba6816663108f
---

针对C/C++开发场景，DevEco Studio在提供基础调试能力的基础上，同时提供反向调试能力，帮助开发者更好地理解代码和更迅速定位问题。

反向调试是指在调试过程中可以回退到历史行和历史断点，查看历史调试信息，包括线程、堆栈和变量信息。支持的调试操作为：

* 进入/退出反向调试模式
* 反向Step Over回退到历史行
* 反向Resume执行到历史断点
* 在程序执行历史的记录点上查看全局、静态、局部变量值

## 前提条件

在**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> Build,Execution,Deployment > Debugger > C++ Debugger**设置界面，勾选**Enable time travel debug**开启C++反向调试开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/4PdUvMm_R-6V0VKC73MAOw/zh-cn_image_0000002792862666.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E8C6C13B65F0650330F53A51B0A0AA201E551800B0D9A511CDD87786CB61FEA)

## 操作步骤

1. 设置断点，进入调试模式。
2. 开启反向调试开关后，在Debugger中会出现反向调试相关按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/m_dIcYNkQ_SqiOIvc_7RHg/zh-cn_image_0000002793022630.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD24BD5DFF04762E4E3A3A51BC10AD42525FA74C7F53997CC66F8F90D53E1FFC)

   需要查看历史调试信息时，点击“Open Time Travel Debug”按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/zzXvkJKkQIGrLm4tQRDIQg/zh-cn_image_0000002821742575.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=27CE20FB8D5F920F3F24E22DC6B055987AC4FBF9C00E07F079964F6C7B7BF4BE)进入反向调试模式，您可以在此模式下进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/CaynYMjGQbGhjVUpoqK3lA/zh-cn_image_0000002793022638.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=60F8B75F073966B6AA5A940DE8B3AB0F807B8CF3E986FEE1F998CB74C6742C1F)

   其中，操作按钮说明如下：

   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/Bo9nBaRmTVmfma2FN0M7kw/zh-cn_image_0000002821822577.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D0B44858BC307097D44D7CCB8B41A1E4F01AD7FB05EB464E1635FA95C8CD4D9)：退出反向调试模式。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/mlhbu9j8QsGmOpituqb3qA/zh-cn_image_0000002821742577.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=E44AAD75AB5B4D0B9A28CD0B324E3E54E729607FAB6F3ED66E09665AD81FA684)：切换当前高亮行到下一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/7v3L3AXKR3uQ92Fh0hHznw/zh-cn_image_0000002792862660.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=66491A806001B98B8F6D52144479EB662C9A437A031BFC8A6E0CD1DC8E5D67C0)：切换当前高亮行到上一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/22ZZBBsBRhKPXzI6KBqIaw/zh-cn_image_0000002793022632.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=906DF4CC3CF1AFB1E60C2B3EDCDF4D27647DF585FD14347D1FC00F17A2C2A68F)：切换当前高亮行到下一个历史行，并显示历史行相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/D_MI9n0_QRyVPEbovbXEPw/zh-cn_image_0000002792862670.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=194E6A730AF27C671EDAF562C548C3B0EA39182810EAB61AC5283CFC00B9570E)：切换当前高亮行到上一个历史行，并显示历史行相关信息。

**说明** 

某些功能在反向调试模式下无法使用，此时会根据您的行为进行对应提示。
