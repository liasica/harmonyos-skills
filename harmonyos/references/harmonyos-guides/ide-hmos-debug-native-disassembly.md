---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-native-disassembly
title: 汇编调试
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 汇编调试
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:35+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:d7244b2d21cf75774b2b19dc468a9284df079fbc14bb763b046faa6d12be48d5
---

鸿蒙电脑DevEco Studio支持查看汇编代码并进行调试，此外，当程序中断到没有源码的位置时（如step into到一个没有调试信息的函数中），DevEco Studio会打开汇编视图，让您了解程序当前停住的地址及对应的汇编码。

## 汇编视图

在某一个堆栈处右键，在弹出菜单中选择**打开反汇编视图**，可以查看该栈帧对应的汇编码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/a1zmR9EcSxuYzN1RdXy9Vw/zh-cn_image_0000002798591090.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AE1C155EB7CC55D50348AE50DF469CAB7EDCCD52928C7A9519FE4B607099AA5)

汇编视图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/S7K87QJbQ8OboeDKeLozMA/zh-cn_image_0000002827190933.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D1FBCE9AD07E8A0826F22B8D2B18FF83D3D139729029EE37BEBAD6E2659280E)

## 单步调试

汇编视图下，单步按钮默认以汇编指令级别进行单步调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/u2JsjImISTaaY2dAsyM4yw/zh-cn_image_0000002827030981.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B3940371A9381AADEA68381A9F27961B263507C860C10AF140CD0E96694043C)
