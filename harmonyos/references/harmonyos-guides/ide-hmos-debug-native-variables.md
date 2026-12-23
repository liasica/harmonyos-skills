---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-native-variables
title: 检查变量
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 检查变量
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:57+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:d5f867619a6038e72f4cbbd4ccb7a6c4d58098d111ab1c0946c2c855f7d530f6
---

调试时，在“变量”页面查看变量，支持查看全局/静态变量、寄存器变量和局部变量。

## 查看全局/静态变量

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/GJnv-iZiR1qFX-2eu91VTw/zh-cn_image_0000002838446995.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9451942BE860E0240068A37A255E861E48761B0BB4AA740A4A3C6C0BBF4B88C "单击放大")按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/wcXsfr9dSXCocDAWNg5BEA/zh-cn_image_0000002810327050.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=37289BE03980FC30BC38343CBCBFF732411783A7269F42947684BDDBE3F8D3C9)按钮打开配置界面。在**调试器**中勾选**在变量面板中显示静态/全局变量**，调试过程中变量列表会展示静态/全局变量。

## 变量监视/表达式求值

通过在变量页面的输入框输入需要监控的变量或变量表达式，在每次程序停住之后会计算表达式的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/Ds3yiCVJRTG2j4Y21EobKw/zh-cn_image_0000002838366981.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=87ABC441E990AA6FA0154B6E405985F5AB58CCF115932FCD8C00DC9BC99D87B3)

## 查看函数返回值

当使用“Step Out”从一个函数内步出后，变量列表中的“ReturnValues”会展示所步出函数的返回值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/5_3UBqzdRL2qZgYpwuwykA/zh-cn_image_0000002838446993.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=F926E479C0BFD0F8485B39F76216D1E2BFE25B017C6749CC1B2F94F1F44934B6)

**说明** 

* 不支持查看长度超过64位的数据结构；
* 不支持查看引用类型返回值。
