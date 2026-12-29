---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-app-crash-in-operation
title: 运维态高效处理应用崩溃
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 运维态稳定性分析 > 应用崩溃类问题分析 > 运维态高效处理应用崩溃
category: best-practices
scraped_at: 2026-12-29T10:56:59+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:1e55548d9195f628d7c7b712482dc1dd59387a966fe2a93ee014ab4003714cde
---

**说明** 

本文章依赖的应用质量管理服务（APMS）仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 概述

应用崩溃是应用性能优化的重要问题，本文介绍在运维态下如何通过APMS平台（详见[业务介绍](../app/agc-help-apms-0000002235870062.md)）对应用崩溃事件进行标准化排查、分析、定位和修复的闭环流程。

## 运维态应用崩溃分析流程

### 标准化排查流程

排查流程如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/58QGNb5CQvWYnb-NxzwcUA/en-us_image_0000003600201860.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9A17F97483176CC59D9227E1475A38C272A6E569EFDFEF31DFFF79D0FE2D298)

**排查步骤**

1. 在APMS平台配置应用崩溃监控告警规则，按需设置监控时段、采集频率及告警触发条件。
2. 依托APMS故障指标与故障分析页面，筛选崩溃类问题，查看崩溃趋势、TOP问题清单及TOP耗时函数。
3. 分析故障所属模块、发生频次、受影响设备量等核心指标，识别高优先级问题；进入问题详情页，结合AI分析结论、证据链、现场上下文及采样栈数据，深挖崩溃根因。
4. 参考修复建议完成代码优化，验证修复效果，实现问题闭环管理。

### 指标监控与关键信息提取

**故障分析页面总览**

进入故障分析页面，设置不同的筛选条件对崩溃问题进行个性化分析。筛选条件设置完成后单击“查询”，即可查看指定时间范围和条件下三类指标数据的变化趋势，包括崩溃率、崩溃次数、崩溃设备数。（可按照提示步骤1、2、3操作）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/XzW5BBC3TcaNn6YClLD6eQ/en-us_image_0000003600082372.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5855702A39EB3F2BD855A9A4F0C32D3020F28B41CB3C73A35C846140EE522BD)

**关键指标说明**

* 故障模块：发生崩溃的模块或组件，用于定位问题范围。
* 发生次数（占比）：崩溃问题发生的频率，帮助判断问题严重程度。
* 影响设备数（占比）：受影响的设备数量，评估问题影响面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/Ng6lu4b9TSmKrpNwvQROlA/en-us_image_0000003600142319.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CAA31B0D31CE5478442305996ACD2D8F2203074C48A4DA7C1B294CF971CE553)

## APMS平台应用崩溃问题分析案例

### APMS故障预警

**告警总览**

单击告警总览列表可展示指定时间段内的所有告警概览，单击“查看”可查看该告警的详细信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/00wC_pl1Sz65aKlYQPWAFQ/en-us_image_0000003600201861.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AED42D4ACC17FAA41400BDC4EC75172B19438E8D4DEE3DCB5390FF9EA57C43C)

**告警规则配置**

单击“告警规则配置”，开发者可以根据需要进行配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/gLfua72URaegHB_3KF5ggQ/en-us_image_0000003600082373.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0A5C2E509999FFC181CC8D65100564ACBB9500725C7788F630B08516A25C649)

### 问题查看与聚类

在问题列表中，每个问题都是同一类问题的汇总。APMS基于堆栈关键行进行准确的同类异常汇聚，将具有相同或相似崩溃堆栈的异常报告自动聚合成一个问题。

**聚类规则**

* 相同根因类型：将具有相同故障根因的问题聚合在一起。
* 相同故障模块：将同一模块的崩溃问题归类。

**TOP问题查看**

进入故障分析页面，筛选崩溃问题状态，设置不同的筛选条件（如问题定界、崩溃类型、故障模块、发生次数、影响设备数等）对崩溃问题进行个性化分析。筛选条件设置完成后即可查看指定时间范围和条件下的三类指标数据的变化趋势，包括崩溃率、崩溃次数、崩溃设备数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/bISspXF9T5qwH4eQ3Qi_gw/en-us_image_0000003600142320.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=A69F38315DE00765A3CF269A779C76193C44B41C3C1D4ACA645B73928E89C7E6)

### 根因定位与分析

**基础定位信息**

