---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-app-crash-in-operation
title: 运维态高效处理应用崩溃
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 运维态稳定性分析 > 应用崩溃类问题分析 > 运维态高效处理应用崩溃
category: best-practices
scraped_at: 2026-12-01T17:27:14+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:aa873f2ec9e8b9d56065454552a60c7109de84da3d2574571e19be6acb7285d6
---

## 概述

应用崩溃是应用性能优化的重要问题，本文介绍在运维态下如何通过应用质量管理（APMS）平台（[业务介绍](../doccenter-monitoring/agc-help-apms-introduction-0000002236333914.md)）对应用崩溃事件进行标准化排查、分析、定位和修复的闭环流程。

## 运维态应用崩溃分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/gBQG8IFfQj2Eipqk2m-2jw/zh-cn_image_0000002644931502.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDBF9E489C6C223FFA773FEED8187ACC9CA20F4CFBE62D9C057EE172E8506BF8 "点击放大")

**排查步骤**

1. 在APMS平台配置应用崩溃监控告警规则，设置监控时段、频率和触发条件。
2. 通过故障预警或故障指标页面，筛选崩溃问题。
3. 分析发生次数、影响设备数等关键信息，定位TOP问题。
4. 通过堆栈深入分析崩溃原因。
5. 根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

**故障分析页面总览**

进入故障分析界面，设置不同的筛选条件对崩溃问题进行个性化分析。筛选条件设置完成后点击“查询”，即可查看指定时间范围和条件下三类指标数据的变化趋势，包括崩溃率、崩溃次数、崩溃设备数。（可按照提示步骤1、2、3操作）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/RJyg7H1vR9S-lyaXXH2PtQ/zh-cn_image_0000002675091209.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FE1D790A9D020DB429BE75A05166B2A80D6D66CD27906DA9B8239A543A31012 "点击放大")

**关键信息提取**

在异常分析区域界面，也可以设置不同的筛选条件查看指定时间范围和条件下的三类指标数据，包括崩溃率、崩溃次数、崩溃设备数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/ay-SemKoT7qrlLqPgKqR4w/zh-cn_image_0000002675011367.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCE240ED8C63E9D85B4802FB1CFFAEBC992201350FAA913C0435ABB2143608A1 "点击放大")

**关键指标说明**

* 故障模块：发生崩溃的模块或组件，用于定位问题范围。
* 发生次数（占比）：崩溃问题发生的频率，帮助判断问题严重程度。
* 影响设备数（占比）：受影响的设备数量，评估问题影响面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/WT4zj87WSfKJ79f8OLO9gQ/zh-cn_image_0000002645091416.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=C022AB3918E1D84A5146DFF30E7FED994B61194CEA3CFFE1E003FCCFA17E8D1D "点击放大")

## APMS平台应用崩溃问题分析案例

### APMS故障预警

**告警总览**

点击告警总览列表可展示指定时间段内的所有告警概览，点击“查看”可查看该告警的详细信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/MTfP2VygSmaGjEhd7n5siQ/zh-cn_image_0000002644931504.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E8D0D0D202702AAFC9AEE2354C527FDFAAB5E1337EA8AC4B54886249345DD31 "点击放大")

**告警规则配置**

点击告警规则配置，开发者可以根据需要进行告警规则配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/1uyzx4MbQuypaAKp2IvtIQ/zh-cn_image_0000002675112215.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBFA237D9FA967FCDB203E6CA78CA58CB18A1FD324150969736A9FE1D6023C98)

### 问题查看与聚类

在问题列表中，每个问题都是同一类问题的汇总。APMS基于堆栈关键行进行准确的同类异常汇聚，将具有相同或相似崩溃堆栈的异常报告自动聚合成一个问题。

**聚类规则**

* 相同根因类型：将具有相同故障根因的问题聚合在一起。
* 相同故障模块：同一模块的崩溃问题会被归类。

**TOP问题查看**

进入故障分析界面，筛选崩溃问题状态，设置不同的筛选条件（如问题定界、崩溃类型、故障模块、发生次数、影响设备数等）对崩溃问题进行个性化分析。筛选条件设置完成后即可查看指定时间范围和条件下的三类指标数据的变化趋势，包括崩溃率、崩溃次数、崩溃设备数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/aYA4SCauT1al7SZGze54tw/zh-cn_image_0000002675011369.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B2BD2F8B75E09D92CB4959F631C57D9DC760AFA576838EFCF0A53B5110C6D8E "点击放大")

### 根因定位与分析

**基础定位信息**

* 故障分析页面总览

  点击问题列表中的某个问题进入详情页后，APMS将提供以下核心分析信息：错误类型、故障模块、故障详情、堆栈信息、现场数据、符号表等，帮助开发者快速判断崩溃的基本属性和高效定位根因。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/JaO4fVb4R0GKCCyu9eB7hQ/zh-cn_image_0000002645091418.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=914C6BB5FB350EFBEE1E82085F0397E2A8FBCF2F52B85AFFBB53E153C3E411B5 "点击放大")
* 聚类数据

  基于堆栈关键行和过滤筛选跳转聚类同类故障，帮助开发者评估问题的影响范围与严重程度。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/hWEJtVJvQVqDjSnGlp-DDg/zh-cn_image_0000002644931506.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=A430AA3AA5B137210F780E16763EB99BC983F94E6644C87C399BBC8197C56793 "点击放大")

