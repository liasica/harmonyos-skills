---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-breakpoint
title: 使用断点
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 使用断点
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:44+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:76a2231c0972e97cc1319d7b0fa7ef4ac71c9a61d70fd43e88bedb4d7df159f8
---

DevEco Studio ArkTS代码调试支持行断点、日志断点等多种类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行，在暂停时，可以检查变量，对表达式求值，然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线，或将光标置于该行上并按**Ctrl + F8**（macOS为**Command+F8**）。

   当设置断点时，相应的代码行旁边会出现一个红点，如图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/t8yYKeGSQRyNFbbfY8Xerg/zh-cn_image_0000002810591288.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=D07CC234B1F3880DF56BDD1C48B6252F7304FF764830B65EB415D4C309ACF9F1)

   在设置的断点红点处，单击鼠标右键，在Condition中可以设置条件断点，此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/2IQHS759QGSFKfCbcyNBQQ/zh-cn_image_0000002810591302.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BF12AEB8DC383C612FAB4FF1D1907C06CFFB92ED4273CBE3E6DB642F2AE1BFA)
3. 点击Debug图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/BV8teCraRW6BTYGqTIpF4Q/zh-cn_image_0000002810431310.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFC2CDA7C40BA64A302AA117667D4068CBA3AA7696FA66D9696E04962C94BD8C)，开始调试。如果您的应用已经在运行，请点击Attach Debugger to Process图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/XgN78iedT9eoHKmCZxyE3g/zh-cn_image_0000002838711223.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC5E866927AD0B38C9FBDAAFAC40ACE2F8362010BA274E17A1334FA8A6AEFC92)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/kF4NTIUrSZKc9IHUzqJaig/zh-cn_image_0000002838591207.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=404B2697CB756B6467C9C719E7C44D338663944100AB860D4E4DC146800B39B6)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/_DTFfe44SmGfT5Vo-4NbXQ/zh-cn_image_0000002838711217.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=84B5D5B3918B877466FF61DECA4D5DE059FE5D4EA62E927054F4BA0B9DEA7E11) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/Dr8BUGcHSZmjLraUyUwmwQ/zh-cn_image_0000002838591221.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=283B2CE3E15B9CDEB9725CBDB2922A80B2C6C3E8B334E8C1ADCE3BAC47D296BC)

**说明** 

DevEco Studio 6.0.1 Release及以下版本，调试过程中如果命中在C++断点，则无法添加和移除ArkTS函数断点，6.0.2 Beta1及以上版本，支持添加和移除。

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。

在[BreakPoints](ide-debug-arkts-breakpoint.md#section168791742202819)中，勾选**ArkTS/JS Exception Breakpoints**，开启异常断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/E_pi_ZCuTCeNi0QrD-KvuQ/zh-cn_image_0000002838591215.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=94E5DAE70138E31BC7C8FF894F1957C12282D983CC58340DB4CF9756B452E5F5)

当调试应用程序中出现异常时，会在异常处高亮，并且代码左侧有![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/syp0L1hfQJ2bdLtio0h7gw/zh-cn_image_0000002810591294.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=4169FF70440AA8DBE796990DBE31E99E5281A1BCC00250B70EEC4B39D11C0349)标志，并展示当前Frames和Variable，以及错误信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/eZj3rtshTzKPDN1Hpz3Y5g/zh-cn_image_0000002810591304.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=9823AACCF273AC918DADD8E3A8CB4F1458773B78CF5F132A02EFC4E87E0FD0E4)

## 断点管理

在设置的程序断点红点处，单击鼠标右键。然后单击**More**或按快捷键**Ctrl+Shift+F8**（macOS为**Shift+Command+F8**），可以管理断点。

或者在“Debug”窗口中点击**View Breakpoints** 图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/IiAECwOzRn-Kt_29x5tIvw/zh-cn_image_0000002838591213.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=799D4A071C753744A910F90325CFDD0B1C957976A9A5830E30DB4C81FDBF9929)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/brwNeProQIq1kzsuKNLTkA/zh-cn_image_0000002810591286.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D144B51AF799D5A5C34474DAE45F7279F429FCEB1737D6095F7DD30A49AE7B0)
