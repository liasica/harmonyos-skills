---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-modify
title: 代码修改
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 智能执行 > 代码修改
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:27+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:f918f570aa40ac06d8fa2244916286df243104d3d097190f2043efdc5fcca2b4
---

CodeGenie提供代码修改能力，在**对话框内**输入需求描述，生成符合要求的代码，提升代码质量与开发效率。

在DevEco Studio 6.0.1 Beta1和Release版本，生成的代码与原文件代码可快速对比和采纳。

从DevEco Studio 6.0.2 Beta1开始，生成的内容直接被应用到代码文件中。

从DevEco Studio 6.0.2 Release开始，代码修改使用的是HarmonyOS Act智能体。

**操作步骤**

1. 选择HarmonyOS Act智能体，在对话框输入**@**符号选择**Files**，或点击**@****Add Context** > **Files**，或在对话框输入文件路径，指定需要分析的代码文件。未指定代码文件时，分析当前代码文件。
2. 在对话框输入描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/v1JkpDdjRWiRM3RE4P3ECA/zh-cn_image_0000002793023314.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=D79CE7268E692289411E78C8E7B645DA21EBA97458A55B8E0DC08B4D029E322A)发送。
3. 在问答区域的**Changed Files**可以查看被修改的文件；点击**Accept All****/Reject All**按钮，接受或拒绝所有文件的修改；将鼠标悬浮在文件路径上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/f_sOLIzWTiqm-4T3xDcJyg/zh-cn_image_0000002821743257.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=B160540DF48C393BD3D6CE505D675A334AF1DD99FDC802E43C8AE741B5224863)可接受或拒绝该文件的修改。
4. 点击问答区域中**Run**，可以编译验证；开启**Auto Run**开关，可以进行自动编译验证。Auto Run更多描述可参考[Agent配置](ide-agent-use.md#section2075893021715)。

**示例**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/iX0q74qnSLOfYMX77HZvzA/zh-cn_image_0000002821823255.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=89AFBF46189F8CFA99217DAC04831CF6BE5F6345178F31337213AA6564E8C224 "单击放大")