**AI分析**

平台提供了AI分析日志的功能，会解析问题堆栈，并给出问题根因以及修复建议，协助开发者处理问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/GLPSCIzHQ_-oxC7IXQqXFA/zh-cn_image_0000002675091213.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2011FE5DBF9A02783BB783D5529E80F2EDA5A79F4BDE25681E8BE8E10585D15 "点击放大")

**下钻分析**

下钻分析（Drill-down）是一种从汇总的宏观数据出发，沿着特定维度层次逐步深入到更详细、更细颗粒度的数据层面，以探究数据变化原因、定位业务问题的分析方法。核心逻辑是将一个汇总的指标或表象问题，拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据聚类id或pathname（函数/so路径名称）进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可据此重点关注问题高发的版本及设备，更精确的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/bMuGNPcgSK20EIHCLFQO6w/zh-cn_image_0000002675011371.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=51FD5B0166D0F668D24B05090476015C6B899511AB43237C07E55FE07292644F "点击放大")

### 修复建议验证与闭环

**分析报告**

提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、应用版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/crtY3CDCSiaiwWcD2PxVBQ/zh-cn_image_0000002645091420.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3464ABE08AC789A38C0770259158B049BD169EDDF29E4736135FE8C71B1994C "点击放大")

**修复建议**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/Gzb6ubJtSk2udCTcVyFZtw/zh-cn_image_0000002644931508.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DB33E38DA0F7A79FBB27693D434398A848EE6269410516FAA9173E72A520495 "点击放大")

**故障模式库**

故障模式库中会收录常见的应用崩溃事件，针对不同的崩溃事件提供最佳实践和修复方案，并提供案例库，收录崩溃问题案例和解决过程。开发者可以根据故障匹配到对应的案例，更方便高效的优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer 插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致，开发者在DevEco Studio上也可以使用相同的方式分析运维态的崩溃问题。

### Operation Analyzer平台入口

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，点击后选择应用，再点击应用崩溃即可查看该类故障数据，具体操作如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/2Hzq4P5qSsm1Y3-J3mPl3A/zh-cn_image_0000002675091215.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=262C5222AC1DAEFB07D1E89DF1658356DC1ABD746884E4CAB54A33F6834B7297 "点击放大")

如果左侧没有出现Operation Analyzer平台图标，也可通过上方导航栏的视图窗口进入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/yWbSV5lxQH2MhTcdFqgHSw/zh-cn_image_0000002675011375.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF1E05FE7279603BB947AEF447ED2F950E8EA4FE2E4B21EC7AABDCE9761B0CA3 "点击放大")

### 问题分析

**Operation Analyzer平台问题查看**

开发者可自定义筛选条件筛选需要查看的问题，可点击列表下具体的问题进一步查看问题详情。基本的操作步骤如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/gUor8zN4SBSHU09quEMVyg/zh-cn_image_0000002645091422.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=4666BD335EB8C085A11013C81CE2B0E3750967B3B99AF9B5B8A9C03EFE89B35D "点击放大")

**Operation Analyzer平台问题详情**

平台的问题详情页同APMS平台功能相同，开发者可查看故障分析与修复建议排查问题。如果修复建议不能支撑解决问题，可进一步查看堆栈信息、上下文数据、符号表进行具体分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/g3ofRlHPQ3evJJKU7tmC6A/zh-cn_image_0000002644931510.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=285DE38AF29E54F04424F148FE47D1F0E4A6CBED2BCCA008CD8D65018226ED35 "点击放大")

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/F5imTxaKSwSROoUj_uknqQ/zh-cn_image_0000002675091217.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=65A91DE71F253C98411F1345D7E0ED014BD8D84A8A8CD1E4FB9E81F1370E6CD3 "点击放大")

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原（通过符号表将堆栈地址转换为可读的函数名和行号）的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原（已有符号表则不需要上传），辅助分析问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/-Rku3An7Tk2fNcGlix1b5A/zh-cn_image_0000002675011377.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=5558BD6FA7008084856B1C838A94EBF492C9E6F5446332E3F4BBE55735C041D4 "点击放大")

上传符号表步骤如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/TFQ-p_vDRwyFIfOTAeMWrw/zh-cn_image_0000002645091424.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=668226DC9844CFE915D108A82FABF3693C8154F9747496F4D39C96ACA7ECAED8 "点击放大")

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，点击故障处可跳转到对应源码中，可辅助开发者更高效的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/DwRLjYCGQpSfqBIGvXuq-w/zh-cn_image_0000002644931512.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=9390D22B75D27CF40D88EE421CEEA7AB5CB5AF4C96B196FA667980B48D2BF064 "点击放大")

查看故障处源码步骤如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/uu6YCptDSHit74JuvYLEmQ/zh-cn_image_0000002675091221.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7B02F82B54077D369A06D72E632B8A6617D435B4868BD124A78AC52C324FF5A "点击放大")

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码（Best Practices为问题定位指导链接）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/RsrHrwiZRc2nLTku1aGugQ/zh-cn_image_0000002675011379.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=11A478036505BEB06EF3C821AE8DF6292C7BAB13F9B11A6E5A3FE7678CA9FA34 "点击放大")
