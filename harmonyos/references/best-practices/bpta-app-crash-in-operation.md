---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-app-crash-in-operation
title: 运维态高效处理应用崩溃
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 运维态稳定性分析 > 应用崩溃类问题分析 > 运维态高效处理应用崩溃
category: best-practices
scraped_at: 2026-12-19T07:35:40+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:09d90e1f61471514a10a62dfb26624fe7f36ed0a641628c47792af4e8ff9ddd7
---

## 概述

应用崩溃是应用性能优化的重要问题，本文介绍在运维态下如何通过APMS平台（详见[业务介绍](../app/agc-help-apms-0000002235870062.md)）对应用崩溃事件进行标准化排查、分析、定位和修复的闭环流程。

## 运维态应用崩溃分析流程

### 标准化排查流程

排查流程如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/pFiSHlzaRVKtSDTDqbFPtw/zh-cn_image_0000002838671857.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=32D72681B0658923835A12C517DFEB032BF02269D83591C044628A9896B0506F)

**排查步骤**

1. 在APMS平台配置应用崩溃监控告警规则，按需设置监控时段、采集频率及告警触发条件。
2. 依托APMS故障指标与故障分析页面，筛选崩溃类问题，查看崩溃趋势、TOP问题清单及TOP耗时函数。
3. 分析故障所属模块、发生频次、受影响设备量等核心指标，识别高优先级问题；进入问题详情页，结合AI分析结论、证据链、现场上下文及采样栈数据，深挖崩溃根因。
4. 参考修复建议完成代码优化，验证修复效果，实现问题闭环管理。

### 指标监控与关键信息提取

**故障分析页面总览**

进入故障分析页面，设置不同的筛选条件对崩溃问题进行个性化分析。筛选条件设置完成后单击“查询”，即可查看指定时间范围和条件下三类指标数据的变化趋势，包括崩溃率、崩溃次数、崩溃设备数。（可按照提示步骤1、2、3操作）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/NDIfqBRtSWi4xcCPNk3HkQ/zh-cn_image_0000002810551904.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=52FB5F7D6B40E9FDAB2F4D7AD170AE945065BE881C116683DA20D26901C8A74D)

**关键指标说明**

* 故障模块：发生崩溃的模块或组件，用于定位问题范围。
* 发生次数（占比）：崩溃问题发生的频率，帮助判断问题严重程度。
* 影响设备数（占比）：受影响的设备数量，评估问题影响面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/ha7IU8sjSP2RUtuutBeHnw/zh-cn_image_0000002838671851.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=80D986CDF3CE7ACC221AE64630BCE655F3A24963AD7CA9C3F4C647AA529067C0)

## APMS平台应用崩溃问题分析案例

### APMS故障预警

**告警总览**

单击告警总览列表可展示指定时间段内的所有告警概览，单击“查看”可查看该告警的详细信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/BQjQPdTmRlq032NUm6me4g/zh-cn_image_0000002810551926.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB695DBA93A86E4DFD99D66C51070A57186815F3FE7A4BC893A4D1B6DF84ECB1)

**告警规则配置**

单击“告警规则配置”，开发者可以根据需要进行配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/aSSnjGHWTgWaKoF4IZPmZw/zh-cn_image_0000002838671847.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B626BAA0713DF95032A7ADF59FEC07E8AFCCF313DAD27C06E480577743971AC)

### 问题查看与聚类

在问题列表中，每个问题都是同一类问题的汇总。APMS基于堆栈关键行进行准确的同类异常汇聚，将具有相同或相似崩溃堆栈的异常报告自动聚合成一个问题。

**聚类规则**

* 相同根因类型：将具有相同故障根因的问题聚合在一起。
* 相同故障模块：将同一模块的崩溃问题归类。

**TOP问题查看**

进入故障分析页面，筛选崩溃问题状态，设置不同的筛选条件（如问题定界、崩溃类型、故障模块、发生次数、影响设备数等）对崩溃问题进行个性化分析。筛选条件设置完成后即可查看指定时间范围和条件下的三类指标数据的变化趋势，包括崩溃率、崩溃次数、崩溃设备数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/C8DQfTI-SiO9z5-vgQ7zog/zh-cn_image_0000002838671879.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=07F19CE6A6FBA8D7976CEF6FA25217C3FE37E9B0334A9AB0A420A444DEEF7813)

### 根因定位与分析

**基础定位信息**

