---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-native-leak-in-operation
title: 运维态高效处理Native泄漏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 运维态稳定性分析 > 资源泄漏类问题分析 > 运维态高效处理Native泄漏
category: best-practices
scraped_at: 2026-12-08T14:48:54+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:ffa736baef7cea014f99c8ed4dbfbaa2490955c9f60176d35dc7c8cc44de96de
---

## 概述

Native泄漏是一种常见的泄漏类型。本文档主要介绍在运维态下如何利用应用质量管理（APMS）平台（[业务介绍](../doccenter-monitoring/agc-help-apms-introduction-0000002236333914.md)）完成Native泄漏的监控、分析、定位及修复全流程。

## 运维态Native泄漏分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/H9JKP0dnQXGbyHwykookUQ/zh-cn_image_0000002800686030.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=84259691A31B8EBDB54C64943CC15603EFBD224F92436C655E7A9D64148EC711 "单击放大")

**排查步骤**

1. APMS故障预警配置：在APMS平台配置Native泄漏监控告警规则，设置监控时段、频率和触发条件。
2. 问题查看与聚类：通过故障预警或主动分析页面，筛选PSS\_MEMORY（Proportional Set Size内存）和RSS\_LEAK（Resident Set Size泄漏）类型的泄漏问题，查看Native泄漏趋势与TOP问题列表。
3. 根因定位与分析：分析故障模块、发生次数、影响设备数等关键信息，定位高优先级问题。查看问题详情，通过证据链、分配栈信息和符号表还原堆栈，深入分析泄漏原因。
4. 修复与验证闭环：根据修复建议优化代码，并验证修复效果，形成闭环。

具体排查操作步骤可参考：[APMS平台Native泄漏分析案例](bpta-native-leak-in-operation.md#section14745785205)。

### 指标监控与关键信息提取

**Native泄漏监控信息详情**

在故障分析页面中，APMS基于堆栈关键行对同类异常进行精准汇聚，将具有相同泄漏根因和主泄漏方法的异常报告自动聚合成同一类问题，并按照发生占比排序。开发者可查看应用的TOP问题列表，结合业务对问题进行描述，标记优先级与问题状态，优先处理未修复的高优先级问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/YFl4KWT3Q-qQZ1VeDi2Zqw/zh-cn_image_0000002800686036.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=49647CCF6B1B75A5223C8D111C919C3A4675B29C20649A867FF58466DCF7313E "单击放大")

**关键指标说明**

* 故障模块：发生泄漏的模块或组件，用于定位问题范围。
* 发生次数（占比）：泄漏问题发生的频率，帮助判断问题严重程度。
* 影响设备数（占比）：受影响的设备数量，评估问题影响面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/mKFDODWgRXOF8iLIFMo4Dg/zh-cn_image_0000002800686026.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BA14A553B42F1C328C2AA930B5CC139D520D06CCB86E99AE93DE382FFCE32E3 "单击放大")

**故障详情页关键信息提取**

故障详情页面可以通过证据链和堆栈信息进一步分析泄漏的原因。

* 证据链

  根据泄漏堆块的分配内存大小区分主次泄漏堆块。基于上述分析，平台将展示主次可疑泄漏方法详情以及对应的修复建议。排查优先从主泄漏堆块切入，核查主泄漏方法是否存在异常。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/1QgunSEXSsqcQtkG3XEBRg/zh-cn_image_0000002800686038.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=500FB38DEEC0C416ABB1FF90EFBEEC89084439486F781DC374B4D34B8A6FCC56 "单击放大")
* 分配栈信息

  展示当前选中的泄漏堆块和泄漏方法对应的堆栈信息。通过堆栈分配详情、堆栈树分配和火焰树三种不同的形式展现，以便开发者更直观便捷地查看分配栈信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/nb4S4kg0T9m7nN0uWl5NQg/zh-cn_image_0000002829085949.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC70D3C2C95E2E85675B224C0A69D18E54A6FAE71D9EEECB41FD9C8846FFDF6D "单击放大")

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/E9iBpmOUQ2SLKkF-xoQw5g/zh-cn_image_0000002829085957.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D853A7BAB890DFC22FEB6A4B85160367692D151EF31BEF62A29705A63431C5A "单击放大")

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/gWpUKHc3QjOK-rOST8AU7A/zh-cn_image_0000002800686028.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=A426AA76E25B875809255CC1BEE221D76C118C1E79D257C29B27931861F97C9D "单击放大")
* 还原堆栈（符号表上传）

  通过上传SourceMap或.so符号表文件（JS/Web场景上传SourceMap，Native场景上传.so符号表文件），可将混淆后的堆栈地址还原为可读的代码行号与函数名。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/iCxyAvl9QJKjRT_HEypKNQ/zh-cn_image_0000002800526096.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6DAF717C461F1D64D9BA63CE7E6FE4A6FF229FE2558C3085A40A9134DF5EDAE "单击放大")

## APMS平台Native泄漏分析案例

### 灰度任务创建

