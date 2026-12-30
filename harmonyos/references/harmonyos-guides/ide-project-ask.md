---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-project-ask
title: 工程问答
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 智能问答 > 工程问答
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:44+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:4a3e1028c28582ba0d6851587643c6bae9d60a05d2aad3b5cac9743eadde26d3
---

从DevEco Studio 6.1.0 Beta2 版本开始，CodeGenie 新增工程问答能力。工程问答能够基于当前本地工程进行代码理解与分析，帮助开发者快速完成代码检索、定位和解读等工作。系统可自动分析工程结构，精准定位文件、类、函数、变量、常量、UI 元素等代码实体，并针对开发者提出的问题给出准确回答。

从26.0.0 Beta1版本开始，对于HarmonyOS应用开发相关问题，工具会自动检索HarmonyOS应用开发文档，提升问答的准确性，以及在同一会话中，支持多轮对话，实现深入问答。同时，支持在工程问答时调用MCP Market工具，问答时可自动调用相关MCP工具，实现更多功能；支持调用LSP（Language Server Protocol，语言服务器协议）工具，进行代码查找和引用查找；支持ArkTS和C++代码语义检索能力，用于跨文件、跨模块的代码搜索，有效提升查全率和准确率。调用MCP工具、LSP工具、开启语义检索的操作和示例如下。

## 调用MCP工具

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/Y1JFetKCTfuz5pVy7cOAZA/zh-cn_image_0000002821823493.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=687C6A64E14905CCDC1764A4A32594676F7AFC81710AF3681B15B73CBD2FD027 "单击放大")按钮，或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/J_b5ktOVQB-EWCbydccPQw/zh-cn_image_0000002792863580.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C906F479FBCAAAD25C1510C8A7E5ECA43ED0E503D17BFED4C4693BC77BB21D7)按钮，选择**MCP > MCP Market**。
2. 添加和开启所需的MCP工具。
3. 返回到CodeGenie首页，在对话区域输入“**/**”，在弹出的菜单中选择“**Project** ”，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/gG7I5m1fT5qLFX-XuKGE9g/zh-cn_image_0000002793023552.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CE80DD165253BADA0ECABD7550B174A066F4EACA84BDFDCEAB0CB01ADFB2D06)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/cHKtgs1KQRev2sDg-aca8g/zh-cn_image_0000002821823501.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBC4394B5DC3F4E47088ECC9A5C791CC2CCA5F6D4F52A4F97192EE84632C9F9D "单击放大")

## 调用LSP工具

在对话区域输入“**/**”，在弹出的菜单中选择“**Project** ”，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/CW9f-XpqSmmjRWUY9wuk-g/zh-cn_image_0000002792863588.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A885B383238F4A68338B7357FA7918A0EEACB7885EDC54CCCC2C970AE5C39E1)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/Y3E6fVJgRvKZIlT_s2behg/zh-cn_image_0000002821743489.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A690196F1AAAEBDA925706C9649AD43F5DCE82D068266C406DA57D8141BAC65 "单击放大")

## 语义检索

1. 在菜单栏点击**File > Settings...（macOS为DevEco Studio > Preferences/Settings） > CodeGenie > General**，勾选Project Semantic Index下的**Enable**选项。
2. 点击**Apply**或点击**OK**，开启语义检索功能。
3. 在对话区域输入“**/**”，在弹出的菜单中选择“**Project** ”，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/M1VxHNQtTKaec2hHg9B20Q/zh-cn_image_0000002793023558.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A3B8602F358869A3C9C8B6968EF8E1B9EF73171DA4F44FDA700DAB7A8081D51)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/TAUAyMK8SYSc1QAQ088xSQ/zh-cn_image_0000002821743497.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3FEB6D43FFA5E30B08301304AB1A367160ECEE6DBA758701E24757E2702048E "单击放大")
