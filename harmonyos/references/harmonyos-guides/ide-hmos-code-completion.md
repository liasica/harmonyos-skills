---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-code-completion
title: 代码生成/补全
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码生成/补全
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:46+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:b10ff5cfd86b950a70d1c8cd387fcb06c3135d275120acf06c0518403692dec5
---

## 代码自动补全

提供代码的自动补全能力，编辑器工具会分析上下文，并根据输入的内容，提示可补全的类、方法、字段和关键字的名称等，支持模糊匹配。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/a7Cp-zoOQ0CV-xjudvCMBA/zh-cn_image_0000002810327120.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011646Z&HW-CC-Expire=31536000000&HW-CC-Sign=399E12AEDDCBFCE5AEBB3A82F2E57C4973DD66B5AF8568D194BD3F764E3DF2BE)

## 快速生成get/set方法

编辑器支持为类成员变量快速生成get和set方法。

将光标放置在当前类中，单击右键选择**生成...** **>** **Getter and Setter**，完成方法的快速生成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/JVM_R_YATvGfx4zXDL_6VA/zh-cn_image_0000002838367051.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011646Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF7C62C0C8B491FC3017310021D75D034969B972C4EF3AABD2DA6BFFB2514798)

## 代码后缀补全

进入**设置> 扩展> 代码补全**界面，勾选开启代码后缀补全功能。

编辑器支持代码后缀补全功能，在语句末尾输入'**.**'和特定的后缀字符进行联想补全。

当前后缀补全支持arg、await、else、fori、forin、forof、forr、if、instanceof、itin、log、not、notnull、null、par、return、switch、throw、try、typeof、typeofif、undef的联想。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/SYrdwYb6RQSYHCGPHGyPLA/zh-cn_image_0000002810327118.png?HW-CC-KV=V1&HW-CC-Date=20261230T011646Z&HW-CC-Expire=31536000000&HW-CC-Sign=18730104EE96D0C5C33BCB48485A1F45B9050C13A5C713A9706BFC1E8C3CCEC0)

例如在ArkTS代码的语句末尾输入.try并选择**try补全项**，可将语句自动添加到try代码块中，并生成catch代码块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/bZJHM2KNQ-SlHJwShX4Xmw/zh-cn_image_0000002810167134.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011646Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A597FA6C5DB841E8D8365E67F73B96FE4E0BC67B3D8A04BA47D9A19FCC9682B)

## 生成版权

编辑器支持为.ets文件快速添加版权信息。在文件任意位置单击右键并选择**生成...**，在弹窗中选择**版权**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/6l9L1cfRRc6CmsWmVxtTEA/zh-cn_image_0000002810167136.png?HW-CC-KV=V1&HW-CC-Date=20261230T011646Z&HW-CC-Expire=31536000000&HW-CC-Sign=96F832A896C18571891F01C2A81C9017670D3B777339F041ADD6DB90C0A98024)

若未配置版权模板信息，请按照提示信息，在设置下的**编辑器 > 版权**面板中，勾选**版权文本**并填写版权信息，返回文件鼠标右键选择**生成 > 版权**，则会在当前文件上方生成版权信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/NT7qtva_SdCjJ00LnrgB7A/zh-cn_image_0000002838447061.png?HW-CC-KV=V1&HW-CC-Date=20261230T011646Z&HW-CC-Expire=31536000000&HW-CC-Sign=C54159EE21EDE1D17D949F87FE9CA2EEEB32B15718481388E2E84A991BCBA36A)
