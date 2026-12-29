---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-arkts-leak-in-operation
title: 运维态高效处理ArkTS泄漏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 运维态稳定性分析 > 资源泄漏类问题分析 > 运维态高效处理ArkTS泄漏
category: best-practices
scraped_at: 2026-12-29T10:56:59+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:bd34626b8864f66cabb509ac175d0696e610a5438fe3dcdbae12e8e9e348e1e7
---

**说明** 

本文章依赖的应用质量管理服务（APMS）仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 概述

ArkTS泄漏是应用性能优化的重要问题，本文介绍在运维态下如何通过应用质量管理（APMS）平台（[业务介绍](../doccenter-monitoring/agc-help-apms-introduction-0000002236333914.md)）进行ArkTS泄漏事件的标准化排查、分析、定位和修复闭环流程。

## 运维态ArkTS内存泄漏分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/xNaaf7T6SmmmZjiy4mUeHA/en-us_image_0000003600201870.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=B819D0915C8C83F2FE27B0CB69A6B2AC07B24119C61C89BF46834E228A1E8A0D)

**排查步骤**

1. 故障预警配置：在APMS平台配置ArkTS泄漏监控告警规则，设置监控时段、频率和触发条件。
2. 问题发现与筛选：通过故障预警或主动分析页面，筛选JS\_LEAK类型的泄漏问题。
3. 关键信息提取：分析故障模块、发生次数、影响设备数等关键信息，定位高优先级问题。
4. 根因定位：通过证据链、持有链分布和现场数据，深入分析泄漏原因。
5. 修复与验证：根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

**资源泄漏监控信息详情**

故障分析表格会将相同根因类型的故障聚类并排序。表格会展示故障模块、发生次数（占比）、影响设备数（占比）等关键信息，开发者可以通过发生占比和故障模块结合业务实际情况找出高优先级的问题，并在问题状态和优先级这一栏做出标记，解决高优先级的问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/78hd9UjLQyOy4AZiPPoPzg/en-us_image_0000003600082382.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=11A6D76BF77AF6CD061951F75F2C512E5E8B9D4393A998560CDF6B9D2BA3E506)

关键指标说明如下：

* 问题特征ID：按照故障模块取的哈希值。
* 故障模块：发生泄漏的模块或组件，用于定位问题范围。
* 发生次数（占比）：泄漏问题发生的频率，帮助判断问题严重程度。
* 影响设备数（占比）：受影响的设备数量，评估问题影响面。
* 最大泄漏数：单次泄漏的最大对象数量。
* Retained Size：表示当垃圾回收该对象时，能释放的总内存大小（包括对象自身及其所有可达引用的对象）。

**故障详情页面介绍**

故障详情页面可以通过证据链和现场数据进一步深入分析泄漏的原因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/Q5G25U33RUSTK2vSRCOTgQ/en-us_image_0000003600142329.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=4830078A3C7F9620B59C693828A8AD67218A8EB2BA1F1461A50FEB4D1A92C3D4)

**证据链**

证据链表格根据泄漏类型的大小，可以查看主泄漏对象和次泄漏对象，以及对象泄漏大小的占比。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/deQZDAA0Q_Ks-1rRGBP6FA/en-us_image_0000003600201871.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=0096910445ADF465254DC885217DCA30A7740F953F25F583F4B36483C545AC3C)

**持有链分布**

通过持有链可以查看各泄漏对象及其持有情况。一般来说应该从根节点入手，分析是否可以释放掉持有的子对象。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/UuO-5nn5TIiDesJoF-bZ5A/en-us_image_0000003600082383.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBABDA6FBD66A5078083E00AE2DC25E15D87CCF473F1C8D39659014D2E295993)

**现场数据分析**

现场数据是堆快照中TOP10的相同最短引用链的聚合情况。开发者可以通过现场快照分析最短引用链，也可以下载日志，结合日志进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/qu0wHJYZSJe-nweL13tOKg/en-us_image_0000003600142330.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=926594D0257CE5877B9F7CF4804596BCD1F3C5572FDC731310BFDACC1F850BD1)

关键指标说明：

