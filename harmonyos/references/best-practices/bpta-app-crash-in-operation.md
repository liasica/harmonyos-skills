---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-app-crash-in-operation
title: 运维态高效处理应用崩溃
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 运维态稳定性分析 > 应用崩溃类问题分析 > 运维态高效处理应用崩溃
category: best-practices
scraped_at: 2026-12-08T14:48:54+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:cc4c294a0d518117b512a1fd571ea38a7f750b7dedacdea2ad33cad009462aca
---

## 概述

应用崩溃是应用性能优化的重要问题，本文介绍在运维态下如何通过应用质量管理（APMS）平台（[业务介绍](../doccenter-monitoring/agc-help-apms-introduction-0000002236333914.md)）对应用崩溃事件进行标准化排查、分析、定位和修复的闭环流程。

## 运维态应用崩溃分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/kiVjLziLSjmQ-G_W33gx-A/zh-cn_image_0000002829205831.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=B90107E305F43FDE9E1DE65CB5F12B44170BF627DC184EC30B9494AEDC6460D1 "单击放大")

**排查步骤**

1. 在APMS平台配置应用崩溃监控告警规则，设置监控时段、频率和触发条件。
2. 通过故障预警或故障指标页面，筛选崩溃问题。
3. 分析发生次数、影响设备数等关键信息，定位TOP问题。
4. 通过堆栈深入分析崩溃原因。
5. 根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

**故障分析页面总览**

进入故障分析界面，设置不同的筛选条件对崩溃问题进行个性化分析。筛选条件设置完成后点击“查询”，即可查看指定时间范围和条件下三类指标数据的变化趋势，包括崩溃率、崩溃次数、崩溃设备数。（可按照提示步骤1、2、3操作）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/NMiKTLNhTA2lmHjKkFx3jw/zh-cn_image_0000002829205813.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2C7BF7D4873A1BA4365FB6E7A40E2B49AD587BABCA5683A39E8C92E5AED97C7 "单击放大")

**关键信息提取**

在异常分析区域界面，也可以设置不同的筛选条件查看指定时间范围和条件下的三类指标数据，包括崩溃率、崩溃次数、崩溃设备数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/P5f9B7xTQXyd4SUCklXqug/zh-cn_image_0000002800526006.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=327D6BACE432394775D95AACFD3E84D600BD7D30B473BBDFEC7F93EEC0B4F244 "单击放大")

**关键指标说明**

* 故障模块：发生崩溃的模块或组件，用于定位问题范围。
* 发生次数（占比）：崩溃问题发生的频率，帮助判断问题严重程度。
* 影响设备数（占比）：受影响的设备数量，评估问题影响面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/jnEtfg-gTKiR7JV1jwKXTA/zh-cn_image_0000002800685962.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7352BE0D369789F0C8FD7D8C2B502C8E31D568AE69D306466069A90D57CADAB "单击放大")

## APMS平台应用崩溃问题分析案例

### APMS故障预警

**告警总览**

点击告警总览列表可展示指定时间段内的所有告警概览，点击“查看”可查看该告警的详细信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/Mnu4lgZSRqyL_DG2e0-bGw/zh-cn_image_0000002800526020.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A734F00DAE666EC58A19869B37F046B35451AC645E9BC9076EF759D8B50145D "单击放大")

**告警规则配置**

点击告警规则配置，开发者可以根据需要进行告警规则配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/4wtdrbdbSDSzswY2w4lClQ/zh-cn_image_0000002829205825.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0BEFE6F8F6FC6C0ACE192A93E6490137B93ABC02E6725DBE2F9990B59D3BED0)

### 问题查看与聚类

在问题列表中，每个问题都是同一类问题的汇总。APMS基于堆栈关键行进行准确的同类异常汇聚，将具有相同或相似崩溃堆栈的异常报告自动聚合成一个问题。

**聚类规则**

* 相同根因类型：将具有相同故障根因的问题聚合在一起。
* 相同故障模块：同一模块的崩溃问题会被归类。

**TOP问题查看**

进入故障分析界面，筛选崩溃问题状态，设置不同的筛选条件（如问题定界、崩溃类型、故障模块、发生次数、影响设备数等）对崩溃问题进行个性化分析。筛选条件设置完成后即可查看指定时间范围和条件下的三类指标数据的变化趋势，包括崩溃率、崩溃次数、崩溃设备数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/iHrbfIELSpiAtrBmVTMDnQ/zh-cn_image_0000002800685966.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DB226FB90C4EFB2015BE5ACECA53203A79697C4F9185E2231F8D82872F375DD "单击放大")

### 根因定位与分析

**基础定位信息**

* 故障分析页面总览

  点击问题列表中的某个问题进入详情页后，APMS将提供以下核心分析信息：错误类型、故障模块、故障详情、堆栈信息、现场数据、符号表等，帮助开发者快速判断崩溃的基本属性和高效定位根因。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/MX1UjkOzRZaXOvR5-v0e5Q/zh-cn_image_0000002800685964.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=05C4990C236D9818158BB074DD71EA61F6F96B34857A83DE0C1916462C5136B8 "单击放大")
* 聚类数据

  基于堆栈关键行和过滤筛选跳转聚类同类故障，帮助开发者评估问题的影响范围与严重程度。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/GrR7V2tvSF6l9U_Bq2bNNQ/zh-cn_image_0000002800685952.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=E59B860861A66208901831BC8CF85B7308DDFF8724287B430CB056B7BF59FBE1 "单击放大")

