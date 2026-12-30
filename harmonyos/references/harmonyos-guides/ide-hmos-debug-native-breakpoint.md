---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-native-breakpoint
title: 使用断点
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 使用断点
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:52+08:00
doc_updated_at: 2026-11-23
content_hash: sha256:25c92f3783eed1554322d5a97722e0b32d9236088dba5854f7ddff05c0428ac0
---

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/cbDZddGiQpaNSRx0jhWnoA/zh-cn_image_0000002810167064.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=697559478F8D98D91D58674F3F4DE69486C04D694EB0177BF3724CDF65EE2E59 "单击放大")图标，打开断点管理界面进行断点管理。

* 勾选复选框，启用该断点。
* 取消勾选复选框，禁用该断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/UJw9xffETwKplaQfpYkq8A/zh-cn_image_0000002810327056.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC9246DB7F2334FFC928A21ED9035BEFCF0F9530BA455FE2FE0A302DBC142C4D)

## 条件断点

在编辑器行号侧边栏单击鼠标右键，选择**添加条件****断点**并在输入框中设置表达式作为条件，使程序运行到断点且满足设置的条件时才会中断进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/UMcZWt6PSharaTXl9iUrtg/zh-cn_image_0000002838447005.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=3554510CFB03A6A430A0D3746C9DBBFFF3D338BA9ABE9EBBAF5C642DFA0DE4B8)

## 日志断点

在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点，在输入框中添加表达式，可以使进程运行到断点时在console窗口打印相应日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/sPLVZTGPQBq7qtBSLGJJsA/zh-cn_image_0000002838446999.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=09BC5F8D0A43A6882D763A72DBEB9D7711303DAF9B92923BD5B811671B0AD903)

**说明** 

未勾选**启用**的断点不会打印日志。

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/ecW_7iNCT8a_wSxi0n_lhw/zh-cn_image_0000002810167066.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C0075959DCB901561BA4EFCA1EBFBD5CB3419751597D1135EAD44C0C88C1E0D "单击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/k35OfaquQdOaO0g90dWKWQ/zh-cn_image_0000002838366985.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBF225F4D8C0FF8DE426B9811D72DE431B6F2165D350923F58D77C1F70A42DBA "单击放大")

## 函数断点

也称为方法断点或符号断点，使用函数名设置断点，当程序运行到对应函数时，中断进程。

在断点管理界面中点击“+”，在弹出窗口中填写函数名，添加函数断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/C-ZfNvIxRsG-_yNTlqCheA/zh-cn_image_0000002838366995.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=E240EB32163ACBD7C052270F058DA39DF572587F7E1D559454967EFB0552EF9E)

## 异常断点

异常断点可以使程序运行到抛异常或捕获异常的代码处停住。

**说明** 

其他系统异常，如SIGSEGV等信号量异常会默认捕获并中断进程。

在断点管理界面中勾选**catch catch**和**catch throw**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/SmpcaK7GSjCqiMaNQWcZ7g/zh-cn_image_0000002838366991.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDA53D122FFA6E6617DE42DEDD4B4E8171DAA34D8CDA090EC2856EFEE91FB4F1)

## 数据断点

支持三种类型的数据断点，即变量被读、被写、被读写时中断进程。

在变量列表中对某一个变量右键，在菜单中选择添加数据断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/PSWx0eo1RluuxG5zg_4TlQ/zh-cn_image_0000002810167072.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=66399471A9D1E77D9D150F90898EF0F5CF121782BB1DBE8EED4A1107FCC83E6A)

在断点管理界面进行查看和禁用/启用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/zI-XVUsuQdmZFAAaLpVQOw/zh-cn_image_0000002810327052.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=37FE71EF805775553C0941ED649F518DC489A2BE48C93E3CB526BFF1CE6F07DB)

**说明** 

1. 数据断点支持的类型受硬件限制，支持设置数据断点的变量类型size不能超过硬件支持的范围；
2. 受硬件限制，最多同时设置2个数据断点；
3. 对局部变量设置的数据断点，需要在离开作用域时手动删除，否则会由于变量地址被重用导致进程中断。