* Shortest Path To GCRoot：表示从垃圾回收根节点（GC Root）到目标对象的最短引用链。这条路径显示了对象为何无法被回收的最直接的引用关系，是定位内存泄漏的关键信息。
* Count：引用链数量。
* Shallow Size：表示该对象的实际大小，不包含其引用对象的大小。
* Shallow Size Ratio（%）：Shallow Size百分占比。
* Retained Size：表示Shallow Size的总大小加上因为此类对象而驻留（因此类对象引用而无法释放）的其他对象的总大小。
* Retained Size Ratio（%）：Retained Size百分占比。

## APMS平台ArkTS泄漏分析案例

### 灰度任务创建

应用灰度特性是一种运维态功能，用于精准采集故障日志。开发者在端侧集成[应用灰度采集](../doccenter-capabilities/hiretrieval.md)功能后，该应用可参与应用灰度活动。通过云端平台进行[灰度采集](../app/agc-help-apms-gray-scale-collect-0000002619401669.md)，可圈选部分设备开启故障日志精准采集，帮助开发者快速定位故障。

### APMS故障预警

可以在故障预警平台的告警规则页面新建告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件以及其他告警指标，其中ArkTS泄漏对应的指标类型为MEMORY\_LEAK。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/FE6XmuMiRvOuuV-ZN77d5g/en-us_image_0000003600201872.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=7754C2BCB80C3C96B75207936970C1D82F8BFDA81D9A43A95A3C68CD5F91F640)

创建告警之后，后台会开始收集数据。当泄漏达到告警阈值后，会触发故障预警。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/v7w1doj2RzGOmjKfZCA00Q/en-us_image_0000003600082384.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=78ED49C9F28CB4D1FB71D80030B5F7E589EB67B65823D6F085CD1CD370873B69)

通过操作查看选项可以跳转到故障指标页面查看故障详情。也可以在故障分析页面通过泄漏类型、应用版本等相关信息筛选出对应的泄漏信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/KOI92mg3R1yFKV1slNwAzg/en-us_image_0000003600142331.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BDB8C7EEAB102AF9F247ECB03B114EAA84C404DBB8CDA9799CD504B90370BF4)

### 问题查看与聚类

**聚类规则说明**

聚类规则主要分为三种：名称聚类、引用链聚类和属性聚类。不同类型的对象需要使用不同的聚类方法。具体的聚类规则可以参考[JS泄漏聚类规则](../harmonyos-guides/resource-leak-guidelines.md#js泄漏聚类规则)。

**问题查看**

* TOP问题查看

  1.通过故障预警的指引，在故障分析页面筛选出JS\_LEAK的泄漏类型。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/mPYQdLqgS66ioGhzZzG5Sw/en-us_image_0000003600201873.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=950FA16D7DFCACCDADE5729A4C017250EA8FB9F4590138216811E84D44FB941A)

  2.开发者需要关注页面的故障模块、发生次数和最大泄漏数量。如果泄漏对象是开发者自定义对象，可以通过故障模块，确认自定义对象的位置，进一步缩小排查范围。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/bsQcGig8RpKP4bwDCxzw4w/en-us_image_0000003600082385.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E8238169D4C2413F992D20D6ECC42B3637E4B7FB689C9FBC01EBCE3149E0F3D)

  3.开发者可在问题状态、优先级、问题备注内填写信息，结合故障模块、异常发生占比与实际业务场景，筛选高优先级问题并完成标注。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/veUu4iydTOiftBO7W9coPQ/en-us_image_0000003600142332.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=7803AFE68BC5434B1C10EEAF361FD5AD7F8EC32F944BBD9C4BA2567B1CC75D46)

  4.点击操作列的查看按钮，即可查看泄漏对象完整故障详情，进一步确认泄漏对象。
* TOP ArkTS泄漏对象聚合

  平台会根据ArkTS泄漏对象的类型做聚合，开发者通过这个页签，可以查看泄漏对象的对象信息、对象总次数、出现快照数、最大Retained Size和平均Retained Size等数据。

  当泄漏的对象为开发者自定义对象时，对象信息会显示出对应的对象名称，开发者可以通过名称找到业务代码中泄漏的对象，并优化相关代码。点击查看按钮可以查看当前泄漏对象故障详情，进一步确认泄漏对象。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/_NcwDb3pQ1CXC0IWSC5SJA/en-us_image_0000003600201874.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=201974C1378035DF0714E94204B225894056744E45FECBFC817416EB9308087E)

### 根因定位与分析

通过TOP问题页签的查看操作或者点击ArkTS泄漏对象聚合页签查看个例按钮，可以跳转到泄漏故障详情页面。故障详情页面提供了证据链和现场数据等信息，帮助开发者定位到问题根因。

