---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-native-leak-in-operation
title: 运维态高效处理Native泄漏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 运维态稳定性分析 > 资源泄漏类问题分析 > 运维态高效处理Native泄漏
category: best-practices
scraped_at: 2026-12-16T17:15:29+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:cd74ef4ef7b7517c2bef4a1e441af5ebf047da2dd4c52001ea8e55a9799ddf45
---

## 概述

Native内存泄漏是一种常见的泄漏类型。本文档主要介绍在运维态下如何利用应用质量管理（APMS）平台（[业务介绍](../doccenter-monitoring/agc-help-apms-introduction-0000002236333914.md)）完成Native内存泄漏的监控、分析、定位及修复全流程。

## 运维态Native泄漏分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/ISfoAJ32RnaVQAVX5_UHmA/zh-cn_image_0000002835662797.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=D00B86C32BD44FBF305EBDF164EFE516692237A08F8561437F66FC8B81C15F4E)

**排查步骤**

1. APMS故障预警配置：在APMS平台配置Native泄漏监控告警规则，设置监控时段、频率和触发条件。
2. 问题查看与聚类：通过故障预警或主动分析页面，筛选PSS\_MEMORY和RSS\_LEAK类型的泄漏问题，查看Native泄漏趋势与TOP问题列表。
3. 根因定位与分析：分析故障模块、发生次数、影响设备数等关键信息，定位高优先级问题。查看问题详情，通过证据链、分配栈信息和符号表还原堆栈，深入分析泄漏原因。
4. 修复与验证闭环：根据修复建议优化代码，并验证修复效果，形成闭环。

具体排查操作步骤可参考：[APMS平台Native泄漏分析案例](bpta-native-leak-in-operation.md#apms平台native泄漏分析案例)。

### 指标监控与关键信息提取

**Native泄漏监控信息详情**

在故障分析页面中，APMS基于堆栈关键行对同类异常进行精准汇聚，将具有相同泄漏根因和主泄漏方法的异常报告自动聚合成同一类问题，并按照发生占比排序。开发者可查看应用的TOP问题列表，结合业务对问题进行描述，标记优先级与问题状态，高优先处理未修复的高优先级问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/fSaxDtkXSE2A2P9B2L_EoA/zh-cn_image_0000002835942799.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=70E0F9E5AE629C8A4EAA53D12AB5DDF1717513F0615833098C23C4C4A91A4B76)

**关键指标说明**

* 故障模块：发生泄漏的模块或组件，用于定位问题范围。
* 发生次数（占比）：泄漏问题发生的频率，帮助判断问题严重程度。
* 影响设备数（占比）：受影响的设备数量，评估问题影响面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/Jxszdc2KSUOGYYEJJn0cLA/zh-cn_image_0000002807502806.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD727E0B6F31856E290359BFC875AACEBEECB80A8CE28CC74C2F4F3C23F43078)

**故障详情页关键信息提取**

故障详情页面可以通过证据链和堆栈信息进一步分析泄漏的原因。

* 证据链

  根据泄漏堆块的分配内存大小区分主次泄漏堆块。展示主次可疑泄漏方法详情以及对应的修复建议。排查优先从主泄漏堆块切入，核查主泄漏方法是否存在异常。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/8JfhUI_VQOGMJLXXXedZYw/zh-cn_image_0000002807782798.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F5738C0460EFF126127041B4592754B025F0BC13A3DE01A3D1FC381A2CE33E7)
* 分配栈信息

  展示当前选中的泄漏堆块和泄漏方法对应的堆栈信息。通过堆栈分配详情、堆栈树分配和火焰树三种不同的形式展现，以便开发者更直观更便捷地查看分配栈信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/Hy9Sunu0QjKRYg9MWYA3XQ/zh-cn_image_0000002835662799.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=3312BB22263F36986894D447B408F3B3B6DFA3A3E91DDFA9808663F4C264985C)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/lMENtWfdRtOk_51Y2QZfUQ/zh-cn_image_0000002835942801.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BA6E0BE130D25445141F4F50DA8B50AA295C1242752701963E5532493EC5B1D)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/HEHZa8QZTSS29t-RKh92QQ/zh-cn_image_0000002807502808.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DF8011765FC5F53642A9340347CD9402D49979B2F27DF8347B34A96E2D3159D)
* 还原堆栈（符号表上传）

  通过上传SourceMap或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/SnoUBaC7Q0mRzukO689_4Q/zh-cn_image_0000002807782800.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=E47F4E1788233AA592D2AE58E93B22A1D5A10A4E91C598C3569900A3FD431CDD)

## APMS平台Native泄漏分析案例

### 灰度任务创建

