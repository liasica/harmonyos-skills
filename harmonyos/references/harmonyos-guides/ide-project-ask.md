---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-project-ask
title: 工程问答
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 智能问答 > 工程问答
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:27+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:5698903a930231cb966eb37d1caffa2cf42604a00f01ca62d94bdf9290a5555e
---

从DevEco Studio 6.1.0 Beta2 版本开始，CodeGenie 新增工程问答能力。工程问答能够基于当前本地工程进行代码理解与分析，帮助开发者快速完成代码检索、定位和解读等工作。系统可自动分析工程结构，精准定位文件、类、函数、变量、常量、UI 元素等代码实体，并针对开发者提出的问题给出准确回答。

从26.0.0 Beta1版本开始，对于HarmonyOS应用开发相关问题，工具会自动检索HarmonyOS应用开发文档，提升问答的准确性，以及在同一会话中，支持多轮对话，实现深入问答。同时，支持在工程问答时调用MCP Market工具，问答时可自动调用相关MCP工具，实现更多功能；支持调用LSP（Language Server Protocol，语言服务器协议）工具，进行代码查找和引用查找；支持ArkTS和C++代码语义检索能力，用于跨文件、跨模块的代码搜索，有效提升查全率和准确率。调用MCP工具、LSP工具、开启语义检索的操作和示例如下。

## 调用MCP工具

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/FhXqTnxYSO69G3LEbiCNOQ/zh-cn_image_0000002821823493.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=15A40CAA135FA1DE32CD9FC0EF182A11FC9AF056B138CBFE62CB3E6AE516C838 "单击放大")按钮，或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/1SRokuVbTMCcCNVFhm7xsA/zh-cn_image_0000002792863580.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF4B169FE36CE39395580FEE57BFB5E32376016672FF54D9022C7A29BBA19F84)按钮，选择**MCP > MCP Market**。
2. 添加和开启所需的MCP工具。
3. 返回到CodeGenie首页，在对话区域输入“**/**”，在弹出的菜单中选择“**Project** ”，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/acAyiL9NRba-mXZIhuY4HA/zh-cn_image_0000002793023552.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3380D5385FF288EA1D0876A42A228221A1AAB50B0E25E8D668686B7E4EDE7D4)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/l_IAXDjJT1-NdEaihEicKQ/zh-cn_image_0000002821823501.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=00380F50F851F44337C6F7EBD6D34D6A7ABA011A0DBF3E64F9DC8E1E2B85E931 "单击放大")

## 调用LSP工具

在对话区域输入“**/**”，在弹出的菜单中选择“**Project** ”，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/l5Oa5xq4SGC3NVFj3rMKig/zh-cn_image_0000002792863588.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CA562CDE9E636F910D5962651F58C9E51B82B4E206F4D4DE869835AC3DD4848)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/Nv7h8eueRUCHG_q2iVLVHQ/zh-cn_image_0000002821743489.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=18AC925C035941D04B0479C70F014345899E2A70A707B8F60742420C3E9169F2 "单击放大")

## 语义检索

1. 在菜单栏点击**File > Settings...（macOS为DevEco Studio > Preferences/Settings） > CodeGenie > General**，勾选Project Semantic Index下的**Enable**选项。
2. 点击**Apply**或点击**OK**，开启语义检索功能。
3. 在对话区域输入“**/**”，在弹出的菜单中选择“**Project** ”，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/X8W4K2OTSyOprXRiDXcjPQ/zh-cn_image_0000002793023558.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FE88786606239D7E881D2C09B3D2659AECEA5D47E26F8B2F706E5E4A85ED741)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/9VDMoeraR4-5T5dBVY9heg/zh-cn_image_0000002821743497.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EB435AC9046AFDD460BA0218C83823CC92350A85DE6DE68915C161F4D37EE90 "单击放大")
