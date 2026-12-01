---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-native-disassembly
title: 汇编调试
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 汇编调试
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:36+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:485471a87f5b2c803ca067445cb08c00dc9e752cd7762dfa6e2e04ac341bb872
---

鸿蒙电脑DevEco Studio支持查看汇编代码并进行调试，此外，当程序中断到没有源码的位置时（如step into到一个没有调试信息的函数中），DevEco Studio会打开汇编视图，让您了解程序当前停住的地址及对应的汇编码。

## 汇编视图

在某一个堆栈处右键，在弹出菜单中选择**打开反汇编视图**，可以查看该栈帧对应的汇编码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/ZjlTtIFrSaiL1j-Tt11Elg/zh-cn_image_0000002820681167.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC3FF17F540F403B334825F27BD03500895373C1F4738FF11B1F8ED023CF4352)

汇编视图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/5gamwBd3Rf6QcaSAYPYldw/zh-cn_image_0000002792001204.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C019A694B3DA2519408BA814C7E0150524AF92F99FE52E132FCC2FC905E9DAC)

## 单步调试

汇编视图下，单步按钮默认以汇编指令级别进行单步调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/PCNJXE37QLyT3HPcpELVPg/zh-cn_image_0000002791841230.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5D86D1F62C8C89CAA98A906553A9148668AC344FF35D5422DACF55E70DD0891)