应用灰度特性是一种运维态功能，用于精准采集故障日志。开发者在端侧集成[应用灰度采集](../harmonyos-guides/hiretrieval-intro.md)功能后，该应用可参与应用灰度活动。通过云端平台进行[灰度采集](../app/agc-help-apms-gray-scale-collect-0000002619401669.md)，可圈选部分设备开启故障日志精准采集，帮助开发者快速定位故障。

### APMS故障预警

可以在故障预警平台的告警规则页面，新建告警任务。结合实际业务场景，选择合适的监控时段、监控频率、告警触发条件及其他告警指标，其中Native泄漏对应的指标类型为MEMORY\_LEAK。

建议配置以下告警规则：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/j_e-tpidR2OdJkxwYqul2Q/zh-cn_image_0000002835662801.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB46E3304A69FD54931D2AD9CFC675CD038708EE0DC704A2F5D48DDA3F744FE8)

配置告警规则后，当应用触发Native泄漏事件，设备会上报故障信息。系统开始收集后台数据，满足告警触发条件后，系统将发出预警。可参照下图步骤查看故障告警：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/hQXVRoWZT_Ow_LpJ4MG7Mg/zh-cn_image_0000002835942803.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCE03AD82980077A35819761EFE460ADE893A20BA777CEC650C741B7CABB73E3)

收到预警后，可点击“查看”进入故障指标页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/Jdg_o0gjQlCNUlpZuRQTjg/zh-cn_image_0000002807502810.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1E9744BF9B43A4E13B58DCB5AE505B458BF61F2D0BE6954F8D38A047BD53863)

故障指标页面包含趋势分析、维度分布和TOP问题列表。开发者可以在界面设置不同的筛选条件对冻屏问题进行个性化分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/HozhuKoXQhWHm2bsKJVhsw/zh-cn_image_0000002807782802.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3FAF15F8730994D9F0E6B7F51650F80AD6408550DE8FB7D074F9DAC960F7226)

点击TOP问题列表中的查看，可以进入问题详情页查看问题详情，进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/LOfgG8aEQ7-lIscfPk3IIw/zh-cn_image_0000002835662803.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0C2968304533E23241CF4D37D408EC9B0932329D78FD5517D7CE565FC6A50ED)

开发者也可直接点击故障分析页面，通过条件筛选查看具体的TOP问题列表，点击查询按钮进入问题详情页进行进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/Nps5I9SWR16rAjjqSz7Pyg/zh-cn_image_0000002835942805.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=690ACB092B3CCB564218C8746EA37F6C28B053005922D7EC0EAC12E15254CB31)

### 问题查看与聚类

**聚类规则说明**

平台根据以下规则进行问题聚类：

* 相同特征ID：将具有相同特征ID的问题聚合在一起。

**TOP根因聚类**

在问题列表中，每个问题都是同一类问题的汇总。APMS基于堆栈关键行进行准确的同类异常汇聚，将具有相同或相似泄漏堆栈的异常报告自动聚合成一个问题。开发者可点击“查看”进入问题详情页查看详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/Z07vebA-QIim-dMiefY14A/zh-cn_image_0000002807502812.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=931B685787816700EAB70D73C70FE2885A9F620AB1281D3FBD2D846605E6DEDD)

### 根因定位与分析

**基础信息定位**

点击问题列表中的某个问题进入详情页后，APMS 将提供以下核心分析信息，帮助开发者高效定位根因。

问题概要：展示问题的核心身份信息，包括故障类型、故障模块，帮助开发者快速判断崩溃的基本属性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/xaIgA__zQhuoyhjVJgNLGA/zh-cn_image_0000002807782804.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=735FCE3D07F77EA9173AB6538400BED11829D42216F0EAAFC8BF3005BCE21324)

聚类数据：基于堆栈关键行和过滤筛选跳转聚类同类故障，帮助开发者评估问题的影响范围与严重程度。

分析报告：提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、ROM版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。此处demo展示的故障模块是leak\_thread。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/pX4DvdwJTj6iOxn6FD50DQ/zh-cn_image_0000002835662805.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C6430897379B549A10D2B69FDBD0BFD99F0F717402F0DBAB8B97E673BA307EF)

**证据链分析**

证据链展示主泄漏和次泄漏具体方法位置。开发者可根据平台解析出的泄漏堆栈和故障原因，参照优化建议定位问题代码，完成修复与验证。

根据故障详情分析得出：可以看出规格为4096B的堆块为核心泄漏堆块，libanon.so为核心泄漏库，leak\_thread为核心泄漏方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/W5UOJV3wQWWE0S_oawUNXw/zh-cn_image_0000002835942807.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=058E9A078F4730E49F1C1D08B6A8C2E60B79157F46867EB3A074D4D3CA16DCCD)

