---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-code-completion
title: 代码生成/补全
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码生成/补全
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:58+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:ef41257dc0e595334a526f8c8f0a4b7378e3ebb869ccbfd454a63baa761c3a68
---

## 代码自动补全

提供代码的自动补全能力，编辑器工具会分析上下文，并根据输入的内容，提示可补全的类、方法、字段和关键字的名称等，支持模糊匹配。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/EB1Ucc2sQ6ypsGbqH9QSZQ/zh-cn_image_0000002827191093.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF3F8B11979CF6E9575F5A0A8E19AC99AC5A8B34855C30D814E48BDFF44075C0)

## 快速生成get/set方法

编辑器支持为类成员变量快速生成get和set方法。

将光标放置在当前类中，单击右键选择**生成...** **>** **Getter and Setter**，完成方法的快速生成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/EHPdoa11RDm9AE_3zve9PQ/zh-cn_image_0000002827191087.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=26694930728DD56B4924E056C68D1A1E63681ECD5EC74A80C89B2022587D3835)

## 代码后缀补全

进入**设置> 扩展> 代码补全**界面，勾选开启代码后缀补全功能。

编辑器支持代码后缀补全功能，在语句末尾输入'**.**'和特定的后缀字符进行联想补全。

当前后缀补全支持arg、await、else、fori、forin、forof、forr、if、instanceof、itin、log、not、notnull、null、par、return、switch、throw、try、typeof、typeofif、undef的联想。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/jDZK7XjQSAmTr7LiYaq9vQ/zh-cn_image_0000002798751160.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=228894D1B6DE81B3A4717DB94EACA416D23F6AF7E2D92FE6D82F8238AF29E339)

例如在ArkTS代码的语句末尾输入.try并选择**try补全项**，可将语句自动添加到try代码块中，并生成catch代码块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/LWXCe322REqPpw_jbly1Lw/zh-cn_image_0000002827191091.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=38845E76AD7F79FD67B845921617BF877332DA7AC945768DD751A156D5BA5AE2)

## 生成版权

编辑器支持为.ets文件快速添加版权信息。在文件任意位置单击右键并选择**生成...**，在弹窗中选择**版权**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/RwHd-okqQeWzWMIXJMdIBg/zh-cn_image_0000002827031135.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9829ECEEF8C2B9907E3330B021C0605B7C04F36C84C38888A61AD7A4E067E17)

若未配置版权模板信息，请按照提示信息，在设置下的**编辑器 > 版权**面板中，勾选**版权文本**并填写版权信息，返回文件鼠标右键选择**生成 > 版权**，则会在当前文件上方生成版权信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/nIdZYE2yQAeXPCNBPhvp8g/zh-cn_image_0000002798591246.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=803613DE27EC87FD4B7BF6FA320B514B758B5C1D7AF52152B56ECCC3C8941D9F)
