---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-native-disassembly
title: 汇编调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 汇编调试
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:44+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:777991055922e24c0b3f21e737fbeea471f462ffe27379c269ec62f282c065d8
---

DevEco Studio支持查看汇编代码并进行调试，此外，当程序中断到没有源码的位置时（如step into到一个没有调试信息的函数中），DevEco Studio会打开汇编视图，让您了解程序当前停住的地址及对应的汇编代码。

## 汇编视图

在某一个堆栈处右键，在弹出菜单中选择“**Disassemble Frame**”，可以查看该栈帧对应的汇编代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/_iNZ9biRQWKAogWWe8ozBA/zh-cn_image_0000002810591962.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=1949AF727181E328619CF6C263CF1171E38DAB67A1351D45F5D87BE76BB9D11D)

支持在汇编视图中展示源码、函数名，可以跳转到对应源代码，汇编视图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/FVmNpuIgR7WM1hhhN9xCQw/zh-cn_image_0000002838591879.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC77EC3A07AF097AA044A78B1911F75CCFE50564DFAFAB991090531E1F868EB6)

## 汇编断点

可以在汇编视图设置断点，程序运行到对应地址时中断。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/SXrMxLwgTC6GEGwNL-YaWw/zh-cn_image_0000002810431962.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=8973BEFCABDC3A3CDDE8852500D6CE215FD0A00B523BEE866BB1AE304E432275)

## 单步调试

汇编视图下，单步按钮默认以汇编指令级别进行单步调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/TPl5Q8RTR4G5hndiqkCGbg/zh-cn_image_0000002838711893.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=438935B7CF54E466ED72DCDA05E4B494170CC44DFE82C42CE3CC39AE6BECBBC5)