应用灰度特性是一种运维态功能，用于精准采集故障日志。开发者在端侧集成[应用灰度采集介绍](../harmonyos-guides/hiretrieval-intro.md)功能后，该应用可参与应用灰度活动。通过云端平台进行[灰度采集](../app/agc-help-apms-gray-scale-collect-0000002619401669.md)，可圈选部分设备开启故障日志精准采集，帮助开发者快速定位故障。

### APMS故障预警

可以在故障预警平台的告警规则页面，新建告警任务。结合实际业务场景，选择合适的监控时段、监控频率、告警触发条件及其他告警指标，其中Native泄漏对应的指标类型为MEMORY\_LEAK。

建议配置以下告警规则：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/fkItwviSSSCP2grGQ9skrQ/zh-cn_image_0000002829205903.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E30357D651BA566D4C85126F86D9BE96AAEEAA398E270D9C135AD61F17AE4FE "单击放大")

配置告警规则后，当应用触发Native泄漏事件，设备会上报故障信息。系统开始收集后台数据，满足告警触发条件后，系统将发出预警。可参照下图步骤查看故障告警：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/sdNUkDquTmeejWA60IE1AA/zh-cn_image_0000002829085975.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCAFCCF064F4416BAC48911073EC4FD0C300E8CD350F32060CD93A35F77BA40C "单击放大")

收到预警后，可点击“查看”进入故障指标页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/crM38EpcSK2yqoV2XC89Zg/zh-cn_image_0000002829205891.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EC16DF24DBEBEEF977A94060CFD0B77895648EBA2A34116BDB475D9EC308FAB "单击放大")

故障指标页面包含趋势分析、维度分布和TOP问题列表。开发者可以在界面设置不同的筛选条件对Native泄漏问题进行个性化分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/lSihKGxTRd2RacOh9jA-zw/zh-cn_image_0000002829205909.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=E082CEF3F48DC17E1B488DB76E205AB6B839193019D66F79EB2C7EB0686A5E9E "单击放大")

点击TOP问题列表中的查看，可以进入问题详情页查看问题详情，进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/6qh7t_ZGTw2BdFHKmMzBBw/zh-cn_image_0000002829085961.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=9060547053BA2DF5EE8FC808524DDC07B6ED27585053EAA88E83FE93514B800A "单击放大")

开发者也可直接点击故障分析页面，通过条件筛选查看具体的TOP问题列表，点击查询按钮进入问题详情页进行进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/5VTnGP6cSt2S4kExSy3NrA/zh-cn_image_0000002829205917.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E82EE3988838D591B4B06CA9B1202879AB3589E9BB8427B94CC096B3A90B0D7 "单击放大")

### 问题查看与聚类

**聚类规则说明**

平台根据以下规则进行问题聚类：

* 相同特征ID：将具有相同特征ID的问题聚合在一起。

**TOP根因聚类**

在问题列表中，每个问题都是同一类问题的汇总。APMS基于堆栈关键行进行准确的同类异常汇聚，将具有相同或相似泄漏堆栈的异常报告自动聚合成一个问题。开发者可点击“查看”进入问题详情页查看详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/iGTxuLH6S_y1t_oaEkdUWQ/zh-cn_image_0000002800686034.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=84D78108B75D227DA59CC424F65E4DCE1E2CA53385FFA4B381FCB7AD155BAAAE "单击放大")

### 根因定位与分析

**基础信息定位**

点击问题列表中的某个问题进入详情页后，APMS将提供以下核心分析信息，帮助开发者高效定位根因。

问题概要：展示问题的核心身份信息，包括故障类型、故障模块，帮助开发者快速判断崩溃的基本属性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/SpRFsdjhT1GoKW1VEI9szg/zh-cn_image_0000002800526094.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C3CFF5CBE92DE5D7A7B1BACFA4018F2E09B20C43BCB9E7AE4A5825A9EBD900D "单击放大")

聚类数据：基于堆栈关键行和过滤筛选跳转至聚类同类故障，帮助开发者评估问题的影响范围与严重程度。

分析报告：提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、ROM版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。此处demo展示的故障模块是leak\_thread。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/caXuxF8fQu6WFVlOoI4x8g/zh-cn_image_0000002829205905.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BE316965B0FBB4C5986008EDC96602A857E630A270CA183197098C5C3358439 "单击放大")

**证据链分析**

证据链展示主泄漏和次泄漏具体方法位置。开发者可根据平台解析出的泄漏堆栈和故障原因，参照优化建议定位问题代码，完成修复与验证。

根据故障详情分析，可以看出规格为4096B的堆块为核心泄漏堆块，libanon.so为核心泄漏库，leak \_thread为核心泄漏方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/XDoJKWpISnGzVdmEljU2rA/zh-cn_image_0000002829205921.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=D69C1E474C70102C3AFF2675A42C1D61E151D0FFDD5C7F7DF3AC325CDEDFD245 "单击放大")

