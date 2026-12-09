---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-code-completion
title: 代码生成/补全
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码生成/补全
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:30+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:cbbe5999234660c86ade09d4116bf3eedbeda7fdb4dd94140c7f554ce70a5b0c
---

## 代码自动补全

提供代码的自动补全能力，编辑器工具会分析上下文，并根据输入的内容，提示可补全的类、方法、字段和关键字的名称等，支持模糊匹配。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/kfOxE5e8S8mt2FW0IHj6pQ/zh-cn_image_0000002827191093.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEAB10D6E43193F3CD36A411025DD8A3FB22F6298E3E999411606C261825758E)

## 快速生成get/set方法

编辑器支持为类成员变量快速生成get和set方法。

将光标放置在当前类中，单击右键选择**生成...** **>** **Getter and Setter**，完成方法的快速生成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/bd9jNP1cRRSOfmH1Lfyz6g/zh-cn_image_0000002827191087.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C658656CA553B2BE9C1B3EDA2010458CF0DA0A8393D00D888C82A5A9E6672D5)

## 代码后缀补全

进入**设置> 扩展> 代码补全**界面，勾选开启代码后缀补全功能。

编辑器支持代码后缀补全功能，在语句末尾输入'**.**'和特定的后缀字符进行联想补全。

当前后缀补全支持arg、await、else、fori、forin、forof、forr、if、instanceof、itin、log、not、notnull、null、par、return、switch、throw、try、typeof、typeofif、undef的联想。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/djeaHtoARQiSPkF8aQjajw/zh-cn_image_0000002798751160.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=D34F4D2AFFDD9CADB614FD4A766D2443BC64F6C2A0EBF94ABB63E5C5490FC774)

例如在ArkTS代码的语句末尾输入.try并选择**try补全项**，可将语句自动添加到try代码块中，并生成catch代码块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/6TgGvGmtSQW8SP0j65nHVQ/zh-cn_image_0000002827191091.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E1F6B79D58CAD9B105CD02C70DE43D26D9150BA646DFCD985CD52274D74AA07)

## 生成版权

编辑器支持为.ets文件快速添加版权信息。在文件任意位置单击右键并选择**生成...**，在弹窗中选择**版权**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/WIgRcPIDSQGy-s2iZV6sGg/zh-cn_image_0000002827031135.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=1599D2804D82A1CAA7F4D0BFF8AA29587E7024C2B2ED02CE9246A75AB5C70485)

若未配置版权模板信息，请按照提示信息，在设置下的**编辑器 > 版权**面板中，勾选**版权文本**并填写版权信息，返回文件鼠标右键选择**生成 > 版权**，则会在当前文件上方生成版权信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/jkoVSV8oRYuX9KugKgo5QA/zh-cn_image_0000002798591246.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=033B9C7283D88BA6104CC9ECEEFD3FCACCF619825C895889E25C2601E3930B53)
