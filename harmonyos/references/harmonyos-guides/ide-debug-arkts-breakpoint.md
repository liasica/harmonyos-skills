---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-breakpoint
title: 使用断点
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 使用断点
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:18+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:52b718f97b534cada41512e4c30b6d6bbc5fcaf6b01dc7b2be75062130b540bd
---

DevEco Studio ArkTS代码调试支持行断点、日志断点等多种类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行，在暂停时，可以检查变量，对表达式求值，然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线，或将光标置于该行上并按**Ctrl + F8**（macOS为**Command+F8**）。

   当设置断点时，相应的代码行旁边会出现一个红点，如图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/hBQsGyE5TlSG9FGzDfeT2Q/zh-cn_image_0000002793023456.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBFD3DA9968BF41F8CC6FEB16FCE001381CA1725B5F8A4BB6D7BA5E2C30AA578)

   在设置的断点红点处，单击鼠标右键，在Condition中可以设置条件断点，此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/6Yy-OioFQkKYO8qhLDhVlg/zh-cn_image_0000002793023462.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EC8F1271F1E0B9236CB869CB1C4386E20E3878DDB7A8352CDA6170C478BD7E4)
3. 点击Debug图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/qSxthpjiRiyO6lzXjZbYWA/zh-cn_image_0000002821823399.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=C40C473835F581BDE1A82D23D957D990B0678C99F6A12C7AB82BD4A3EC35A47E)，开始调试。如果您的应用已经在运行，请点击Attach Debugger to Process图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/lIz8nXnkSky9oongEYzZ1g/zh-cn_image_0000002793023452.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEEC8D652D861E2A5D6C251C38D1CF588DC7AB31C0ED5768E890AC7DF3206C40)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/LSyfcjsPRUeTIf-qM_3tcA/zh-cn_image_0000002793023458.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=A30791BCA8A8DBC7DD6A05CDC961E43D8E86D7C2E750A4AA05C3AF8E56B5C740)

## 日志断点

在[BreakPoints](ide-debug-arkts-breakpoint.md#section168791742202819)某个断点的配置中，勾选以下类型的Log，可以使进程运行到断点时在Console窗口打印相应日志。

* 勾选**"Breakpoint hit"message**，程序运行到断点时，打印“Breakpoint reached”。
* 勾选**Stack trace**，程序运行到断点时，打印当前线程的堆栈。
* 勾选**Evaluate and log**，并添加表达式，程序运行到断点时，打印表达式的值。

**说明** 

未勾选Enable的断点不会打印日志，未勾选Suspend execution的断点会打印日志，不满足所设置的Condition的断点不会打印日志。

## 临时断点

在[BreakPoints](ide-debug-arkts-breakpoint.md#section168791742202819)某个断点的配置中，勾选**Remove once hit**，该断点只生效一次，生效后该断点会被删除。

## 函数断点

从DevEco Studio 6.0.0 Beta2版本开始，支持在ArkTS代码中设置函数断点。

函数断点也叫方法断点或符号断点，使用函数名设置断点，当程序运行到对应函数时，中断进程。

在[BreakPoints](ide-debug-arkts-breakpoint.md#section168791742202819)中，点击**+ > ArkTS Symbolic Breakpoints**，在弹出窗口中填写函数名，添加函数断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/CqBWjWtdRjyU2tUlq3SONw/zh-cn_image_0000002821743387.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1061D5321AEFE1B63F9ADE60D0B2C2B7DCE3C5F38C4A96C58CE923145776C08) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/eDE3_3kCRMKP3zJnTJGHAA/zh-cn_image_0000002821743383.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1DEF6DFBB8032DD6C8BD8F8A4CF47C1A85D771DD0F012D5AF8495D7F28FE1BE)

**说明** 

DevEco Studio 6.0.1 Release及以下版本，调试过程中如果命中在C++断点，则无法添加和移除ArkTS函数断点，6.0.2 Beta1及以上版本，支持添加和移除。

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。

在[BreakPoints](ide-debug-arkts-breakpoint.md#section168791742202819)中，勾选**ArkTS/JS Exception Breakpoints**，开启异常断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/0yKw91pbTHClRWFH-7XvFw/zh-cn_image_0000002821823395.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=E01E95095E9B156D4378BFD5641DB52D99FECE0CC388612F8823EB85090F40ED)

当调试应用程序中出现异常时，会在异常处高亮，并且代码左侧有![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/S-9S2RZ9RLqvgCVHiEQ23A/zh-cn_image_0000002821823407.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1504127EE933C32483F0052621EC78854D337B0C93E6FCE16BE8E5DA540F9FE)标志，并展示当前Frames和Variable，以及错误信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/-xq1wFZtT0eAExhVS3cpOw/zh-cn_image_0000002821823389.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E49AF607B9E68F7175BCFA2313BFE390E9279D1B761571F9008337388BE6078)

## 断点管理

在设置的程序断点红点处，单击鼠标右键。然后单击**More**或按快捷键**Ctrl+Shift+F8**（macOS为**Shift+Command+F8**），可以管理断点。

或者在“Debug”窗口中点击**View Breakpoints** 图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/yGsIMTyKS4SV_CDgc7kCPA/zh-cn_image_0000002793023444.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=C96D1F268A5B44955C356A35D7174F795A6AB4BFA7C3C09EC623DB01EA63AECE)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/W0KxTre-SXu_wbkGOaOrIw/zh-cn_image_0000002821743399.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5111AB89159A5F9934BD85F8498A7867075AE90627F69C91B9D53DB6EB42291)