**AI分析**

平台提供了AI分析日志的功能，会解析问题堆栈，并给出问题根因以及修复建议，协助开发者处理问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/FWxK_mvqTIify9meoNKYBA/zh-cn_image_0000002829085867.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=5941CB9F080D51D68CBE00FD88F473A2687A1E04ECB2203FAF463372739D13CB "单击放大")

**下钻分析**

下钻分析（Drill-down）是一种从汇总的宏观数据出发，沿着特定维度层次逐步深入到更详细、更细颗粒度的数据层面，以探究数据变化原因、定位业务问题的分析方法。核心逻辑是将一个汇总的指标或表象问题，拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据聚类id或pathname（函数/so路径名称）进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可据此重点关注问题高发的版本及设备，更精确的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/BMrCXSy-Rwa_ybDOnYyBpw/zh-cn_image_0000002800685958.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F158556824F52DEDB50D1D69A7B7ECB60D743D7296F965E24D783C3E740F0B2 "单击放大")

### 修复建议验证与闭环

**分析报告**

提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、应用版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/vEv1S-CnTIGrZqM_UeCIcw/zh-cn_image_0000002829085869.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=1ECB7AC3C89E6A2FC660AC81AC4038DD288E55D9006E1FA0890370AB73EE5785 "单击放大")

**修复建议**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/ow2tnEJ1RR2vKHc0TzvtpQ/zh-cn_image_0000002829085865.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C32461B54FE2D85FBB50A81F2124422A012125C682EF27C8BB5A9E45D23343D "单击放大")

**故障模式库**

故障模式库中会收录常见的应用崩溃事件，针对不同的崩溃事件提供最佳实践和修复方案，并提供案例库，收录崩溃问题案例和解决过程。开发者可以根据故障匹配到对应的案例，更方便高效的优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer 插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致，开发者在DevEco Studio上也可以使用相同的方式分析运维态的崩溃问题。

### Operation Analyzer平台入口

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，点击后选择应用，再点击应用崩溃即可查看该类故障数据，具体操作如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/M1tISo9mTBGih4ZJ09rKHA/zh-cn_image_0000002829205817.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D77243064EC63C3092692EB5A397478B535A8D5039AD474521487954D946762 "单击放大")

如果左侧没有出现Operation Analyzer平台图标，也可通过上方导航栏的视图窗口进入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/KYNv8_AVTxSRrofuQavywA/zh-cn_image_0000002800685954.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B3D05E31FF4354A6C12D339383B76EBCF307BA1D56C2DE82FF7C1B94EFD40B7 "单击放大")

### 问题分析

**Operation Analyzer平台问题查看**

开发者可自定义筛选条件筛选需要查看的问题，可点击列表下具体的问题进一步查看问题详情。基本的操作步骤如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/bko1GIanTTinfvYcfmvSMw/zh-cn_image_0000002829085871.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=F70D7263DEBA03D91AA176077580CB4C9226EFCF7CA88BC171A4AA0DDC14325C "单击放大")

**Operation Analyzer平台问题详情**

平台的问题详情页同APMS平台功能相同，开发者可查看故障分析与修复建议排查问题。如果修复建议不能支撑解决问题，可进一步查看堆栈信息、上下文数据、符号表进行具体分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/EGQ4AZMzSP2_tG0dEtGIOA/zh-cn_image_0000002829085883.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=1748067207A33F46D4CAB330D6815F27519BCB719C31CC75323A3582D86DAB05 "单击放大")

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/9mEUqEn8SsC6ytkOsNXq7A/zh-cn_image_0000002829085877.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DD21CBCB043C499D7F17C40F3AFD16026C4647823FF695730D42035CF1EFD12 "单击放大")

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原（通过符号表将堆栈地址转换为可读的函数名和行号）的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原（已有符号表则不需要上传），辅助分析问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/kVNu34Y5Qe2dTOMC5peTiQ/zh-cn_image_0000002800685956.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7CD4BB39B6A5445AE5BCF80B66B0C7D987D6FB3F46C6C504250227F254A1B41 "单击放大")

上传符号表步骤如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/3FIIuTQKQkixgmKFgpGUbQ/zh-cn_image_0000002800526010.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=1642B10615E27B3E553C0F07ABBAD993E135A21F0FD33F79DA664EE4310B75B9 "单击放大")

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，点击故障处可跳转到对应源码中，可辅助开发者更高效的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/mGYvPEkmSTyt8oO75g_Eaw/zh-cn_image_0000002800685972.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDF08395A4D1B370FFC5CD783B3930F43686DB1CE5A30C500E30D5199F1DAF1F "单击放大")

查看故障处源码步骤如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/JgPgSw9aQ0GYQkx2SASYDA/zh-cn_image_0000002800685950.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E728E52CD4BE4F2701698BD5FF91A47A6B8110ABC5893C431F78B7C2FAF6C65 "单击放大")

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码（Best Practices为问题定位指导链接）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/SLg3RV1vQzejcbgQleVhhg/zh-cn_image_0000002829085879.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=9111C6318ED528C21089857F0428C81A9AB0F388B532DF79F395AAC36EA0B5E6 "单击放大")
