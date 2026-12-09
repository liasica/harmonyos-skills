---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-memory
title: 记忆（Memory）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 记忆（Memory）配置
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:28+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:a0f2e5d2a2a9626df575d68f656e8d3fdb781668f6b871db82b48769be82055f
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

1. 点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/JUve30zoQtus_8MjuRRcFw/zh-cn_image_0000002793022846.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=C43B8001F2A1E2C2EADC7825FFEE17DB5161CF7C93F6AB5C750795DBE2C11E46)按钮，选择**Memory**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/kKDhs-tYSCGS54YUs7pP3Q/zh-cn_image_0000002821822789.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=52D4CECCB42D1CFB4BF0FAA98929B3CD4BFAA6E121E930F8AEB0179E5940C382)
2. 点击Memory后开关，开启和关闭记忆。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/vr4_UVYmTA213-qqFe-yMg/zh-cn_image_0000002821822793.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=E598477DC62AA48865719AA883E6E34B655A9816D4A62778611AB92F56B112E1 "单击放大")
3. 在**Memory List**（记忆列表）下展示所有记忆，包括**Global**（记录用户相关信息）、**Project**（记录项目相关信息）。将鼠标悬浮在记忆上会显示具体信息，以及出现编辑、删除按钮，方便开发者管理记忆。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/C0tg9fBfRkCC-tqHuRSbBQ/zh-cn_image_0000002821742783.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FF2D9748285CF3778CC4DB1CD48C9AEDE6388312068E05CA211045E5CA047B2 "单击放大")
