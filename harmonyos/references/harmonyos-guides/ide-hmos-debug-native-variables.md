---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-native-variables
title: 检查变量
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 检查变量
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:46+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:726ff68d642f2adf89d7f7d68db01f00ab7f57dccaa2b12bc0e01f98a1da22d4
---

调试时，在“变量”页面查看变量，支持查看全局/静态变量、寄存器变量和局部变量。

## 查看全局/静态变量

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/7D-mNX2yTiO9Lr5q3QHs9g/zh-cn_image_0000002838446995.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D21D2DE8EEEDF991E5856C0CC419693164E6A0C5867CD21516583F172840AD1 "单击放大")按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/zKA7mjqTQzuxuUeoKj37-Q/zh-cn_image_0000002810327050.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=19748BAE78DDD590D7F9C3C0F59D7C213478EC79FEB99ED966E809D09AC7CD38)按钮打开配置界面。在**调试器**中勾选**在变量面板中显示静态/全局变量**，调试过程中变量列表会展示静态/全局变量。

## 变量监视/表达式求值

通过在变量页面的输入框输入需要监控的变量或变量表达式，在每次程序停住之后会计算表达式的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/VpSAVOYJQVeZSUdrm0nwww/zh-cn_image_0000002838366981.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACC2A0EAB10CF3DD0DFEA3E7AFD07BF1C9247CBEF7960033DFF59E5D61420316)

## 查看函数返回值

当使用“Step Out”从一个函数内步出后，变量列表中的“ReturnValues”会展示所步出函数的返回值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/kdwrRezMTIqL7ti7gQ6EMw/zh-cn_image_0000002838446993.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=01AB855F3EC556167DA9D68468152B79ABC623D6C740644EE8A3461B73810051)

**说明** 

* 不支持查看长度超过64位的数据结构；
* 不支持查看引用类型返回值。