* 故障分析页面总览

  单击问题列表中的某个问题进入详情页后，APMS将提供以下核心分析信息：错误类型、故障模块、故障详情、堆栈信息、现场数据、符号表等，帮助开发者快速判断崩溃的基本属性和高效定位根因。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/snGTbAD4RGeE4hoqrLZnjw/zh-cn_image_0000002810551912.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BDE45FC01BDB9E3D97DD21C410CDA487F2CE80E04716AEE4B329E4961AD78E5)
* 聚类数据

  基于堆栈关键行和过滤筛选跳转聚类同类故障，帮助开发者评估问题的影响范围与严重程度。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/3VSe92soQSSo6Vjbq_tmvA/zh-cn_image_0000002810551918.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A980F95DC104B8F00ECF25825C50B9BCDF6D1CB205AEEBD7AD8B51B8B220AFA)

**AI分析**

平台提供了AI分析日志的功能，会解析问题堆栈，并给出问题根因以及修复建议，协助开发者处理问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/OC8D6wSQQbW8MDCY3wCcxA/zh-cn_image_0000002810551914.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=06967257A599B18303D517865553CD65957B422CD43A40AD08E1C1EE7C831C6F)

**下钻分析**

下钻分析（Drill-down）是一种从汇总的宏观数据出发，沿着特定维度层次逐步深入到更详细、更细颗粒度的数据层面，以探究数据变化原因、定位业务问题的分析方法。核心逻辑是将一个汇总的指标或表象问题，拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据聚类ID或pathname（函数/so路径名称）进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可据此重点关注问题高发的版本及设备，更精确地定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/JYG85MnGQ5OWvKDF8vDpCg/zh-cn_image_0000002838551857.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=90B54D4A8306AA63FC2012050E481508542D8EF2769E14F37B0B409F44F77267)

### 修复建议验证与闭环

**分析报告**

提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、应用版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/GsBIKww5SNuUNSwoY3VCnA/zh-cn_image_0000002810391916.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA980A392A3B65CA023E7C622CE2A87D083A5DFDEDF167A07D84BD163FF17735)

**修复建议**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/dDaHSu_wQc-kaDGwTmyB0Q/zh-cn_image_0000002810551916.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3C3D19318E6B173F0B7FFE3A814CB1EEC7FB254B7AA67E54827D6FD61607A0E)

**故障模式库**

故障模式库收录常见的应用崩溃事件，针对不同的崩溃事件提供最佳实践和修复方案，并提供案例库收录崩溃问题案例和解决过程。开发者可以根据故障匹配到对应的案例，更高效地优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台一致，开发者在DevEco Studio上也可以使用相同的方式分析运维态的崩溃问题。

### Operation Analyzer平台入口

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，单击后选择应用，再单击应用崩溃即可查看该类故障数据，具体操作如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/bFB369YRSLufl6KVZVTo0Q/zh-cn_image_0000002838551827.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=87B74EFC87A4BA72AF9E30DFF343B2EFEECCAC80015F1BED8D84E8253BAE3777)

如果左侧没有出现Operation Analyzer平台图标，也可通过上方导航栏的视图窗口进入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/-mHTtKwRQpa50KEbH6kL8w/zh-cn_image_0000002838551855.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F1F19483CA3E2F16C8045B2A3B1E42D8B9EC654D43034361C4EE20A060E5183)

### 问题分析

**Operation Analyzer平台问题查看**

开发者可自定义筛选条件筛选需要查看的问题，可单击列表下具体的问题进一步查看问题详情。基本的操作步骤如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/gs8lGmUdTjWvDYJaOFvBug/zh-cn_image_0000002810391910.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E31D50F45798340111EC98AC919D9AADACF45B9221D4B8FCD9F5926698988F5)

**Operation Analyzer平台问题详情**

平台的问题详情页同APMS平台功能相同，开发者可查看故障分析与修复建议排查问题。如果修复建议不能支撑解决问题，可进一步查看堆栈信息、现场数据、符号表进行具体分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/biS58h7TQyuwfgleCbjzdQ/zh-cn_image_0000002838671849.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=46BF052363756B9361A0038A2CA5542AE1C5AF868A5A92618BF561D275C29D34)

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/JdGTGLUETXmPC-9chyXG6g/zh-cn_image_0000002810551910.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB1A635C8455D64BE1F16A299D8ADE47ECFBD725A7A0A2C4D34A47498334E9A6)

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，上传符号表（.so/.map/.json文件）完成堆栈还原（已有符号表则不需要上传），辅助分析问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/4DhZtybCT_CClc6Hg-TjwQ/zh-cn_image_0000002838671865.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FE9B847BAAE28CA80078EBB9D2AE1F6D44DA47534B934592ED43D11755BB3A6)