* 故障分析页面总览

  单击问题列表中的某个问题进入详情页后，APMS将提供以下核心分析信息：错误类型、故障模块、故障详情、堆栈信息、现场数据、符号表等，帮助开发者快速判断崩溃的基本属性和高效定位根因。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/6jZQ3Bf9RQ6whAirRgtbXg/en-us_image_0000003600201862.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=23637B00A58CA7F9402A476BFE95AE5EB155B8001ABCAE4A7A051C121A1F3D41)
* 聚类数据

  基于堆栈关键行和过滤筛选跳转聚类同类故障，帮助开发者评估问题的影响范围与严重程度。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/FlkdgDbdQCKeGe-td_AuuA/en-us_image_0000003600082374.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CDCDACDF422686633122B2FC40A6F5665F7786AFD727B71F3F050E8E06BA4C0)

**AI分析**

平台提供了AI分析日志的功能，会解析问题堆栈，并给出问题根因以及修复建议，协助开发者处理问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/mOD7n_hJTkKVgBPQIePngw/en-us_image_0000003600142321.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF2390FF3A53877450BB28E951AB1295C3F1D0F5A0C33E325A633ADCE97960D1)

**下钻分析**

下钻分析（Drill-down）是一种从汇总的宏观数据出发，沿着特定维度层次逐步深入到更详细、更细颗粒度的数据层面，以探究数据变化原因、定位业务问题的分析方法。核心逻辑是将一个汇总的指标或表象问题，拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据聚类ID或pathname（函数/so路径名称）进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可据此重点关注问题高发的版本及设备，更精确地定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/2EjwsnJvQxOkHC7sIvSvoA/en-us_image_0000003600201863.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3D3F649FC4B16F08232E936CAE9945C104CEB555614B96E91046153CFCB2697)

### 修复建议验证与闭环

**分析报告**

提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、应用版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/XoXr6pNvR2uXLDE4PdmLbg/en-us_image_0000003600082375.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDA04D10D4B62B48C849F3DDE2A3BC072D08C261E232D3D11DACD86170D5BA13)

**修复建议**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/00Uc7pFIS7qgtktIcrEHsw/en-us_image_0000003600142322.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=55700E8365AAFE231E11593ACBC9E25FD6AB49FF6A2CB7B6C0A4823AA5B6EC75)

**故障模式库**

故障模式库收录常见的应用崩溃事件，针对不同的崩溃事件提供最佳实践和修复方案，并提供案例库收录崩溃问题案例和解决过程。开发者可以根据故障匹配到对应的案例，更高效地优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台一致，开发者在DevEco Studio上也可以使用相同的方式分析运维态的崩溃问题。

### Operation Analyzer平台入口

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，单击后选择应用，再单击应用崩溃即可查看该类故障数据，具体操作如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/oYNlKbNEQ0ezanGA4icSpQ/en-us_image_0000003600201864.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC9B8B2D2A544B0CCD002B346D6211FE7E0AB8F26C2499A11D5BAA8255DC5A0E)

如果左侧没有出现Operation Analyzer平台图标，也可通过上方导航栏的视图窗口进入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/U8asrdmlS5KngOO22xk6iA/en-us_image_0000003600082376.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=44CB4A1A232A72A559CF64E4E5E9D5ADD76B465D699A65124864AEBF3DB6340A)

### 问题分析

**Operation Analyzer平台问题查看**

开发者可自定义筛选条件筛选需要查看的问题，可单击列表下具体的问题进一步查看问题详情。基本的操作步骤如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/d6CSmtSxR5S_86ITndhkSg/en-us_image_0000003600142323.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=86C1B79800519965FF59D0319A8A748997976C66D4CAEFAC4A2A2B4054F19516)

**Operation Analyzer平台问题详情**

平台的问题详情页同APMS平台功能相同，开发者可查看故障分析与修复建议排查问题。如果修复建议不能支撑解决问题，可进一步查看堆栈信息、现场数据、符号表进行具体分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/t3SeoM97Q-iA5r70xZRlqg/en-us_image_0000003600201865.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=662B637730ACCF8435DC701D073C6EAB6FE08639BEEB5C8D1E92C6273ED8ADA5)

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/xTRsth30SLKpJs3n0j50dg/en-us_image_0000003600082377.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=17F75A4F27CA40B8EFC1DD5AE99B5131B3BF77C41A9DBBD22DCD0480EBC0E953)

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，上传符号表（.so/.map/.json文件）完成堆栈还原（已有符号表则不需要上传），辅助分析问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/ZIX9FBFqRPCcYKgObGLA3Q/en-us_image_0000003600142324.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=14487DECE631229E5821EC3F557203E7BE99B419B27E8B411CC1312D8403D559)

