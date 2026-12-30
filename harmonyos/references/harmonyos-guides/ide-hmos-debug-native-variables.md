---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-native-variables
title: 检查变量
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 检查变量
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:52+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:be28de90d4f02bc402e056efc7caee8715d2de57be4cf4973ef493a1ec613e1c
---

调试时，在“变量”页面查看变量，支持查看全局/静态变量、寄存器变量和局部变量。

## 查看全局/静态变量

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/nsdA84iATji6L4jsF8Z1nw/zh-cn_image_0000002838446995.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=B289C633EB23650F032D31ED860307B163A814025A7BA8BB01729E7BA2136FCE "单击放大")按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/KbIsiaM-RqGmwYGhRqO7Jg/zh-cn_image_0000002810327050.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=63680BA624232BB42787A8281279C9CAC39CA9F944B9B4F0A5F93BF385E30043)按钮打开配置界面。在**调试器**中勾选**在变量面板中显示静态/全局变量**，调试过程中变量列表会展示静态/全局变量。

## 变量监视/表达式求值

通过在变量页面的输入框输入需要监控的变量或变量表达式，在每次程序停住之后会计算表达式的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/-8mc4E99QXqGtux9HHYezA/zh-cn_image_0000002838366981.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=55F259D3BF1AF57091573E83A9FABF612847616DC62F6D90070D3C4A4875F3E8)

## 查看函数返回值

当使用“Step Out”从一个函数内步出后，变量列表中的“ReturnValues”会展示所步出函数的返回值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/J69RQNxGTfmkMl_ZejYPhg/zh-cn_image_0000002838446993.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF3DC8F31B2550710247D9065FB011930F4808D71E4F0538BBEB01E34524B1C0)

**说明** 

* 不支持查看长度超过64位的数据结构；
* 不支持查看引用类型返回值。
