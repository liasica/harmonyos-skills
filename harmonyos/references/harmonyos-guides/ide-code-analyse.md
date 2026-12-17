---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-analyse
title: 代码分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 智能问答 > 代码分析
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:40+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:ff09d3f409c2c78756ef8d4ff9045464afb75773003f8286cec292ce3db0a73e
---

CodeGenie支持在**对话框中**输入对代码段和代码文件分析要求，帮助开发者快速理解代码逻辑、代码功能、技术细节和潜在问题等，提升开发效率。

DevEco Studio 6.0.2 Beta1之前版本，分析代码文件时需要通过**Files**入口选中文件；分析代码片段时，选中代码段后需点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/AiE8FV54QHKoOoWpYlucbQ/zh-cn_image_0000002792862524.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCDFCB0A6AFAF666EFF085EEBFBD0054F97AEEAED8ACEC6D3A98CA7F27AFB32F)图标开启光标上下文功能。

在DevEco Studio 6.0.2 Beta1版本，分析代码文件时，支持在对话框输入要分析的代码文件或直接分析当前文件；分析代码片段时，选中代码段后直接分析，无需开启![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/UCGwWetuRQO7rJF7J0pDsw/zh-cn_image_0000002821822427.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=999F98459224633C7DE836C3F9556399CAD2C753062D8B5B1AEEC5C790A239B4)图标。

从DevEco Studio 6.0.2 Release版本开始，使用HarmonyOS Ask智能体分析代码文件。

1. 选择HarmonyOS Ask智能体，在对话框中输入“**/**”，点击**Project**。
2. 在对话框输入**@**符号选择**Files**，或点击**@****Add Context** > **Files**，或在对话框输入文件路径，指定需要分析的代码文件。未指定代码文件时，分析当前代码文件。
3. 在对话框输入描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/SHUBxScZS8eSTttOZdCh7w/zh-cn_image_0000002792862520.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=06CFC096FB4EE73FF87ACACA77F58E26623FFB3B309E39CD21A3FC8765E82820)发送后等待回复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/ombsGpd9QcSthF7A42AnWw/zh-cn_image_0000002821742435.gif?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5FE9765427EA85DF68088A9D737EC9405BE04876C90E73DDF70BEB54A7D3D86 "单击放大")
