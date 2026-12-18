---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-native-leak-in-operation
title: 运维态高效处理Native泄漏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 运维态稳定性分析 > 资源泄漏类问题分析 > 运维态高效处理Native泄漏
category: best-practices
scraped_at: 2026-12-19T07:35:41+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:7069cbfe8c16566f5f0180cd4890e8b73c87bbd21fdd71e65b14bd7b2f195578
---

## 概述

Native内存泄漏是一种常见的泄漏类型。本文档主要介绍在运维态下如何利用应用质量管理（APMS）平台（[业务介绍](../doccenter-monitoring/agc-help-apms-introduction-0000002236333914.md)）完成Native内存泄漏的监控、分析、定位及修复全流程。

## 运维态Native泄漏分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/QOU3_NlTSMaLf_ij6UknZQ/zh-cn_image_0000002838551611.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8BABF5E0CF2206E4B345E8A26126A84A55F21948129516B6902090F37D4DB4B)

**排查步骤**

1. APMS故障预警配置：在APMS平台配置Native泄漏监控告警规则，设置监控时段、频率和触发条件。
2. 问题查看与聚类：通过故障预警或主动分析页面，筛选PSS\_MEMORY和RSS\_LEAK类型的泄漏问题，查看Native泄漏趋势与TOP问题列表。
3. 根因定位与分析：分析故障模块、发生次数、影响设备数等关键信息，定位高优先级问题。查看问题详情，通过证据链、分配栈信息和符号表还原堆栈，深入分析泄漏原因。
4. 修复与验证闭环：根据修复建议优化代码，并验证修复效果，形成闭环。

具体排查操作步骤可参考：[APMS平台Native泄漏分析案例](bpta-native-leak-in-operation.md#apms平台native泄漏分析案例)。

### 指标监控与关键信息提取

**Native泄漏监控信息详情**

在故障分析页面中，APMS基于堆栈关键行对同类异常进行精准汇聚，将具有相同泄漏根因和主泄漏方法的异常报告自动聚合成同一类问题，并按照发生占比排序。开发者可查看应用的TOP问题列表，结合业务对问题进行描述，标记优先级与问题状态，高优先处理未修复的高优先级问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/5MbIufZURGWpLzrcZxw2eA/zh-cn_image_0000002810391676.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD517C25AD28E98FE3091959371F52523B00C823D412898D90B62F6A47AC1FD6)

**关键指标说明**

* 故障模块：发生泄漏的模块或组件，用于定位问题范围。
* 发生次数（占比）：泄漏问题发生的频率，帮助判断问题严重程度。
* 影响设备数（占比）：受影响的设备数量，评估问题影响面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/azbOuiCGQ7e4sF7EgiYiBA/zh-cn_image_0000002838551609.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=35E842C1968CD521FA651838243E4BDF375AE38A807D494F45DA84D94E4EE531)

**故障详情页关键信息提取**

故障详情页面可以通过证据链和堆栈信息进一步分析泄漏的原因。

* 证据链

  根据泄漏堆块的分配内存大小区分主次泄漏堆块。展示主次可疑泄漏方法详情以及对应的修复建议。排查优先从主泄漏堆块切入，核查主泄漏方法是否存在异常。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/IDGha4E4T5WSxpFgnaxWsg/zh-cn_image_0000002838551621.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDE900F93918BBCB40912105AF8C79E53C6FCED9BFCAEF5D9CCEDDB4EAB8D13F)
* 分配栈信息

  展示当前选中的泄漏堆块和泄漏方法对应的堆栈信息。通过堆栈分配详情、堆栈树分配和火焰树三种不同的形式展现，以便开发者更直观更便捷地查看分配栈信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/X93lE5cKRfudcTiOsJk0MA/zh-cn_image_0000002838551615.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AB3A6638822394C11535C15B3FB5FD9E620514583EE4956166CE8CA0A71CB3E)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/kZQphHMESSOIx7ZOajjDYg/zh-cn_image_0000002810391694.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AB8EBDDB49BB4E3E359806FAD0579B5B15CEBF4E9E080AD67400B7B1684F1F6)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/zzJO1DgQSpiq5K4s9dqTXQ/zh-cn_image_0000002838671621.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B9D88E1A5BEFA1B29ED06AD96BA45CACF20F19BCEF7DCE24B909F9D0DAFE2BA)
* 还原堆栈（符号表上传）

  通过上传SourceMap或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/oIULjqQTSEW3hbRM8UP2qg/zh-cn_image_0000002838551601.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3136CC91367B6B46F534DA1E9C6B9355A61E5C8575317D4A64E78D20617A417)

## APMS平台Native泄漏分析案例

### 灰度任务创建

