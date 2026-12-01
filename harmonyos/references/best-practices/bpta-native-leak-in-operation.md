---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-native-leak-in-operation
title: 运维态高效处理Native泄漏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 运维态稳定性分析 > 资源泄漏类问题分析 > 运维态高效处理Native泄漏
category: best-practices
scraped_at: 2026-12-01T17:27:14+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:e5cd5c3bc89200ce5e86e082062400836b9cb1f80d3b4c7684ebe05f6adb7949
---

## 概述

Native泄漏是一种常见的泄漏类型。本文档主要介绍在运维态下如何利用应用质量管理（APMS）平台（[业务介绍](../doccenter-monitoring/agc-help-apms-introduction-0000002236333914.md)）完成Native泄漏的监控、分析、定位及修复全流程。

## 运维态Native泄漏分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/famklN7pSFeBRAEzPbxY9Q/zh-cn_image_0000002645091436.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CA581AC3D03262B29FBAE66334C53E390FF4C7862531C6E54EAEEC5D7326BC3 "点击放大")

**排查步骤**

1. APMS故障预警配置：在APMS平台配置Native泄漏监控告警规则，设置监控时段、频率和触发条件。
2. 问题查看与聚类：通过故障预警或主动分析页面，筛选PSS\_MEMORY（Proportional Set Size内存）和RSS\_LEAK（Resident Set Size泄漏）类型的泄漏问题，查看Native泄漏趋势与TOP问题列表。
3. 根因定位与分析：分析故障模块、发生次数、影响设备数等关键信息，定位高优先级问题。查看问题详情，通过证据链、分配栈信息和符号表还原堆栈，深入分析泄漏原因。
4. 修复与验证闭环：根据修复建议优化代码，并验证修复效果，形成闭环。

具体排查操作步骤可参考：[APMS平台Native泄漏分析案例](bpta-native-leak-in-operation.md#section14745785205)。

### 指标监控与关键信息提取

**Native泄漏监控信息详情**

在故障分析页面中，APMS基于堆栈关键行对同类异常进行精准汇聚，将具有相同泄漏根因和主泄漏方法的异常报告自动聚合成同一类问题，并按照发生占比排序。开发者可查看应用的TOP问题列表，结合业务对问题进行描述，标记优先级与问题状态，优先处理未修复的高优先级问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/j-tlRlhDTxq1pRIo4fSa5A/zh-cn_image_0000002644931526.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=F05ED3FF7DE78672DF14C3F4926DF46BA57964967F27504EA3E826965805590B "点击放大")

**关键指标说明**

* 故障模块：发生泄漏的模块或组件，用于定位问题范围。
* 发生次数（占比）：泄漏问题发生的频率，帮助判断问题严重程度。
* 影响设备数（占比）：受影响的设备数量，评估问题影响面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/Zu5cuusaR4WvQj5wq0B3Rw/zh-cn_image_0000002675091233.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=E088E79E0CA3FA22F2325C3C3F9D5A0613280B67C968061C8D1CE633CCFE1246 "点击放大")

**故障详情页关键信息提取**

故障详情页面可以通过证据链和堆栈信息进一步分析泄漏的原因。

* 证据链

  根据泄漏堆块的分配内存大小区分主次泄漏堆块。基于上述分析，平台将展示主次可疑泄漏方法详情以及对应的修复建议。排查优先从主泄漏堆块切入，核查主泄漏方法是否存在异常。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/NC_1BKT0R_OcH-utZlG2qw/zh-cn_image_0000002675011391.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=70DED1C35F49BF69D6A66B66C34D99C903024E24CB090CA884D7A840A38B3B04 "点击放大")
* 分配栈信息

  展示当前选中的泄漏堆块和泄漏方法对应的堆栈信息。通过堆栈分配详情、堆栈树分配和火焰树三种不同的形式展现，以便开发者更直观便捷地查看分配栈信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/fktXKT_RRCKl03LiRavu4Q/zh-cn_image_0000002645091438.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB603D02E93F8E7529DF21690234AD289B14D57ADF8AD50CC1817FE5454996B1 "点击放大")

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/YR7iRq1vTbWme0vGrAMTfw/zh-cn_image_0000002644931528.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1E7D964AA91FCE30C8C8557D0E62A3DED70987074A6176B05C2FD849C0E3F36 "点击放大")

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/rfqwEIKlTJWCIw46xvhQ_A/zh-cn_image_0000002675091235.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E24A122C300121A74ADA2AE62B03DE65056E36A16BC2CB07D9A9152B7C41887 "点击放大")
* 还原堆栈（符号表上传）

  通过上传SourceMap或.so符号表文件（JS/Web场景上传SourceMap，Native场景上传.so符号表文件），可将混淆后的堆栈地址还原为可读的代码行号与函数名。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/uOCLXZdaS5enujZhQWuDHw/zh-cn_image_0000002675011393.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=25387AE6F4536A7DFCE3D9B37D48BD5C723069650A09B5271D3A5C798BB4F5D7 "点击放大")

## APMS平台Native泄漏分析案例

