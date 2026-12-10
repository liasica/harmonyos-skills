---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-native-variables
title: 检查变量
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 检查变量
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:04+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:a1f1a972fc625163d5a53630fee795b064ffa4a626ee93640af4c2a65c543429
---

调试时，在“变量”页面查看变量，支持查看全局/静态变量、寄存器变量和局部变量。

## 查看全局/静态变量

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/f8hpz6y6Sa604sgYrj8HoA/zh-cn_image_0000002827031129.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=86698B7EB57E63C1336EC205E001D8135E64BFC65965A7DCF93CBC064CEDED54 "单击放大")按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/MEawqu0pSoK1fgPKJkx3TQ/zh-cn_image_0000002798751158.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=656B27670E2AAB0322106C95BEA979ECDA7C1CC88EE7347B0D2CD08F502DCE61)按钮打开配置界面。在**调试器**中勾选**在变量面板中显示静态/全局变量**，调试过程中变量列表会展示静态/全局变量。

## 变量监视/表达式求值

通过在变量页面的输入框输入需要监控的变量或变量表达式，在每次程序停住之后会计算表达式的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/A0pLBpeKT9O_CV6t-SxmAQ/zh-cn_image_0000002827191083.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=072DAFA5F2ABCC877DBCF39AFBB81D67D267D7B8EB24F593173B1786052BBDC8)

## 查看函数返回值

当使用“Step Out”从一个函数内步出后，变量列表中的“ReturnValues”会展示所步出函数的返回值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/hGsQd_Q2SpmjP72VPwc2sw/zh-cn_image_0000002798591240.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE628CCF2A12E6C076936161086B0D5C91BF12F026B7CD8A20254387A2127332)

**说明** 

* 不支持查看长度超过64位的数据结构；
* 不支持查看引用类型返回值。
