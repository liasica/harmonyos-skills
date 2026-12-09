---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-native-variables
title: 检查变量
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 检查变量
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:35+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:7d15c27cb136b50e17ff87d7601c0be3d1cd3c88ad0dd0556e601d633a4ac1b8
---

调试时，在“变量”页面查看变量，支持查看全局/静态变量、寄存器变量和局部变量。

## 查看全局/静态变量

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/oRTBKOqARVaHMtek4mJ3vw/zh-cn_image_0000002827031129.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=9411EA662F884287243506A80DE93D28034BFF7CEDF851939C37FC334394597B "单击放大")按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/kndifjGvQdijP-Edc2pHmQ/zh-cn_image_0000002798751158.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=347974853CC42119CA4A3FFB8553861AEEFE04D9A17840F237C0F2711F4AA346)按钮打开配置界面。在**调试器**中勾选**在变量面板中显示静态/全局变量**，调试过程中变量列表会展示静态/全局变量。

## 变量监视/表达式求值

通过在变量页面的输入框输入需要监控的变量或变量表达式，在每次程序停住之后会计算表达式的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/Ie84SQt3Q3-VLICuZBFz9g/zh-cn_image_0000002827191083.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=B06E7AEF2CBA2D51C69B4A9B056C6EFADFF6BAA11979878EE6D4BE13B4FE0AE6)

## 查看函数返回值

当使用“Step Out”从一个函数内步出后，变量列表中的“ReturnValues”会展示所步出函数的返回值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/Gq5PH2kRTJ6l5Bqom1su7Q/zh-cn_image_0000002798591240.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A2C843C9CD5EF51AD178D5FB08EA9B0F3E4E244400CFB261F7A26C64DB47C50)

**说明** 

* 不支持查看长度超过64位的数据结构；
* 不支持查看引用类型返回值。