### 灰度任务创建

应用灰度特性是一种运维态功能，用于精准采集故障日志。开发者在端侧集成[应用灰度采集介绍](../harmonyos-guides/hiretrieval-intro.md)功能后，该应用可参与应用灰度活动。通过云端平台进行[灰度采集](../app/agc-help-apms-gray-scale-collect-0000002619401669.md)，可圈选部分设备开启故障日志精准采集，帮助开发者快速定位故障。

### APMS故障预警

可以在故障预警平台的告警规则页面，新建告警任务。结合实际业务场景，选择合适的监控时段、监控频率、告警触发条件及其他告警指标，其中Native泄漏对应的指标类型为MEMORY\_LEAK。

建议配置以下告警规则：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/RaC3jHAITICXRhYkok8ISg/zh-cn_image_0000002645091440.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=581414EFBA06EF7124FF0FF996ED1131E3D937DE13D9FC5F84189B2F40349082 "点击放大")

配置告警规则后，当应用触发Native泄漏事件，设备会上报故障信息。系统开始收集后台数据，满足告警触发条件后，系统将发出预警。可参照下图步骤查看故障告警：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/LMXPqPJtTbKoM8ZaTozrlQ/zh-cn_image_0000002644931530.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF2545707C749EC723D4E40AC8C4E7B91F7E7FDB0BB0132151D768E9C9E5133E "点击放大")

收到预警后，可点击“查看”进入故障指标页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/3_2S4xkoTtGuI01-fgRXRw/zh-cn_image_0000002675091237.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E6223EF9EDFFC5A68922AA32B80768CBDF31DE433FC45477FC00BFEA7EFB27C "点击放大")

故障指标页面包含趋势分析、维度分布和TOP问题列表。开发者可以在界面设置不同的筛选条件对Native泄漏问题进行个性化分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/JRdPbJXfQUmC73W-Ou283Q/zh-cn_image_0000002675011395.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=40D0EF5EF72AE312FE2373EFC4C9EAF9A681AC9D3EBAC445891878CBBF4F5434 "点击放大")

点击TOP问题列表中的查看，可以进入问题详情页查看问题详情，进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/vqhlaPpHQyGw6dhDIZsRGQ/zh-cn_image_0000002645091442.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAC5E3A880B4255F754406162DAA9FCF37329CA0B22E78607BBD79A6DD9811AF "点击放大")

开发者也可直接点击故障分析页面，通过条件筛选查看具体的TOP问题列表，点击查询按钮进入问题详情页进行进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/_9oQpvWUQMyHLTWgsNpMng/zh-cn_image_0000002644931532.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5B2F4B9E7A5AF548476867AA0D6F372833E30D54426754D0DFD9EABADF627B3 "点击放大")

### 问题查看与聚类

**聚类规则说明**

平台根据以下规则进行问题聚类：

* 相同特征ID：将具有相同特征ID的问题聚合在一起。

**TOP根因聚类**

在问题列表中，每个问题都是同一类问题的汇总。APMS基于堆栈关键行进行准确的同类异常汇聚，将具有相同或相似泄漏堆栈的异常报告自动聚合成一个问题。开发者可点击“查看”进入问题详情页查看详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/bIDJdUJUSXeAFJsWHAqeHA/zh-cn_image_0000002675091239.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F5D976428BB26576F8EA679B88E391358C95DF937A7A82347A34A95DD0153FE "点击放大")

### 根因定位与分析

**基础信息定位**

点击问题列表中的某个问题进入详情页后，APMS将提供以下核心分析信息，帮助开发者高效定位根因。

问题概要：展示问题的核心身份信息，包括故障类型、故障模块，帮助开发者快速判断崩溃的基本属性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/w03uRu23TpWu9LxKA4be4Q/zh-cn_image_0000002675011397.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1F3D2E328328BC134970938AF4DA4217D223F1920C2D7E6C2E8E0EBE5EF6ED9 "点击放大")

聚类数据：基于堆栈关键行和过滤筛选跳转至聚类同类故障，帮助开发者评估问题的影响范围与严重程度。

分析报告：提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、ROM版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。此处demo展示的故障模块是leak\_thread。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/xm4NeBf7Q22rlwn1U0fxXg/zh-cn_image_0000002645091444.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A17F553B0710F96C49B330A35F8BB3F3C665B2239E760D52E1BDE1B8BA9EFA5 "点击放大")

**证据链分析**

证据链展示主泄漏和次泄漏具体方法位置。开发者可根据平台解析出的泄漏堆栈和故障原因，参照优化建议定位问题代码，完成修复与验证。

根据故障详情分析，可以看出规格为4096B的堆块为核心泄漏堆块，libanon.so为核心泄漏库，leak \_thread为核心泄漏方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/x-8GTGKlRHGknkvygylpHw/zh-cn_image_0000002644931534.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3C0735099A1BC80A53AEBCED435000C1268A8B4473F17232E951643B6887C27 "点击放大")