堆栈信息分析：三种形式（堆栈分配详情、堆栈树分配和火焰树）用于查看方法调用关系和疑似泄漏故障点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/OKb7O4o9SC6ysGgffnyfvg/zh-cn_image_0000002800686042.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF626452FAA75C37E2237D9BA98AA2D9AA5FCB22544FB1218A8A106373FB19AC "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/-1SnAPfvRqiLgvVyad6_lQ/zh-cn_image_0000002829205915.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F7B9275C7BABAA20D754D35AA02FEAA763918B5968A8310C88D64153B10B692 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/A8W1va-NTMi8wFdNvMZXVA/zh-cn_image_0000002800526098.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA098A406481A6348A5D2D03A21E98E9AB2F542559D583430BD7E5D3C1B1C9B7 "单击放大")

**下钻分析**

下钻分析的核心逻辑是从一个汇总的指标或表象问题出发，将其拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据故障特征ID进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/galiu8wJQc2zbervrBh6rw/zh-cn_image_0000002800526110.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFBDBC9A06E8BD8A443480B650092110CB57AD2C09A659755C9D9C86A3877911 "单击放大")

### 修复与验证闭环

**修复建议**

故障详情页面会提供修复建议，开发者可根据建议优化代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/TEgYU8MURNew8VVhZtbOZg/zh-cn_image_0000002829205899.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9CAFA550AEC4B4642EBB97348FF4699C18A808F89E534E131A7AA329F80B90C "单击放大")

**修复建议与闭环**

1. 修改问题之后，可以在分析页面对应的泄漏对象标记已修复，并关注新版本的崩溃数据。
2. 对比修复前后的问题发生率，确认修复是否有效。

**故障模式库**

故障模式库中会收录常见的Native泄漏事件，针对不同的Native泄漏事件提供最佳实践和修复方案，并且提供案例库，收录Native泄漏问题案例和解决过程。开发者可以根据故障匹配到对应的案例，更方便高效的优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer是DevEco Studio的插件，通过该插件可查看应用故障数据，数据与APMS平台一致。

### Operation Analyzer平台入口

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，点击后选择应用，再点击资源泄漏即可查看该类故障数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/e9HhIJXwQ4W069XN-Esw3A/zh-cn_image_0000002800526106.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D8AD350074DED8ED3D265A0DDEA01B0A4F59B1D41DC7F47284A6376FFE3CCEF "单击放大")

### 问题分析

**Operation Analyzer平台问题查看**

开发者可自定义筛选条件筛选需要查看的问题，可点击功能列表下具体的问题进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/PKBET312TZGeUj4RQSeobw/zh-cn_image_0000002829205911.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B3ADA2B7A75E7E61B408494F5C128220A1153E55BF5F6DA15A0FA2023330BAF "单击放大")

**Operation Analyzer平台问题详情**

平台的问题详情页同APMS平台功能相同，开发者可查看故障分析与修复建议排查问题。如果修复建议不能支撑解决问题，可进一步查看证据链、现场数据进行具体分析，符号表页签支持上传符号表，还原堆栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/TpEoxBZFROazpGPcMbM-CQ/zh-cn_image_0000002829085943.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A1EB737FA078AD24A1F3CD3A4B3387F3ED0B31C6C632A2DD816E142127A4588 "单击放大")

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/Bsp-bWgXQr22XBUEiKKk3A/zh-cn_image_0000002829085963.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EDE68273600949963C99E31036BB00F8458DF6185BAA35B4624AB7E1FD4CF6B "单击放大")

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原，辅助分析问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/riZnyZ3ES1eHncrVeXCWhg/zh-cn_image_0000002829205913.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D0AAAF9FC06E1032CF6BDA9403111B2D5C39ACA46F72EB3F42C9FAF0DD967D1 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/SktGIcfFQTys2xTTYohr6Q/zh-cn_image_0000002800526078.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDA4F8275ACE99C0A4538BFC3CDE4BCE084307000774259FDF5FBE2575EE6F5A "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/9KYgtQYYRxiWiTF5rWA2iA/zh-cn_image_0000002829205895.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C90E51A2A1F9123686C40E4365BE30444CBABE82DF8EE0CAFDDB79F23596E54 "单击放大")

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，点击故障处可跳转到对应源码中，可辅助开发者更高效的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/O-GEQNCyQbyHqg4EI7CGjg/zh-cn_image_0000002800526100.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCE52B974B47BFB86486A02D573F3137EFAE119B43D355441F03E992D9D35F4F "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/Di65IcVKTC6dZSN57MNGKQ/zh-cn_image_0000002800526104.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2A3CD4EDA94CC9E8E2383ACDFB589376C4CB1C741005BB2B328634D65F5F44A "单击放大")

### 问题修复

Operation Analyzer平台会给出泄漏堆块、泄漏函数与修复建议，开发者可根据修复建议修复问题代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/-L2ug0asRhWaHyTSVAWa9g/zh-cn_image_0000002829085945.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8B8461003E199C1AE71F5DEC35E366AD6592518C5DA5F273A7FDE23B0BC3200 "单击放大")
