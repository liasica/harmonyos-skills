---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-memory
title: 记忆（Memory）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 记忆（Memory）配置
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:51+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:ee8141bf1e7a0b73161c5696e55f204a453cf487f317925cb158388af30a50a3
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

1. 点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/qg5UJf0eQKOxW0-fwBvY1A/zh-cn_image_0000002810591904.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BC192CD3AA1EFF26A8EE65DD23DD1ADACD07734A0C6588944E241F0CDEDDA19)按钮，选择**Memory**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/BHzMbgH5SXW_4dx2MH7_3w/zh-cn_image_0000002810431906.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=70BCFB93B9163ADB5B9F7326F36062A5AA4FACD7C883CE7389534311CE0B79F0)
2. 点击Memory后开关，开启和关闭记忆。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/wX2BJLbvSdS8oirojR79xA/zh-cn_image_0000002838711835.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=60FEC81A57BB972290467E9F6A8A46B397A280349B89AC449C03F8862060D163 "单击放大")
3. 在**Memory List**（记忆列表）下展示所有记忆，包括**Global**（记录用户相关信息）、**Project**（记录项目相关信息）。将鼠标悬浮在记忆上会显示具体信息，以及出现编辑、删除按钮，方便开发者管理记忆。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/v6qC9UysRtSIyJWzB1QbGg/zh-cn_image_0000002838711833.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0CEB85D741A646E39A6E867BCCF6781BBFF2481B1A9892249EDACA4F729F548 "单击放大")
