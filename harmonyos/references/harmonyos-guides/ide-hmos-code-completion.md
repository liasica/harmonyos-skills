---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-code-completion
title: 代码生成/补全
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码生成/补全
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:42+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:4ef58d4fe40759adf65d7efac6cb12c76163c6af80ffb2ebacf8e1bb470dffc2
---

## 代码自动补全

提供代码的自动补全能力，编辑器工具会分析上下文，并根据输入的内容，提示可补全的类、方法、字段和关键字的名称等，支持模糊匹配。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/O6vmjltNTYOJHMnychza1w/zh-cn_image_0000002810327120.gif?HW-CC-KV=V1&HW-CC-Date=20261217T232742Z&HW-CC-Expire=31536000000&HW-CC-Sign=52D00ABB7CB5E7BF2B2FBC790814C0A158A3451ABE9BF37E6594FE5E28F7889B)

## 快速生成get/set方法

编辑器支持为类成员变量快速生成get和set方法。

将光标放置在当前类中，单击右键选择**生成...** **>** **Getter and Setter**，完成方法的快速生成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/au5QVxb3QBGCMJqemyX52w/zh-cn_image_0000002838367051.gif?HW-CC-KV=V1&HW-CC-Date=20261217T232742Z&HW-CC-Expire=31536000000&HW-CC-Sign=07B54022947CAF5EB8A2EE091AF69A6B48FE300BF3B098112720C1B964FE183F)

## 代码后缀补全

进入**设置> 扩展> 代码补全**界面，勾选开启代码后缀补全功能。

编辑器支持代码后缀补全功能，在语句末尾输入'**.**'和特定的后缀字符进行联想补全。

当前后缀补全支持arg、await、else、fori、forin、forof、forr、if、instanceof、itin、log、not、notnull、null、par、return、switch、throw、try、typeof、typeofif、undef的联想。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/b9UJ1ILGTrCo2qAdREIhcg/zh-cn_image_0000002810327118.png?HW-CC-KV=V1&HW-CC-Date=20261217T232742Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4ADF381555B2D3B3267C0572D34C7A7B9B6EF822165E6470AB73158C4DB8B70)

例如在ArkTS代码的语句末尾输入.try并选择**try补全项**，可将语句自动添加到try代码块中，并生成catch代码块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/s1ML_56KTnGzMixn1JmxrQ/zh-cn_image_0000002810167134.gif?HW-CC-KV=V1&HW-CC-Date=20261217T232742Z&HW-CC-Expire=31536000000&HW-CC-Sign=08D468B1E03BE35BDF55461C8E767C493B0A5D2CAFF120C25B0A016457FB7FD8)

## 生成版权

编辑器支持为.ets文件快速添加版权信息。在文件任意位置单击右键并选择**生成...**，在弹窗中选择**版权**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/UGSJuCyWQTOIWyirQj2r3Q/zh-cn_image_0000002810167136.png?HW-CC-KV=V1&HW-CC-Date=20261217T232742Z&HW-CC-Expire=31536000000&HW-CC-Sign=E74DC63408002FDF1471FB9289A9D77651590F5FBFABEFCBD7FD638206D9D256)

若未配置版权模板信息，请按照提示信息，在设置下的**编辑器 > 版权**面板中，勾选**版权文本**并填写版权信息，返回文件鼠标右键选择**生成 > 版权**，则会在当前文件上方生成版权信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/q81lQ-VuTneUkurhHeczVw/zh-cn_image_0000002838447061.png?HW-CC-KV=V1&HW-CC-Date=20261217T232742Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD0C2BECA4F7E4DAA5B85970256C14219197AD850C8D4C4AC0C87F6870A87F29)