上传符号表步骤如下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/S506AFi_RjuxU2WnLuZiuQ/en-us_image_0000003600201866.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=79E9CB930831B46498C67CFCFDBE368C47E36FFBA3692255FFE3AD4968D89E60)

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，单击故障处可跳转到对应源码中，可辅助开发者更高效地定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/0cmDYyq2Ri2pym_B8EqTdA/en-us_image_0000003600082378.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=0937B308ABEF09A09DDEFCF21F2D1E42FE0F0201AD7D210354563E3D4854A3F4)

查看故障处源码步骤如图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/EYkkMiiTTCmG0LcQZszlBw/en-us_image_0000003600142325.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9311A04F8DC21ADED8192EA5933A9DFB6B8928B224F6F275F2A9EE471742AF0)

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码（Best Practices为问题定位指导链接）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/Sf6N8APpQie3KDl_ibSQrw/en-us_image_0000003600201867.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EAE67ED393CAE096EF1FCD2EBED257DC83DF0F1DA5C3E37234D312E904F5400)

## 基于DevEco Code平台分析

### DevEco Code平台

DevEco Code支持通过npm包管理器进行分发，开发者可以在系统命令窗口或PowerShell中全局安装后，独立调用相关命令，灵活性高。同时，DevEco Code也支持在DevEco Studio的集成终端中直接使用，开发者无需额外配置即可在DevEco Studio终端调用相关命令，操作便捷。

开发者可通过以下链接完成DevEco Code平台的[下载与安装](../doccenter-deveco-studio/ide-deveco-code-install.md)。

### 案例分析

**开发者定位流程**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/81Vv9xeOSCWR1ONxNiiS_Q/en-us_image_0000003600082379.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7F83A3AF3B89D512D97A059B86A90B8A6145434208A5EEB113181E0176F421F)

**启动与登录**

在源码工程目录下打开DevEco Code并且登录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/8vJ-bYXlSkucHT0uWEi64A/en-us_image_0000003600142326.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD0E151946B209C0A29544F2E947898917AA55E3A00031962AAA80BD266CF473)

**关联DevEco Studio**

在输入框中输入DevEco Studio的安装路径进行绑定。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/dgVnKIcYTy2sTvMOXHhPMA/en-us_image_0000003600201868.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=A097540802C9BE8380EB3595F8912D43E4882A95207B6354DE70BFAF22098C93)

**获取崩溃日志文件**

从APMS平台的故障详情页面下载崩溃日志文件，这里以CppCrash日志为例，或者通过[示例代码](bpta-app-crash-in-operation.md#示例代码)工程触发一个CppCrash日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/8V3qZJ46Rn6B_9BsEzFyLw/en-us_image_0000003600082380.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=2325BFF228F9C25FC5CBC8DA9F2DFE61D557532383562EAE743D02B16556505D)

**下发提示词**

在输入框中输入提示词：/analyze 帮我分析一个CppCrash问题，日志文件路径为（CppCrash日志文件的路径）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/yWFHnFVLTiKT2wkzlabD9Q/en-us_image_0000003600142327.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=1928A0A6D022F6E908342CAA0C89F9F7DE1C64684D339817AA1397C3634F3B31)

**分析结果**

DevEco Code可对日志内容进行分析，输出判别结果、问题根因、分析依据、问题代码行、修复建议，并生成HTML报告文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/1UWd4Sk9RjuPpivaAESA9Q/en-us_image_0000003600201869.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F64EC9AA6C891F64CA06775750D3CDEA17E4A2688268EF2671396FFF7A17607)

**HTML报告文件**

这份HTML报告是DevEco Code生成的CppCrash分析报告，主要包含故障基本信息、根因分析、三级根因定位、证据链、根本原因、根因模块、修复建议。正文包含故障信息、分析证据、根因判定及代码级修复建议，支持锚点跳转与打印。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/WiWHrqTkSt6FTRna9lnmOA/en-us_image_0000003600082381.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=6696E90DBBA6412EC70BC50E8FF554D831B64A1191F29DE6332E69DFE87325DD)

**执行修复**

开发者可查看故障分析信息，确认后在输入框中输入提示词：请修复。DevEco Code将自动完成问题修复和验证，并输出结果说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/oSo-kGo0R7eq76b4i7ruow/en-us_image_0000003600142328.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BB47F5773D725E0EA68FE1FDACDA26EEC9A5271BE88112FF72EEC9D356F8F7B)

### 示例代码

[内存越界（踩内存）分析](https://gitcode.com/HarmonyOS_Samples/BestPracticeSnippets/tree/master/AppCrash)