**证据链分析**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/k3NZW5eQQbCTi5-GhrnrSQ/en-us_image_0000003600082386.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=78BA85008FFB5CAB7C7A481B4076982DEA139BD10641064154B2DC50D19A8D26)

* 主泄漏对象：泄漏问题中Retained Size占比最大的对象，主泄漏对象展示了泄漏对象的名称、Retained Size的大小、占总Retained Size的百分比以及存在实例个数。
* 次泄漏对象：泄漏问题中除了Retained Size占比最大之外的其他对象。
* 持有链分布 **：** 从GC Root到对象的引用路径，显示哪些对象持有该对象的引用。
* 持有链分布详情：泄漏对象的持有链详细信息。包含对象名称、数量、对象的实际大小、以及引用链关联的对象。

**现场数据分析**

以下是堆快照中TOP10的相同最短引用链的聚合情况，如果证据链中的泄漏信息不足以支持定位，可以查看最短引用链进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/7WLuR6wqQH6oim4zGSNdUA/en-us_image_0000003600142333.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E9E4A5D4E0D436D46FE15B7C79A41597E0312178BF20BA00C4AB7267EA18C70)

**下钻分析**

下钻分析是指从宏观汇总数据，逐层点进来看更细的明细数据，用来定位问题、找到原因。平台会根据当前问题的故障特征ID，进行筛选，并展示应用版本TOP5、系统版本TOP5、设备型号TOP5这三个维度的信息，帮助开发者进一步缩小版本排查范围。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/uO3tDXTiTGCTmLz1REk-YQ/en-us_image_0000003600201875.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE1BB268D395179D1978A3D7EAEBACD6C1DFB409A3468FBCC61249D81F67FDFE)

### 修复建议验证与闭环

**修复建议**

故障详情页面会提供修复建议，开发者可以通过给出的建议优化代码。

一般来说，开发者需要根据引用链尝试定位并断开应用侧的引用链路，释放对应的可疑泄漏对象。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/e41ch_oGRD6BywKpdtSEFg/en-us_image_0000003600082387.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7166A00EECEA1B31A396F1D705C59C1722E5D53DBB4E788B9BACED3B2D93123)

如需修改global handle，请参考[开发态快速定位ArkTS泄漏](bpta-arkts-leak-in-develop.md)。

**修复建议与闭环**

* **问题修改**

  开发者根据修改建议，在工程中优化掉主要的泄漏对象。
* **问题标记**

  优化之后，可以在分析页面对对应的泄漏对象标记。
* **应用发布**

  应用发布之后，更新平台告警规则，并持续关注新版本的崩溃数据。对比修复前后的问题发生率，确认修复是否有效。

**故障模式库**

故障模式库中会收录常见的ArkTS泄漏事件，针对不同的ArkTS泄漏事件提供最佳实践和修复方案，并且还会提供案例库、收录ArkTS泄漏问题案例和解决过程。开发者可以根据故障匹配到对应的案例，更方便高效的优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致，开发者在DevEco Studio上也可以使用相同的方式分析运维态的泄漏问题。

### Operation Analyzer平台入口

打开DevEco Studio后，在Tool Windows栏的Operation Analyzer进入平台，点击后根据包名选择应用，再点击资源泄漏（Resource Leak）即可查看该类故障相关数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/MIbxRfb5R6Wi_5yIXeKJew/en-us_image_0000003600142334.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=819DD80BC675C6C1E8FA245269AA64162A0DD229A1A335D52672969E5CE34167)

### 问题分析

**分析证据链**

数据和流程同[根因定位与分析](bpta-arkts-leak-in-operation.md#根因定位与分析)流程一致，开发者可查看故障分析与修复建议以排查问题，具体操作步骤如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/p-2rZsY1TfuV9ZZVqoYuNg/en-us_image_0000003600201876.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=400DFFC5C9452EA32EECA4B6CBAC9DA1CA6670D5ABAD43F29EF0A7A6A34D7255)

**分析现场数据**

数据和流程同[根因定位与分析](bpta-arkts-leak-in-operation.md#根因定位与分析)流程一致，具体操作步骤如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/LU5We2eyTKOHGmCdJx32wQ/en-us_image_0000003600082388.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=28641874F4070DA8D9B739B47B885D47375C3ACAD2568B88AA637116BDE58A40)