应用灰度特性是一种运维态功能，用于精准采集故障日志。开发者在端侧集成[应用灰度采集](../harmonyos-guides/hiretrieval-intro.md)功能后，该应用可参与应用灰度活动。通过云端平台进行[灰度采集](../app/agc-help-apms-gray-scale-collect-0000002619401669.md)，可圈选部分设备开启故障日志精准采集，帮助开发者快速定位故障。

### APMS故障预警

可以在故障预警平台的告警规则页面，新建告警任务。结合实际业务场景，选择合适的监控时段、监控频率、告警触发条件及其他告警指标，其中Native泄漏对应的指标类型为MEMORY\_LEAK。

建议配置以下告警规则：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/l9haHAhMQ-GkHY4RQNgBcA/zh-cn_image_0000002810391666.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C538CBD828EBB418D2DB17915CB6C354E50D57B744B6CB36CC17DB749F596CF)

配置告警规则后，当应用触发Native泄漏事件，设备会上报故障信息。系统开始收集后台数据，满足告警触发条件后，系统将发出预警。可参照下图步骤查看故障告警：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/oq_YFj9DQQqsbCHDe3sWEA/zh-cn_image_0000002810391690.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=94C5F0E03DFF75BFEC6BFF7B1CF2DEE89A4F2E417A26B9A34AED2EDCFE8DBB0C)

收到预警后，可点击“查看”进入故障指标页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/QDINDR7rS_Cq_yL-7BDJlQ/zh-cn_image_0000002838551603.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=896E3F14887A57079FA6E9B79DE87CE78D5A985535DDFD33F18217574FD990DB)

故障指标页面包含趋势分析、维度分布和TOP问题列表。开发者可以在界面设置不同的筛选条件对冻屏问题进行个性化分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/dTUsSsp6SH-b8eMxBf1Yfw/zh-cn_image_0000002810551678.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=28F09E414A6709F210055DB90477FA39F17998854765E4F5000088C6630822B9)

点击TOP问题列表中的查看，可以进入问题详情页查看问题详情，进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/ppY266-mTU6gTTv5tGrDhw/zh-cn_image_0000002810391668.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA6A0047C60D440372B3FCAAF1798639964BDF36F2863AD8D578739AC9B657D4)

开发者也可直接点击故障分析页面，通过条件筛选查看具体的TOP问题列表，点击查询按钮进入问题详情页进行进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/APnN38nERjSJWv6Q7rPCFQ/zh-cn_image_0000002838671629.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A9B617D0E20B5123F8BF503E8B2FBE3BFBBC05EBB1E4D8E430EA4AC5210C09D)

### 问题查看与聚类

**聚类规则说明**

平台根据以下规则进行问题聚类：

* 相同特征ID：将具有相同特征ID的问题聚合在一起。

**TOP根因聚类**

在问题列表中，每个问题都是同一类问题的汇总。APMS基于堆栈关键行进行准确的同类异常汇聚，将具有相同或相似泄漏堆栈的异常报告自动聚合成一个问题。开发者可点击“查看”进入问题详情页查看详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/F6zZTUoFSNWt0PtkIQ1clw/zh-cn_image_0000002838551593.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D65995427B4C21D86B1CF4A63BAD0E0D9F02F573F1B571CBF41E4791B659524)

### 根因定位与分析

**基础信息定位**

点击问题列表中的某个问题进入详情页后，APMS 将提供以下核心分析信息，帮助开发者高效定位根因。

问题概要：展示问题的核心身份信息，包括故障类型、故障模块，帮助开发者快速判断崩溃的基本属性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/9Ze5iGDtS4izYy2xlFWJEw/zh-cn_image_0000002810391660.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=E66A852331C1E5B91C4C852238342AAC97DCAA4038990E90FA9275C23AD8FAA0)

聚类数据：基于堆栈关键行和过滤筛选跳转聚类同类故障，帮助开发者评估问题的影响范围与严重程度。

分析报告：提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、ROM版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。此处demo展示的故障模块是leak\_thread。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/dUL9qnUvQ6u-vr_Z-SMCeg/zh-cn_image_0000002810391662.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB0B051D11A78981DD6F0CF5E16614AE4163A3437A23F4B1677E5D0F9C055371)

**证据链分析**

证据链展示主泄漏和次泄漏具体方法位置。开发者可根据平台解析出的泄漏堆栈和故障原因，参照优化建议定位问题代码，完成修复与验证。

根据故障详情分析得出：可以看出规格为4096B的堆块为核心泄漏堆块，libanon.so为核心泄漏库，leak\_thread为核心泄漏方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/9yMPjrU8T6ahAm35ARKT_g/zh-cn_image_0000002810391682.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=C138CA437DFA0E4D2D960959D2F907635D23C5CEC54F20398F1FB6AE906B8256)

