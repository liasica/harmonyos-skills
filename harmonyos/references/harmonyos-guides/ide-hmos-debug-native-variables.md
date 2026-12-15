---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-native-variables
title: 检查变量
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 检查变量
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:03+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:c5338398d0543d8b62b957258dc100375e5b018c43392678fc9a6eff884b9824
---

调试时，在“变量”页面查看变量，支持查看全局/静态变量、寄存器变量和局部变量。

## 查看全局/静态变量

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/-FvfPnyKShuhdnpmTaDJCw/zh-cn_image_0000002827031129.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=901FF9CD6599A6E26570267E1D64BF93F41697F737B182086A9976AD05EE5DAF "单击放大")按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/M4m5ETFXRnunjcIIuzF_tw/zh-cn_image_0000002798751158.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB71EDB39B6BE108E344EAF80E1C810A7C91E1F8682506D8A702F8DFBE131728)按钮打开配置界面。在**调试器**中勾选**在变量面板中显示静态/全局变量**，调试过程中变量列表会展示静态/全局变量。

## 变量监视/表达式求值

通过在变量页面的输入框输入需要监控的变量或变量表达式，在每次程序停住之后会计算表达式的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/ts1Vzu4TQ5G1JSS7ToP69g/zh-cn_image_0000002827191083.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=3187875948C1AF3356883285E3C344DF0BE3328E42E51CB397C01E3445402C6C)

## 查看函数返回值

当使用“Step Out”从一个函数内步出后，变量列表中的“ReturnValues”会展示所步出函数的返回值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/RVD_R-inSCKi7FaF2as3bw/zh-cn_image_0000002798591240.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=182792DC5BBF1AE2B0C1894AD9F0D1BD9DB03CEFFAC8902A7571F2B18AB8D336)

**说明** 

* 不支持查看长度超过64位的数据结构；
* 不支持查看引用类型返回值。