堆栈信息分析：三种形式（堆栈分配详情、堆栈树分配和火焰树）用于查看方法调用关系和疑似泄漏故障处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/Xaf4ESpxSyKgWch5p3RqBQ/zh-cn_image_0000002807502814.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=F54CF32010382CAF6A44A9616308456984A55373488EA6CBAA68634F3D8FF4FE)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/8o5lrmtMQxy0AAfA5H64cA/zh-cn_image_0000002807782806.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6513413C92C72C568EC86C1FE07A2BE6D32CBB2F6E988B72D4A08F2F9BF2C8A)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/GHskdNgDRBaln5XlAKeAFQ/zh-cn_image_0000002835662807.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2B8DC8C1D04418E1FB2418820008F6AE8BF89A8306869616A6393E15CD7661D)

**下钻分析**

下钻分析的核心逻辑是从一个汇总的指标或表象问题出发，将其拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据故障特征ID进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/KkCKkpFbS8-wcqwjwa84Vg/zh-cn_image_0000002835942809.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=773DF5E9C31CA1B6780E0CB4A30F777DEBEE576F8242514F6F58FBB437C8DA10)

### 修复与验证闭环

**修复建议**

故障详情页面会提供修复建议，开发者可根据建议优化代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/rQOU2JmqTqWFIfNUPhvQnw/zh-cn_image_0000002807502816.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C73F3B297527BA14333D4CC806655A976C840BE8F50F9B3C54CDEB77FAEC6FD)

**修复建议与闭环**

1. 修改问题之后，可以在分析页面对应的泄漏对象标记已修改，并关注新版本的崩溃数据。
2. 对比修复前后的问题发生率，确认修复是否有效。

**故障模式库**

故障模式库中会收录常见的Native泄漏事件，针对不同的Native泄漏事件提供最佳实践和修复方案，并且还会提供案例库、收录Native泄漏问题案例和解决过程。开发者可以根据故障匹配到对应的案例，更方便高效的优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer是DevEco Studio的插件，通过该插件可查看应用故障数据，数据与APMS平台一致。

### Operation Analyzer平台入口

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，点击后选择应用，再点击资源泄漏即可查看该类故障数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/JCTpzFcyTteVvNRDGen1Yg/zh-cn_image_0000002807782808.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFD31BF7683CAF483E97BEDDDC411437D8902C5649A841287FE3672DB2B1C2B9)

### 问题分析

**Operation Analyzer平台问题查看**

开发者可自定义筛选条件筛选需要查看的问题，可点击功能列表下具体的问题进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/x-rUzBRMRbSsLupFR6GnMw/zh-cn_image_0000002835662809.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BEF75FDEC2CB974E8D4BD3FD89CC9EA5BF801A0F8D9548DD425AA9F55F6D633)

**Operation Analyzer平台问题详情**

平台的问题详情页同APMS平台功能相同，开发者可查看故障分析与修复建议排查问题。如果修复建议不能支撑解决问题，可进一步查看证据链、现场数据进行具体分析，符号表页签支持上传符号表，还原堆栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/pAPJjjrgQlS8XkDYwG_sgw/zh-cn_image_0000002835942811.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CE1528373823883D476026903B66D735ECDF7EB8F6AC9EC5E1F55F60865FB2D)

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/sacvL5M5Qj6od0njNAuzBw/zh-cn_image_0000002807502818.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=189EA0903CED1F816CBABD7D332D0FBCAF7028E593067128DBF1AE4B5544DC19)

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原，辅助分析问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/71Wi8_WkS96Qyo19TPmb1w/zh-cn_image_0000002807782810.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=991CA6030EDB72CDD531982D42D7ED1E7DFD8CEE3276E3EF5C26CC4C2B5F608D)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/GCAstPMSSoeTjC4g6Cz3Gg/zh-cn_image_0000002835662811.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AEBA452F96ED23BDD9F661CE472D35A662ECDAD93461727C841961D05EDB1D1)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/1iqVsMU_Rcq6JU44hvwc6w/zh-cn_image_0000002835942813.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A2020928E1FE39A43088B1FE2BCE407F0BD66BF71C6D1F89C510D075F5164CB)

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，点击故障处可跳转到对应源码中，可辅助开发者更高效的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/88FrMa8BQVyyWZLF_BfG4Q/zh-cn_image_0000002807502820.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1C325B2D5A881219FCF7E2FE3CFF20252CFEA738BF963B1CA7CE0D370185019)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/RD4A536XRDmEFfZG2nML8w/zh-cn_image_0000002807782812.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=57EE0E4AAA23FF9AEEE895B50A489C68A86FE14D8E810AB0F6E13FFDEA0DCF5E)

### 问题修复

Operation Analyzer平台会给出泄漏堆块、泄漏函数与修复建议，开发者可根据修复建议修复问题代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/vad2LzL8Toif8XG9zZTkvA/zh-cn_image_0000002835662813.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=12E8B5A9CCB0F9C5DF677D586A0AA518E71D82004CF45456E6E6F14444219F5C)
