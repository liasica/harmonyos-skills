---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-native-breakpoint
title: 使用断点
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 使用断点
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:35+08:00
doc_updated_at: 2026-11-23
content_hash: sha256:ee3a84d7942d6927cf2191fb6e7327f917ce26957924151028c9c610ef411877
---

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/sQ7oJ6F-SxqiwhJ6iJBsfw/zh-cn_image_0000002827191047.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=756BBFB9CBFC9A5C1E97D7E430AF5E8EDB7F09A9BF40842FE02E5F7BA49F35D4 "单击放大")图标，打开断点管理界面进行断点管理。

* 勾选复选框，启用该断点。
* 取消勾选复选框，禁用该断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/Dbh0xi0zS2erqJDv38PHIw/zh-cn_image_0000002827031089.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=C11FE554F41161137775FD106DF47A42A98E82DBC1FAC8E89B69B45E5B2C2E99)

## 条件断点

在编辑器行号侧边栏单击鼠标右键，选择**添加条件****断点**并在输入框中设置表达式作为条件，使程序运行到断点且满足设置的条件时才会中断进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/Dgrhb8ssSkm0O_5ewefB5Q/zh-cn_image_0000002798591206.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1A779D3A7038A3D6FB2DAED11DF75B562A9BF9D05780B25DBA662907985C374)

## 日志断点

在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点，在输入框中添加表达式，可以使进程运行到断点时在console窗口打印相应日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/T5x1i0v7RoaBtkBamapUTw/zh-cn_image_0000002827031093.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FAD9B190CC250AC901B3E33E16BA73D1575639C766AC1C20AB173C3EDDB979A)

**说明** 

未勾选**启用**的断点不会打印日志。

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/fh1C_PwtSaeKqo44R10_Mg/zh-cn_image_0000002798751118.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CC6EA2E6D1FF51EC4675C375577688012A9B8487734D619631E044EB4245497 "单击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/x6BDNmpTSqy9Y3slaSdAHA/zh-cn_image_0000002798751122.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C544FA2F385559FE031E7AFFEAC8309E65F284B68E8C228CC0B5111B865CA86 "单击放大")

## 函数断点

也称为方法断点或符号断点，使用函数名设置断点，当程序运行到对应函数时，中断进程。

在断点管理界面中点击“+”，在弹出窗口中填写函数名，添加函数断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/2_zkLh7nT_2laAxtSirnZg/zh-cn_image_0000002798591200.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=553AEED4D02A74C3E85B88D69DBF3FE53963DB80E729225E1629539BFCA80182)

## 异常断点

异常断点可以使程序运行到抛异常或捕获异常的代码处停住。

**说明** 

其他系统异常，如SIGSEGV等信号量异常会默认捕获并中断进程。

在断点管理界面中勾选**catch catch**和**catch throw**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/bh0lNT5FQUC6t1Pbj-DevQ/zh-cn_image_0000002827191049.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B426AE8F57904FA3DDA5CEC23BD5BD047CF68EF18DC708790DFA3357F789975)

## 数据断点

支持三种类型的数据断点，即变量被读、被写、被读写时中断进程。

在变量列表中对某一个变量右键，在菜单中选择添加数据断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/TPXU8nP_QOCuXHO0cDyBGA/zh-cn_image_0000002827191045.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D3F6FDE57694CA0F6E3A89260EF81407D13CF5529104FCE88189F9FB95FE62E)

在断点管理界面进行查看和禁用/启用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/0mdtCCP7QyiGycm3cuYKYQ/zh-cn_image_0000002798751120.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=97432B46EABE653BB39ED98423123E373B536272E640CBE5F2B55E1E8F79D0E7)

**说明** 

1. 数据断点支持的类型受硬件限制，支持设置数据断点的变量类型size不能超过硬件支持的范围；
2. 受硬件限制，最多同时设置2个数据断点；
3. 对局部变量设置的数据断点，需要在离开作用域时手动删除，否则会由于变量地址被重用导致进程中断。
