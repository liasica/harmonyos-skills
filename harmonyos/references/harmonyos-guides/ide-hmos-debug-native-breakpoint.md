---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-native-breakpoint
title: 使用断点
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 使用断点
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:36+08:00
doc_updated_at: 2026-11-23
content_hash: sha256:1db2e9080f951fcbd8c358494da7ed25b0d94280335f218a03d0a85aee95862f
---

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/hCoKC4QQQlGAc4vJOB9nzg/zh-cn_image_0000002820720955.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=32EF13BDFDD6699ABD417D991447466569E8DB8A775BD2F210E9C97EDD92D8AE "点击放大")图标，打开断点管理界面进行断点管理。

* 勾选复选框，启用该断点。
* 取消勾选复选框，禁用该断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/bV6MXtblTsyKdkYpHDHxYQ/zh-cn_image_0000002791841014.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=F203C76C69EA73E5732AE7E1560B77395C767B5575EBA376D362B4FA15C76300)

## 条件断点

在编辑器行号侧边栏单击鼠标右键，选择**添加条件****断点**并在输入框中设置表达式作为条件，使程序运行到断点且满足设置的条件时才会中断进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/uT68A_reR1aaG6NUtNIdIg/zh-cn_image_0000002792000990.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=01887B3513CD6C7EF099584F194214F3AF40DBB6F7EF4CBC12BC22D41763A1F9)

## 日志断点

在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点，在输入框中添加表达式，可以使进程运行到断点时在console窗口打印相应日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/rDhY8IGNRb2eZkWG9Jy80w/zh-cn_image_0000002791841020.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=48A006AE205A2C13DB3CBEB46447E05F7029B13F0978BD317C79B2EDE23A1681)

**说明** 

未勾选**启用**的断点不会打印日志。

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/bC_ScI9YSAuiGC2uyLI7NQ/zh-cn_image_0000002791841012.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D759263A9FC59E518DFA3AC48CB22733705B1A362AF1024484DE005639B40C9 "点击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/yGrFdwu2Ql6wHWoL8NkS5Q/zh-cn_image_0000002820680949.gif?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=97FB6E658BCA7A0E9D2ED4C87BD33268DB2C59358C11C8C8997DBDDE55A67C88 "点击放大")

## 函数断点

也称为方法断点或符号断点，使用函数名设置断点，当程序运行到对应函数时，中断进程。

在断点管理界面中点击“+”，在弹出窗口中填写函数名，添加函数断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/KmU6SfB6SsOS2LAq4Q3rmQ/zh-cn_image_0000002792000986.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=89EC2B094C02CDF4BED03192404D9C7825842F774A3611879448DE73F38EA89F)

## 异常断点

异常断点可以使程序运行到抛异常或捕获异常的代码处停住。

**说明** 

其他系统异常，如SIGSEGV等信号量异常会默认捕获并中断进程。

在断点管理界面中勾选**catch catch**和**catch throw**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/JLqxn8aKSFOLdo_Rjzkh_w/zh-cn_image_0000002820680947.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE78DF2B5F361093801999DC5B3F4981B3C1E08E2CE6FD6540EECD76F81E4E03)

## 数据断点

支持三种类型的数据断点，即变量被读、被写、被读写时中断进程。

在变量列表中对某一个变量右键，在菜单中选择添加数据断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/aWBtrLTNQAql7MiXTrAPRw/zh-cn_image_0000002791841016.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC7BDF7D00722D435DA7F64E445CF41578333939FC09388445B7D19E51F985F5)

在断点管理界面进行查看和禁用/启用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/8bVreWJqSpSMUFevdJ5CvQ/zh-cn_image_0000002820680951.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=569F53A29F1D6DA8167B6F8511A74A034581CB9F341AB9DD6EF44CCF81103350)

**说明** 

1. 数据断点支持的类型受硬件限制，支持设置数据断点的变量类型size不能超过硬件支持的范围；
2. 受硬件限制，最多同时设置2个数据断点；
3. 对局部变量设置的数据断点，需要在离开作用域时手动删除，否则会由于变量地址被重用导致进程中断。
