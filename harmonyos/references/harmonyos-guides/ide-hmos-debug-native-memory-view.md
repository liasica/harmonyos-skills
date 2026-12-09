---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-native-memory-view
title: 查看内存信息
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 查看内存信息
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:35+08:00
doc_updated_at: 2026-11-06
content_hash: sha256:60841eb3cb200c853daab04794c140b6481c4d86452e386e701ead9f951a07a2
---

在native调试窗口中，点击**内存**，打开内存查看窗口。

## 查看指定地址内存

在内存视图中，填写地址、数量、进制，点击地址旁的搜索按钮，或者按回车键，查看对应地址处的内存。

返回的数据显示在下面的数据表中，第一列显示地址，0-F每个方框显示一个字节内存数据的十六进制形式，一行显示16个字节的内存数据，最后一列显示每一个字节对应的ASCII值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/ZRmQOZ9XSPWGxxDy96xB4Q/zh-cn_image_0000002827031161.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=07E5903AFF1AF0B0A0EC4A6D42E16ECBFF7430B0BAD6D35EEFFC92139D9BED5B)

支持内存值以十六进制、十进制、二进制展示，下拉框选择**Hexadecimal、Decimal或Binary**，默认为**Hexadecimal**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/YmDmSZRlSuKjrY3WsYhTpA/zh-cn_image_0000002827031165.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=0563F4146EEE520F5F4348D0D37B52A31023787C23720B48F7C1F544119A0BA8)

## 内存修改

可以在内存格上双击，输入想要修改的内存来修改对应地址处的内存值。十六进制可以输入1-2位，十进制可以输入1-3位，二进制可以输入1-8位，输入的值转换为十进制数值范围为0-255（一个字节8位）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/v6iLhZdGTDGoRIOiv1xy0Q/zh-cn_image_0000002827191117.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7CD3EBE317E65F6363F54D700B2438F98C034EB1F971E8EDFBCD10E30C4E677)

修改完之后，ASCII码也会同步刷新。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/JpXc-e8ISu2YTBLWY6xIIA/zh-cn_image_0000002798591276.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABEC01566046C317A70F6AEEB14082A80F298FEFCD86C25ABFF9D9AED039E7F3)
