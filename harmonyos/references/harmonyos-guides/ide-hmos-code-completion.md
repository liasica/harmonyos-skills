---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-code-completion
title: 代码生成/补全
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码生成/补全
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:58+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:89fba1b01a41e1ab50beecd6156b2b1d4b46407916497123d6df3bfdc8db1857
---

## 代码自动补全

提供代码的自动补全能力，编辑器工具会分析上下文，并根据输入的内容，提示可补全的类、方法、字段和关键字的名称等，支持模糊匹配。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/f9NNhbd_RhWWfWPSNMmyuA/zh-cn_image_0000002827191093.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=20432FA275A6E06CC37952DD09A2FE39E088B1C20DABD017B3EA6035E597BD15)

## 快速生成get/set方法

编辑器支持为类成员变量快速生成get和set方法。

将光标放置在当前类中，单击右键选择**生成...** **>** **Getter and Setter**，完成方法的快速生成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/AlWBb2BYTKGbbL-FrJohGg/zh-cn_image_0000002827191087.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C4CC795A13BE204477D4F3B3F816B08A3E01CF994548C43D804C9AF0BAADA8C)

## 代码后缀补全

进入**设置> 扩展> 代码补全**界面，勾选开启代码后缀补全功能。

编辑器支持代码后缀补全功能，在语句末尾输入'**.**'和特定的后缀字符进行联想补全。

当前后缀补全支持arg、await、else、fori、forin、forof、forr、if、instanceof、itin、log、not、notnull、null、par、return、switch、throw、try、typeof、typeofif、undef的联想。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/8pdsBvhhQEeUWB6pKNLvCQ/zh-cn_image_0000002798751160.png?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC1F1DA33A7D005A621B80C14365AA7003F3F9ED1F09D42B69F9170413AC0F2C)

例如在ArkTS代码的语句末尾输入.try并选择**try补全项**，可将语句自动添加到try代码块中，并生成catch代码块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/HV3Gm_egS8ekXSAmliimhA/zh-cn_image_0000002827191091.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE3DFA583AA65E11C746554F8081A66E82BF3078CB2357E0B4601C499CFB2D43)

## 生成版权

编辑器支持为.ets文件快速添加版权信息。在文件任意位置单击右键并选择**生成...**，在弹窗中选择**版权**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/PBXPZnNARyCb3N2Vt51b3A/zh-cn_image_0000002827031135.png?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C242E51C89A644F7FAC615F77AA2E9D5DCA2766C2A2CE0FC2CBED9E33637F20)

若未配置版权模板信息，请按照提示信息，在设置下的**编辑器 > 版权**面板中，勾选**版权文本**并填写版权信息，返回文件鼠标右键选择**生成 > 版权**，则会在当前文件上方生成版权信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/JtbEeMBpRcaEp4_4e4qZyA/zh-cn_image_0000002798591246.png?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2E127B9C4002C449491F84DF2C81D22839163606A99A806AC64580F46EB2600)
