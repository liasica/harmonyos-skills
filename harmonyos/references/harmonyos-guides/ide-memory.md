---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-memory
title: 记忆（Memory）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 记忆（Memory）配置
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:45+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:fb976948190c2b12081bf13b9a619c9cd67a5d5406f7cb1bcec63e81bb0e8502
---

## 功能介绍

从 DevEco Studio 6.1.0 Beta2 版本开始，CodeGenie搭载长期记忆功能，在应用开发过程中，会学习和提取个人偏好、项目细节等有价值的信息，进行主动记忆或自动记忆。伴随开发者的持续使用，逐步形成覆盖开发者信息、项目场景、问题沉淀的全域记忆体系。在长期交互中，记忆也会随时间更新。

依托这一核心能力，CodeGenie能够精准理解和生成符合开发者需求的代码、回答等，与开发者实现更高效的协作。

### 基本概念

* 主动记忆：开发者要求CodeGenie记住输入的内容，CodeGenie会保存这些信息。
* 自动记忆：自动提取对话中有价值的信息，记录任务执行进度，随时间推移学习开发者的编码风格和项目细节等。

### 使用约束

* 当前仅自定义Agent和HarmonyOS Act智能体支持长期记忆检索和生成。其中HarmonyOS Act智能体从26.0.0 Beta1版本开始支持。
* 当CodeGenie记忆与[规则（Rules）](ide-agent-rules.md)发生冲突时，以规则为准。
* Mac(64-bit)架构的MacOS操作系统不支持记忆能力。

## 操作步骤

1. 点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/N6I--iYURJWkKX3DQzd3Nw/zh-cn_image_0000002793022846.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=5569919162E949C9D18B85F9810FA99F8220D692BF87A3531190A32A1D62CB7A)按钮，选择**Memory**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/GwvJTT5OREueE3n150Eewg/zh-cn_image_0000002821822789.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=3133E70A7484FD67ADA56BD8A7BD182B8CC4DDAB1C5C4440184D8056C8953464)
2. 点击Memory后开关，开启和关闭记忆。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/OW6x4ZfrSW2QfwSuZIJNLw/zh-cn_image_0000002821822793.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=1902C9EAC7F1A8FCA0369E93BA2C1A4E737F601D0958D728A582430C944247B6 "单击放大")
3. 在**Memory List**（记忆列表）下展示所有记忆，包括**Global**（记录用户相关信息）、**Project**（记录项目相关信息）。将鼠标悬浮在记忆上会显示具体信息，以及出现编辑、删除按钮，方便开发者管理记忆。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/0EYOc8hMSbKaKxR2ftmFHg/zh-cn_image_0000002821742783.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F79BE579198DFC8B83537DF28DF218E910FB391EECA1E9012B839209EC9F0AA "单击放大")
