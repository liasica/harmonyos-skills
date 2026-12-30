---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-breakpoint
title: 使用断点
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 使用断点
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:37+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:2eb0321779c10cf85db781d4a7da47025551bf4b36036740b2cd6380ce74cdd5
---

DevEco Studio ArkTS代码调试支持行断点、日志断点等多种类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行，在暂停时，可以检查变量，对表达式求值，然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线，或将光标置于该行上并按**Ctrl + F8**（macOS为**Command+F8**）。

   当设置断点时，相应的代码行旁边会出现一个红点，如图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/cEI-iA87S06rY-zAKNRrIg/zh-cn_image_0000002793023456.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9AF95C8157EB27C7DF645AC0536767DCFB99E088CFB463DB85567A372B34021)

   在设置的断点红点处，单击鼠标右键，在Condition中可以设置条件断点，此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/D8auFetPQ--Aw2wcmb182g/zh-cn_image_0000002793023462.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DE45C043C298534F73C76654CDA0DC157F3CDD343C60DE2ED0E562922811822)
3. 点击Debug图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/3jS6THTzR3miymXAq07tOw/zh-cn_image_0000002821823399.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=113254ADB9887853725F701867EDE535EAE2D6A9CA21FC5C7E8DE84F817D4A05)，开始调试。如果您的应用已经在运行，请点击Attach Debugger to Process图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/7mpWrGp0Sg2x9ldb0IamhQ/zh-cn_image_0000002793023452.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E44F918BB3CE9A96CF1FCC8F36F6D5259DB8FC497F2621AE3E8BE9157B67251)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/xuIUwqpOQq6gMwIb5o8jew/zh-cn_image_0000002793023458.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF8F5733020C51584767F78F836B0953AA18483DACA28E98ACE0695AC31B2FD0)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/mlIx6XcMSrWQukwN1tkgPw/zh-cn_image_0000002821743387.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=A37A9DF7A0067880FF8BDFEFCFD190CB3BFBB6C65A0A4F095B3A9FA2A58145D7) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/MfFHDKMdR9KguWY8Ylp9TQ/zh-cn_image_0000002821743383.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8BB873E671CC3CC44548FABC8474F756B51C89584C7122274EC9F215675F729)

**说明** 

DevEco Studio 6.0.1 Release及以下版本，调试过程中如果命中在C++断点，则无法添加和移除ArkTS函数断点，6.0.2 Beta1及以上版本，支持添加和移除。

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。

在[BreakPoints](ide-debug-arkts-breakpoint.md#section168791742202819)中，勾选**ArkTS/JS Exception Breakpoints**，开启异常断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/TKj9rTnHQbOcx1cTvUrbFw/zh-cn_image_0000002821823395.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F333456B9FBE3AFF981B1C57C7DEA5534B2167839FAEDCD097B448CAE26C14E)

当调试应用程序中出现异常时，会在异常处高亮，并且代码左侧有![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/_OV5MmkFSCmHp3oZmC085A/zh-cn_image_0000002821823407.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=F84C4A7C91EA2FB60387F9CF4123B23969A065DB8B1EF8EF00E1752B6A7B6032)标志，并展示当前Frames和Variable，以及错误信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/mKqwPhGvTjKVBd0N_658Uw/zh-cn_image_0000002821823389.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA973991CA2AAC883C4D8AA4F9241DB5C1CF3A302C900F8AE5EA05AE1BDE0DA2)

## 断点管理

在设置的程序断点红点处，单击鼠标右键。然后单击**More**或按快捷键**Ctrl+Shift+F8**（macOS为**Shift+Command+F8**），可以管理断点。

或者在“Debug”窗口中点击**View Breakpoints** 图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/ALmbdLAHTrq8Morb0YfweA/zh-cn_image_0000002793023444.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE2D034E90E74B590DA13CE41BB061EC3A8EFB9CEB7D8899FE5718EB612B171E)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/mNzZx3cPRlWjHKuX2C1e-Q/zh-cn_image_0000002821743399.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB0BEFD8F52E851992ED8F1EC747AA3A709E9F68023CB896E3E3850E5DE234A2)
