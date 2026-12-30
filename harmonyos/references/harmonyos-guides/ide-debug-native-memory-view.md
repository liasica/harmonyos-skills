---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-native-memory-view
title: 查看内存信息
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 查看内存信息
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:37+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:65e5cde90ba81827a12b5b90c2c5f7b6b84a99f2d904e2bdd965fa393fcf9eec
---

在 native 调试窗口中，点击“Layout Settings”，勾选 Memory View ，打开内存查看窗口。

## 查看指定地址内存

在内存视图中，填写地址，点击“View”按钮，查看对应地址处的内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/5FDiAdttQvGbyrGSBVw95w/zh-cn_image_0000002821743437.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC970BA831F5CFB04462BB57F0C0882F5397DF845DB7B95B7D485374C9AF48A7)

点击“Settings”按钮，设置进制、偏移量和展示的内存字节数量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/UfwEWcNfTOyD_xc76cH_PQ/zh-cn_image_0000002793023500.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=560D9B711A805AF456B488ED13113ED2AC8EAE9B9F76ADC5FCDBFDC72EBFACAD)

## 内存转换

通过点击某一个内存格子，右侧会自动将内存内容转换成各种类型的值。您也可以按住并拖动，从而选中多个内存格，以显示这部分内存的 ASCII 码转换结果。

## 查看变量内存

在“Variables”变量列表中的某一个变量处右键，在弹出菜单中选择“Inspect Memory”，自动跳转到内存视图展示变量存储地址处的内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/kj6MpZpuRSCm4nsvxBWoqQ/zh-cn_image_0000002792863528.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C8EEDA168ED25F20D135A89073D9F2CE08542D7C203112D7DCCBFEC3AB2A50C)

## 内存修改

您可以在内存格上双击，键入要修改的值来修改对应地址处的内存值；您也可以在右侧的数据转换结果框中输入数据，从而修改该数据对应类型的长度的内存值。
