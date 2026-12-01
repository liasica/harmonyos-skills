---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-native-variables
title: 检查变量
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 检查变量
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:36+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:6f36cbfe9e60673f0dfb832a438e242365ed79d22cc011b42273402dc4501852
---

调试时，在“变量”页面查看变量，支持查看全局/静态变量、寄存器变量和局部变量。

## 查看全局/静态变量

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/aU5bFOMSQjCFTvroqtUbTQ/zh-cn_image_0000002820680871.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=D86B825AE9B2D1C47EA70B82A4E4BA68EFA26B9BF0E37C0BDF8FB9DA58F91C85 "点击放大")按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/70mpDZhiSx2OHnTHUKgK9A/zh-cn_image_0000002791840940.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=B758C85A9B28B71D34A2295F208E1EF7E9FA5DD670B2C502DFCCEF5FBD7B2F7E)按钮打开配置界面。在**调试器**中勾选**在变量面板中显示静态/全局变量**，调试过程中变量列表会展示静态/全局变量。

## 变量监视/表达式求值

通过在变量页面的输入框输入需要监控的变量或变量表达式，在每次程序停住之后会计算表达式的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/4Hpz4DVoRBGKbb5r5TyV-Q/zh-cn_image_0000002820680877.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=82C200FA20839A4E33939F652ABE30F5AE9FD0A16032B4A23FDB79F47DB08E7E)

## 查看函数返回值

当使用“Step Out”从一个函数内步出后，变量列表中的“ReturnValues”会展示所步出函数的返回值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/1_9LkFCfT7Gf58qnVqF4uA/zh-cn_image_0000002792000912.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=0277A9834D2BBA8EB392948807934EDC8D0F0DF9BF6BFE876B3699586B66B16C)

**说明** 

* 不支持查看长度超过64位的数据结构；
* 不支持查看引用类型返回值。