堆栈信息分析：三种形式（堆栈分配详情、堆栈树分配和火焰树）用于查看方法调用关系和疑似泄漏故障点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/PWfBgfnqSn2vto1JdH3e4w/zh-cn_image_0000002675091241.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=2ECB846B87807AEA34D41ECA499DB67949F25F0FE4B2D826BD52AD191944AF05 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/ZgxXlqf_TwirimMvgoRBHQ/zh-cn_image_0000002675011401.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB35A3AA960648E88A923BB88FFDCF9B8A1A77152CE9F57D3C4DD9D90FB54290 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/2GCbzfWDSfGBysGtm_Qjww/zh-cn_image_0000002645091446.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4DED5F2F5B0C3C63310CB077039185D746651A6D46ECF2DF531945E6E27987E "点击放大")

**下钻分析**

下钻分析的核心逻辑是从一个汇总的指标或表象问题出发，将其拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据故障特征ID进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/OBn5EQZgQFGaZTXNg7g51g/zh-cn_image_0000002644931536.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADBF9EB46E4A139F95558FF42F2EBF7CB4760BC72AD000D96E088AC2FF009E6E "点击放大")

### 修复与验证闭环

**修复建议**

故障详情页面会提供修复建议，开发者可根据建议优化代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/2ZgB7sXaTDmx3M6wzZEE_A/zh-cn_image_0000002675091245.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=538B0431AC2DA7F7E62EBADAF2F3139DD0D3F1445AD1262B162B236428AFC983 "点击放大")

**修复建议与闭环**

1. 修改问题之后，可以在分析页面对应的泄漏对象标记已修复，并关注新版本的崩溃数据。
2. 对比修复前后的问题发生率，确认修复是否有效。

**故障模式库**

故障模式库中会收录常见的Native泄漏事件，针对不同的Native泄漏事件提供最佳实践和修复方案，并且提供案例库，收录Native泄漏问题案例和解决过程。开发者可以根据故障匹配到对应的案例，更方便高效的优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer是DevEco Studio的插件，通过该插件可查看应用故障数据，数据与APMS平台一致。

### Operation Analyzer平台入口

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，点击后选择应用，再点击资源泄漏即可查看该类故障数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/wh7Uzzj3RnKzu88js23GRw/zh-cn_image_0000002675011403.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C291F91681A1DAAB819A6CBB53F18AD1CDF37673FABF7F47A15CE1CB6BD53AF "点击放大")

### 问题分析

**Operation Analyzer平台问题查看**

开发者可自定义筛选条件筛选需要查看的问题，可点击功能列表下具体的问题进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/d4h43gExRPqHyqNxXz6ang/zh-cn_image_0000002645091448.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=549E23439B2CDEF8D0E92865ABD5171193C93A4C60B30A9822A6897B22114439 "点击放大")

**Operation Analyzer平台问题详情**

平台的问题详情页同APMS平台功能相同，开发者可查看故障分析与修复建议排查问题。如果修复建议不能支撑解决问题，可进一步查看证据链、现场数据进行具体分析，符号表页签支持上传符号表，还原堆栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/YYH9mp6WS1-38pC1KmQF3w/zh-cn_image_0000002644931538.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=85B2937478A492A93388149DC82F5D7D9B69C45D4D86924DB2B3A4454ABC29C5 "点击放大")

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/J-M8vwVlQ5mg6wPw2HiaKg/zh-cn_image_0000002675091247.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=B604C39801845FFB192EE6880D40B648B95B8C2C7BD905658FE8614EA9FE92DA "点击放大")

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原，辅助分析问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/W859RfvTRIi1k_OSfTdVtQ/zh-cn_image_0000002675011405.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=79F7D216A61031B3131349F9E2A88E79EF14DFF0885B44810FD99FC1F5C5C56E "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/XEt3UFvLRNGegNKFogTddg/zh-cn_image_0000002645091450.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=C645B8078287D0236CEEDD2BBDFB977E4ABE8EBB7934A3E8CE00995A146D5D42 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/tp4lLVZSTc6rOaSNvS-FSQ/zh-cn_image_0000002644931540.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=361DB4572BCC00ADC49AFDB42D701CC363A801AA56434C825CD57091E33F2847 "点击放大")

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，点击故障处可跳转到对应源码中，可辅助开发者更高效的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/AT4QTEAtRQeQ2IY1yCqoyg/zh-cn_image_0000002675091249.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE8AE8C519B561803669D92B52F74922A348C33E0B5BF86B3CF40E78D0F34956 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/Z8lWBooiQf-5n09oHYBrbg/zh-cn_image_0000002675011407.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F5277961054BBD2013B39661351A4D25C530EEB8CE812696B4D04ED6A15D9CF "点击放大")

### 问题修复

Operation Analyzer平台会给出泄漏堆块、泄漏函数与修复建议，开发者可根据修复建议修复问题代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/7Y7LRqpSSteRJ1xlUiRg7g/zh-cn_image_0000002645091452.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FF24F3F943938602B2DC6880B1BE3A1858E9151ED33BF8A601FD3EF3D8AE8A1 "点击放大")
