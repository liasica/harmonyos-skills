---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-code-completion
title: 代码生成/补全
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码生成/补全
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:52+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:362453d51023f6d114208f544b6f5effb939f4980f37bd8837be9d1aa2c3da69
---

## 代码自动补全

提供代码的自动补全能力，编辑器工具会分析上下文，并根据输入的内容，提示可补全的类、方法、字段和关键字的名称等，支持模糊匹配。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/2PMlssU4Qd-YAwyu0lPK0A/zh-cn_image_0000002810327120.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FA9B6F347387991CBBDB2C4E1164D0695C6218F9BAFC970D5CB42BA5AE260FB)

## 快速生成get/set方法

编辑器支持为类成员变量快速生成get和set方法。

将光标放置在当前类中，单击右键选择**生成...** **>** **Getter and Setter**，完成方法的快速生成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/1YsAsl-PQD2iuOPHbKBixQ/zh-cn_image_0000002838367051.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=F42EC186DE602485256CD7CC1DE0A833DEDFCCF3B958C944E56CE71A4AC89F22)

## 代码后缀补全

进入**设置> 扩展> 代码补全**界面，勾选开启代码后缀补全功能。

编辑器支持代码后缀补全功能，在语句末尾输入'**.**'和特定的后缀字符进行联想补全。

当前后缀补全支持arg、await、else、fori、forin、forof、forr、if、instanceof、itin、log、not、notnull、null、par、return、switch、throw、try、typeof、typeofif、undef的联想。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/D43pmIIKQ-OCCVx2b083FA/zh-cn_image_0000002810327118.png?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2C05AE0E02461B3D4AC88F438DBF06B731DBBE58597F38961D2D4F01F34DD2F)

例如在ArkTS代码的语句末尾输入.try并选择**try补全项**，可将语句自动添加到try代码块中，并生成catch代码块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/l-15_cSMTomFS6aI3p6evA/zh-cn_image_0000002810167134.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB443E8E30317516B60187BC552AC5ED4E0348CA51EF28B321CE0B3EF8390F0B)

## 生成版权

编辑器支持为.ets文件快速添加版权信息。在文件任意位置单击右键并选择**生成...**，在弹窗中选择**版权**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/zJiR7gqGQ-e6kDtx2dChZw/zh-cn_image_0000002810167136.png?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=F844FE456ED232351488C5E16713DB5F63D59A99FEADBF11A6D207D749DFA509)

若未配置版权模板信息，请按照提示信息，在设置下的**编辑器 > 版权**面板中，勾选**版权文本**并填写版权信息，返回文件鼠标右键选择**生成 > 版权**，则会在当前文件上方生成版权信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/w4g_NyITSrWoJHm-tO3Qjw/zh-cn_image_0000002838447061.png?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F1BA57765394307ECDAA6550B665DC8CBC5525AF099089659D9495ECCC6E0CC)
