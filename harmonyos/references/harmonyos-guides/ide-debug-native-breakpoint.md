---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-native-breakpoint
title: 使用断点
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 使用断点
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:37+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:ba7edeebb752c2bbb3098c97c7768468d5d6fdb4a8a7b8e8b4b90c2bcbe53873
---

点击**View Breakpoints** 图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/wS2WWdqzTX2wpp3lcMZtcw/zh-cn_image_0000002821742715.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E33F9AEE98BC10BE85C60469A3F0CA7646F2BE61CC5E05893DEE5AE52789994)可以打开断点管理界面，您可以在断点管理界面查看或更改您的断点。

* 勾选 Enable ，使能该断点。
* 勾选 Suspend execution ，使程序运行到断点时中断。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/dIjdYVPvQ3yCpOaU0mNimg/zh-cn_image_0000002792862800.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=32FF27754076E6D3CB83B1BBEB49793F8CC0920A384241776D90083B80B2FBD8)

## 条件断点

在某个断点的配置中，勾选Condition，并设置表达式作为条件，使程序运行到断点且满足设置的条件时才会中断进程。

## 日志断点

在某个断点的配置中，勾选以下类型的log，可以使进程运行到断点时在 console 窗口打印相应 log。

* 勾选“Breakpoint hit”message，程序运行到断点时，打印“Breakpoint reached”。
* 勾选 Stack trace，程序运行到断点时，打印当前线程的堆栈。
* 勾选 Evaluate and log，并添加表达式，程序运行到断点时，打印表达式的值。

**说明** 

未勾选 Enable 的断点不会打印日志，未勾选 Suspend execution 的断点会打印日志，不满足所设置的 Condition 的断点不会打印日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/0YjOiU1ZTFKx3qELQbzY2Q/zh-cn_image_0000002792862810.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8AE3F8212A5410D6D815CFFFB8459E25B250A945662179B2903782730F00D56)

## 临时断点

在某个断点的配置中，勾选 Remove once hit，该断点只生效一次，生效后该断点会被删除。

## 函数断点

也叫方法断点或符号断点，使用函数名设置断点，当程序运行到对应函数时，中断进程。

在断点管理界面中点击“+”->“Cpp Symbolic Breakpoints”，在弹出窗口中填写函数名和模块名（模块名可缺省），添加函数断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/_vICAroSQYauXUWS4Xu2dg/zh-cn_image_0000002821822715.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED553780079FEF5A56B486264324455F07DC091FA62E55AB1CEDDD00DDC068CC)

## 异常断点

异常断点可以使程序运行到抛异常或捕获异常的代码处停住。

**说明** 

其他系统异常，如 SIGSEGV 等信号异常会默认捕获并中断进程。

在断点管理界面中点选 “Cpp Exception Breakpoints” 下的 “Any exception”，勾选 Enable 使能异常断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/OewrxAcqRz-vl112LdZCHg/zh-cn_image_0000002792862802.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=26B871C57DE01648B4A9304C615E2F5FE12DB4DA5ADFE9D1B2D76C697EAF712B)

## 数据断点

支持三种类型的数据断点，即变量被读、被写、被读写时中断进程。

在变量列表中对某一个变量右键，在菜单中选择添加数据断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/fwtJ9uJlRKClFFVSwVuRxw/zh-cn_image_0000002792862806.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2E088BF8D5171142310E3BD639AAE9CE597C50EF21F853FC7ABB54162C85E86)

在断点管理界面进行查看和修改。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/W8kPVSTTTzSwJwgZkqXC1A/zh-cn_image_0000002821742707.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=0265DC339965F1CE404198986D1346D1A5D3F6E5BFB69104166A93CFD0B5932D)

**说明** 

1. 数据断点支持的类型受硬件限制，支持设置数据断点的变量类型 size 不能超过硬件支持的范围；
2. 受硬件限制，最多同时设置 2 个数据断点；
3. 对局部变量设置的数据断点，需要在离开作用域时手动删除，否则会由于变量地址被重用导致进程中断。
