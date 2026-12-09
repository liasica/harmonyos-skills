---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-agent
title: Agent模式
breadcrumb: 指南 > DevEco Code > DevEco Code TUI > Agent模式
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:41+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:b9cdcedb6500e58d9ea5fca3e51044c119d15db7444dacfeb5c2293c75d2945c
---

## 功能概述

DevEco Code支持四种Agent模式，分别为Build模式、Plan模式、Goal模式、Ask模式。

在DevEco Code对话框输入**/agents**，可查看当前可用的Agent模式，按**Tab****键**可快速切换不同模式。

## Build模式

开发者输入需求描述后，Agent直接进入任务执行阶段，自动完成需求理解、代码生成（如添加一个跳转按钮）、代码修复、构建出包和推送至模拟器的操作。然后，用户对实现结果测试验证，输入指令后可继续修改。

### 约束与限制

* Windows/macOS版DevEco Code可配置模拟器进行推包验证。
* 鸿蒙电脑版DevEco Code可使用本地真机进行推包验证。

### 实现流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/3dQlbXo6QT-xMJVk2e3pjg/zh-cn_image_0000002821823921.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=455460DD8D52B224BAE189F360BA8DD1E8F391177834EE508EAFD7840C8A7140 "单击放大")

### 示例

[视频](https://contentcenter-videovali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_300_3/b6/v3/j4Eyn47SSbe8j3ZsS1cd4g/zh-cn_media_0000002792864014.mp4?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=D81B203D2683AD075C8D6883F1452B2F8D9C024387FA85DD14DFD07EFE08A3AA)

## Plan + Build模式

该模式面向复杂的任务需求，可深度理解开发者意图，实现从需求理解、自动编码、编译、构建、推包到模拟器/预览器的全流程开发。

使用时需先选择Plan模式，通过交互方式规划可执行的任务列表，此时仅读取和分析代码，不修改文件；然后，再切换至Build模式，Agent按照任务列表开始自动执行流水线。

### 约束与限制

* Windows/macOS版DevEco Code可配置模拟器进行推包验证。
* 鸿蒙电脑版DevEco Code可使用本地真机进行推包验证。

### 实现流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/kj3I8kVHTUKQkLtoQGMiAw/zh-cn_image_0000002793023976.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8E0628B2D4D8CC102D893AF1CD854923E8240A074C0F0510318164B1C8C7C91 "单击放大")

Plan + Build模式实现流程分为三大阶段：

1. 任务列表制定阶段，开发者输入需求描述后，Agent结合用户需求、工程目录结构、代码文件、依赖关系和技术约束等理解需求背景，主动识别需求描述的模糊点、缺失信息和潜在约束，并通过Question工具与用户交互，补全信息。
2. 计划执行阶段，基于制定的任务列表，Agent自动进行代码生成、语法检查和代码修复，以及自动构建出包、推送至模拟器/预览器。
3. 用户自测阶段，开发者对实现结果测试验证，输入指令后可继续修改。

### 示例

[视频](https://contentcenter-videovali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_300_3/9d/v3/RTExal5xRk2HzwT1Xi986w/zh-cn_media_0000002821743917.mp4?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=901774E50D3CBA18EBD95D8343CEAF343BFF8660E70F7F944D1E33D3FEB23AFB)

## Goal模式

该模式是从需求到验证的全自动流水线，适用于完整的特性开发、关键质量模块开发、多人协作开发和从零搭建项目的场景。

用户输入需求描述后，通过交互的方式进行需求分析、架构设计和任务拆分，并生成结构化文档。Agent按照结构化文档闭环代码生成、语法校验、编译打包、模拟器部署、自动化验证与问题修复的全链路迭代，达成用户目标。

### 约束与限制

* 需要使用DevEco Studio 6.1.0及以上版本。
* Windows/macOS版DevEco Code可配置模拟器进行推包验证。
* 鸿蒙电脑版DevEco Code可使用本地真机进行推包验证。

### 实现流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/RaJgEmczRmuCDjzlv57YQA/zh-cn_image_0000002792864016.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AD0B17CD21B41438FC9BA4E6D6082D6044B830A1EE7634F760A9D9F02ADDBF5 "单击放大")

Goal模式实现流程分为两大阶段：

1. 人机交互阶段：需求分析时，结合用户需求、工程目录结构、代码文件、依赖关系和技术约束等理解需求背景，主动识别需求中的模糊点，通过Question工具以交互的方式补全需求信息，确认设计方案、验收标准和任务列表等。
2. 自主迭代阶段：Agent自动进行代码开发、检查语法错误并修复，自动构建出包、推送到模拟器，自动验证功能的正确性，发现问题后自动修复代码，持续迭代直到完成用户的需求。

### 示例

[视频](https://contentcenter-videovali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_300_3/96/v3/9rM35UW5Rjm8yakH5czDNg/zh-cn_media_0000002821823919.mp4?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=B84EECEE15428A5494FF96F7F4CDE1ECC8CBC9B7162B0029DE1BB5BD7D0E32A0)

## Ask模式

开发者输入问题描述后，Agent直接进入问答任务阶段，自动输出整合后的回答，精准解答开发疑问和解析技术细节，为开发者提供实时技术支持。

### 约束与限制

鸿蒙电脑版DevEco Code不支持该模式。

### 实现流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/J0xHFIjHRxiX_MHMk-tmyw/zh-cn_image_0000002821743919.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=33AAAA12B0A1FD0023F0B2666E178F62B767D8E9426DD4BCF9CDCEDFD2A78357 "单击放大")

Ask模式实现流程分为两大阶段：

1. 意图分类阶段，开发者输入问题描述后，Agent进行意图分类，将开发者问题归入具体类别，再走对应流程。
2. 分类执行阶段，基于意图分类，Agent自动进入不同流程产出最终回答。
   1. 知识问答，首先根据问题检索知识库，随后基于已读内容撰写初版草稿，紧接着逐项核验草稿内容完成自检验证，最终以模板化结构输出回答。
   2. 工程问答，首先定位用户问题位置，随后读取或委派子代理深度检索相关信息，紧接着进行自检验证保障回答质量，最终输出回答。
   3. 其他问答，直接输出当前模式可完成的回答：讲解相关代码并定位修改点、检索涉及的API、给出可供其他模式执行的方案。

### 示例

[视频](https://contentcenter-videovali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_300_3/a8/v3/RlcYU1EiScCQD5nl7Lv7LA/zh-cn_media_0000002793023972.mp4?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=D22C2E28DA11324A6DA38854417684F6B7E7FB9DA14F9100F9EC22D69E90AE45)
