---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-modify
title: 代码修改
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 智能执行 > 代码修改
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:51+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:6b1a42538518253759ec3b7981b94c621e1096c61a12ba2596252a2a1ab25e94
---

CodeGenie提供代码修改能力，在**对话框内**输入需求描述，生成符合要求的代码，提升代码质量与开发效率。

在DevEco Studio 6.0.1 Beta1和Release版本，生成的代码与原文件代码可快速对比和采纳。

从DevEco Studio 6.0.2 Beta1开始，生成的内容直接被应用到代码文件中。

从DevEco Studio 6.0.2 Release开始，代码修改使用的是HarmonyOS Act智能体。

**操作步骤**

1. 选择HarmonyOS Act智能体，在对话框输入**@**符号选择**Files**，或点击**@****Add Context** > **Files**，或在对话框输入文件路径，指定需要分析的代码文件。未指定代码文件时，分析当前代码文件。
2. 在对话框输入描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/Xr-9q_GbTnCNxlGTgT8dwQ/zh-cn_image_0000002838590813.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=A25431CA91F109F9AC11624C91F82BD9356B53820ECFD384C34DC9A95C849499)发送。
3. 在问答区域的**Changed Files**可以查看被修改的文件；点击**Accept All****/Reject All**按钮，接受或拒绝所有文件的修改；将鼠标悬浮在文件路径上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/Zv54vovVRbeCtPj9zZOj5g/zh-cn_image_0000002810430904.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=369812E87196E78BA1FAD189F0D87FA3D0F7EF4129775FFAB6A4F99BC3D43CC5)可接受或拒绝该文件的修改。
4. 点击问答区域中**Run**，可以编译验证；开启**Auto Run**开关，可以进行自动编译验证。Auto Run更多描述可参考[Agent配置](ide-agent-use.md#section2075893021715)。

**示例**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/C5uXLX6sTCuG_UUBV3YhSQ/zh-cn_image_0000002838710827.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=516E946BC02C74D07E52D3509B29BBD4B5F67D79D56F37ADADC1EA57F65B4068 "单击放大")