上传符号表步骤如下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/ZDWglxqPSTWDXG0KecZxjw/zh-cn_image_0000002838551825.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7C63FAE20148823B6B7B6288EC6E3689476E4F4BAE5863B07C2EA05B8B715DB)

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，单击故障处可跳转到对应源码中，可辅助开发者更高效地定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/bWb5RA1STF2f7m_5qeI4nw/zh-cn_image_0000002838551851.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFB0E4FBDE095F7A863B457A73E66786B57D04A4126AB21A0E3ED09DD8DCBAD7)

查看故障处源码步骤如图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/cvQmXKuDTJeh58bhB70Ueg/zh-cn_image_0000002810391928.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=6526B2679591766B66EF744F8D23F6DEE8AB5D18BE17284DCBCA652F558B9DA1)

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码（Best Practices为问题定位指导链接）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/KcZV7HoFSkiFwc3i5Dp1FQ/zh-cn_image_0000002810391918.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F64A28C44D765B3604A9BDED41F0B99031412B5E376F7C63E975FBD5E404B33)

## 基于DevEco Code平台分析

### DevEco Code平台

DevEco Code支持通过npm包管理器进行分发，开发者可以在系统命令窗口或PowerShell中全局安装后，独立调用相关命令，灵活性高。同时，DevEco Code也支持在DevEco Studio的集成终端中直接使用，开发者无需额外配置即可在DevEco Studio终端调用相关命令，操作便捷。

开发者可通过以下链接完成DevEco Code平台的[下载与安装](../doccenter-deveco-studio/ide-deveco-code-install.md)。

### 案例分析

**开发者定位流程**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/RJLhhWgfThej-K1k9VHPyA/zh-cn_image_0000002810391896.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7A30E3A3F3299DADB193E0019628DF4B9EC29598653A09141175B30D60B1E0B)

**启动与登录**

在源码工程目录下打开DevEco Code并且登录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/p8KoUq6GQ5q-hzWwz3zRSg/zh-cn_image_0000002838551859.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F414A2664F110FB426935E10A7149AE4CBAB7FC0B763CFF71AE9B40590F0BE9)

**关联DevEco Studio**

在输入框中输入DevEco Studio的安装路径进行绑定。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/nqjxgKekRcq9zn0DAkXgWw/zh-cn_image_0000002810391932.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=63C7902757D028D420CF2CFC15CE56168FCA82018A7EFE56FC8AE69BD2F4153F)

**获取崩溃日志文件**

从APMS平台的故障详情页面下载崩溃日志文件，这里以CppCrash日志为例，或者通过[示例代码](bpta-app-crash-in-operation.md#示例代码)工程触发一个CppCrash日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/MR7k6nDVSM67UeCTVl6fwQ/zh-cn_image_0000002838551841.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=7742FE74BEB58991274CFD079BC992BFA6B4899B19AA92C5D28A038D8102EE7F)

**下发提示词**

在输入框中输入提示词：/analyze 帮我分析一个CppCrash问题，日志文件路径为（CppCrash日志文件的路径）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/nZv7IYv2QjWQiHEdl4rR0w/zh-cn_image_0000002810391924.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EE70974ABB2A409616E69F6668D7255B8539E074726906962B53D92F479A12A)

**分析结果**

DevEco Code可对日志内容进行分析，输出判别结果、问题根因、分析依据、问题代码行、修复建议，并生成HTML报告文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/YLMLkOBDRmm474fmanns0g/zh-cn_image_0000002810391926.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC910840E2A51D89E0A5422A62CE905F505BE8C89D49E719F929A6E771F201EE)

**HTML报告文件**

这份HTML报告是DevEco Code生成的CppCrash分析报告，主要包含故障基本信息、根因分析、三级根因定位、证据链、根本原因、根因模块、修复建议。正文包含故障信息、分析证据、根因判定及代码级修复建议，支持锚点跳转与打印。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/iLd5sy3QS7KzwbUxJhJwJA/zh-cn_image_0000002810551934.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5D388D983ECFDCB1E4027F773F508F1B440FDC92CA0576CE4DB5319CF95566E)

**执行修复**

开发者可查看故障分析信息，确认后在输入框中输入提示词：请修复。DevEco Code将自动完成问题修复和验证，并输出结果说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/C3WQHVmbTp2MS6B4y_HIog/zh-cn_image_0000002838551835.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=68C16E6C3A3EBD65D41DAA3EE05519D2660ACE3A87DD377562E2AA4449DFAE61)

### 示例代码

[内存越界（踩内存）分析](https://gitcode.com/HarmonyOS_Samples/BestPracticeSnippets/tree/master/AppCrash)
