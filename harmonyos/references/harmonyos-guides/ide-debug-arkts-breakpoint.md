---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-breakpoint
title: 使用断点
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 使用断点
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:17+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:e1bbb428c4a6525e3a8da90183f01fa339eba3902e8ff2d71cfea6912d2bba06
---

DevEco Studio ArkTS代码调试支持行断点、日志断点等多种类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行，在暂停时，可以检查变量，对表达式求值，然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线，或将光标置于该行上并按**Ctrl + F8**（macOS为**Command+F8**）。

   当设置断点时，相应的代码行旁边会出现一个红点，如图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/cFOMKn3HTAqQSQ1-Gx22ZQ/zh-cn_image_0000002793023456.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=F66EB6B5B6DCF6B7E6EE5C0F84C44086413F7161BCC7868C042A742652B57AD8)

   在设置的断点红点处，单击鼠标右键，在Condition中可以设置条件断点，此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/cyXHyvuHSsqzDHk8xhQ4eA/zh-cn_image_0000002793023462.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=0224125500FE5596EAFCE82B2CA786355A79C1FFA4B934F27CFBD6D830A55F5B)
3. 点击Debug图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/UWdy_7E4SPaNWI54g9DGpw/zh-cn_image_0000002821823399.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=985DE105804CAB4637B9E75B3F77D32CB541D4650B200DA216C33F314F8BE78D)，开始调试。如果您的应用已经在运行，请点击Attach Debugger to Process图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/jU9mXKMMRG2171-_0-9hpQ/zh-cn_image_0000002793023452.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=E003847C4E84311B9463747C42DA6CE832FBDA3CECA8AB794BA45B20F1CA830F)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/jC-DCU1WR4m3uw-S3CbM2A/zh-cn_image_0000002793023458.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=4361DD78DEBE94BF67836DF2D90F4B9A47109BAC524B0038F69FF3B720E2E079)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/eg5-SbIOTQCwdq81QywfhQ/zh-cn_image_0000002821743387.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=84A2A4B822A5D55D3D322C163D903580A586E4450C1E6772A941DEE2B773CC52) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/taPFCSZxShSzWerI9HchTA/zh-cn_image_0000002821743383.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9418C5E0EB8D1F2210AA7B13D6D190D40DC35592DF399C81E3D4CB997EFABD0)

**说明** 

DevEco Studio 6.0.1 Release及以下版本，调试过程中如果命中在C++断点，则无法添加和移除ArkTS函数断点，6.0.2 Beta1及以上版本，支持添加和移除。

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。

在[BreakPoints](ide-debug-arkts-breakpoint.md#section168791742202819)中，勾选**ArkTS/JS Exception Breakpoints**，开启异常断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/CXpZbc2tQpmPzDkgKdTpYw/zh-cn_image_0000002821823395.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=41F648BAB8B6F4B8267CD1246DCDFDF34A16F811E9A10537C3AE974A7F304FF2)

当调试应用程序中出现异常时，会在异常处高亮，并且代码左侧有![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/-N3Sd_kMQya2b9o4cyp8sw/zh-cn_image_0000002821823407.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=35A5996CB89F3E22B5997B15274AB7D29A6DA619F2E565B5347B8E44F969B7BD)标志，并展示当前Frames和Variable，以及错误信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/mTSMBAMdRF-ZrX3if-rBuQ/zh-cn_image_0000002821823389.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=758E3578B54585A378FFFD85D6B4645E01AD1163E325ED8FC3B36F8451C0F4B3)

## 断点管理

在设置的程序断点红点处，单击鼠标右键。然后单击**More**或按快捷键**Ctrl+Shift+F8**（macOS为**Shift+Command+F8**），可以管理断点。

或者在“Debug”窗口中点击**View Breakpoints** 图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/_UmhdgGWRTenyIUD676nrg/zh-cn_image_0000002793023444.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9E91CE7BD49DA27EA6A83284032264C6E3A36F4054A1E1F861061920107C7AA)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/jWauG2eXSfi8Hamqi7VXcw/zh-cn_image_0000002821743399.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E20F5E6F1007543E251E518BC71D5F373C316D9C553F27858B4E13392E13C7B)