堆栈信息分析：三种形式（堆栈分配详情、堆栈树分配和火焰树）用于查看方法调用关系和疑似泄漏故障处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/sgejduunSlSAe02lB9C0dw/zh-cn_image_0000002838551591.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=570EADC221823EB2DA04FBEB830A267E54DE8F12AA0DAA8A883D48FC8DECEA41)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/9MfAE_vnSqCCbZ0jbSEW0g/zh-cn_image_0000002838551587.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=265F3D3126D4FA0F6A83A5DAA0CCAE6450A603EAA7925FDAB34179EABD7D7447)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/MPtGHPY5QJqGobwKTwnm2Q/zh-cn_image_0000002810391664.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8CF8E4326319B09315D917D7FC3CF9D7376359C04A3EF472EE9754310E6369E)

**下钻分析**

下钻分析的核心逻辑是从一个汇总的指标或表象问题出发，将其拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据故障特征ID进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/UnmwgYoRTIummrnU4wjjZA/zh-cn_image_0000002810551686.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=73CE66C72FD46888930142ABFE21F26A1A4946650CE355E5F76D99E887F5B60B)

### 修复与验证闭环

**修复建议**

故障详情页面会提供修复建议，开发者可根据建议优化代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/dXbWNsX0RKeV_8vOWHRUrQ/zh-cn_image_0000002838551597.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=20E47602783E08BF42AF1352D3F2679A8B3CD90EFDDFC539D22CF17564EBA041)

**修复建议与闭环**

1. 修改问题之后，可以在分析页面对应的泄漏对象标记已修改，并关注新版本的崩溃数据。
2. 对比修复前后的问题发生率，确认修复是否有效。

**故障模式库**

故障模式库中会收录常见的Native泄漏事件，针对不同的Native泄漏事件提供最佳实践和修复方案，并且还会提供案例库、收录Native泄漏问题案例和解决过程。开发者可以根据故障匹配到对应的案例，更方便高效的优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer是DevEco Studio的插件，通过该插件可查看应用故障数据，数据与APMS平台一致。

### Operation Analyzer平台入口

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，点击后选择应用，再点击资源泄漏即可查看该类故障数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/4mM2SFvrS42bX3UeI7oLjA/zh-cn_image_0000002810391658.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=4638374656C774463957CD7744CD74A3C1D8C13022C3433DC372480325533221)

### 问题分析

**Operation Analyzer平台问题查看**

开发者可自定义筛选条件筛选需要查看的问题，可点击功能列表下具体的问题进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/RsXL6rw9SdarFH2qqHAF_g/zh-cn_image_0000002838551589.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=12D4115A2FE9D0C31616E5AC81738DFF533D7349DAC859F3FB23151CB846F29F)

**Operation Analyzer平台问题详情**

平台的问题详情页同APMS平台功能相同，开发者可查看故障分析与修复建议排查问题。如果修复建议不能支撑解决问题，可进一步查看证据链、现场数据进行具体分析，符号表页签支持上传符号表，还原堆栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/JSxVebViTkGA1xP6k-S2Jg/zh-cn_image_0000002810551682.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=B70E3342A357787584B46162B21B6D4632E07625873BC9040B9B4952B0BD1876)

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/MFx7ozXNSZCOn8BZB-2lWw/zh-cn_image_0000002838551595.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED7113E97511CF5840D3647EC54C05911196A9322D15AAF2B68549F8EB3F9E4E)

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原，辅助分析问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/1hNHms6QSq6cl9miWNDBQg/zh-cn_image_0000002810551696.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CAF098EDBF419774A1A0FD3B3581752E1F11036AD8DE4AC1D1C786D42C973BE)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/xdfa662yTsmzMJoPMibfVw/zh-cn_image_0000002838671635.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=198D78FEEEA59CB7DA6F8F6DD997D149DDA6EED45074D45465F0D58DC4FD14E7)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/sosPgx0KS5KKyYy_fR4EmA/zh-cn_image_0000002810391672.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=14E75058CA7E97D7853EF7C4ACA0F18B75A67C0684CE4178A02485AAB9190C71)

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，点击故障处可跳转到对应源码中，可辅助开发者更高效的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/bNfKwpoqS92DkEtKs7ijMQ/zh-cn_image_0000002838551623.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F280BDA2DF06ED35A99239EF88869A3DB0C79E9315D88709D13F05CFCD06466)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/QAuBnlVNT_SLw7oAHYJ0_Q/zh-cn_image_0000002810391684.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EAE9003C316A62775BEAE027E70E499B26B66BC34A697692E221DBB7BC42C9B)

### 问题修复

Operation Analyzer平台会给出泄漏堆块、泄漏函数与修复建议，开发者可根据修复建议修复问题代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/0TIip0E_TYarLCaXvbrPAA/zh-cn_image_0000002838671623.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=18D5BB277EEB820B8826D451008D1F682BCE2F63D5A8395FEC4AFD156348A39C)
