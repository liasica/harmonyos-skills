---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-efficiently-handle-fd-leaks
title: 运维态高效处理FD资源泄漏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 运维态稳定性分析 > 资源泄漏类问题分析 > 运维态高效处理FD资源泄漏
category: best-practices
scraped_at: 2026-12-01T17:27:14+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:cb552881f862197a50a78a35d61d03ec1e1d55865fb2451a0896fabd30a0b646
---

## 概述

FD（全称：File Descriptor，文件描述符）资源泄漏是一种比较常见的泄漏类型，也是应用稳定性优化的重要问题。本文档主要介绍在运维态下如何通过应用质量管理（APMS）平台（[业务介绍](../doccenter-monitoring/agc-help-apms-introduction-0000002236333914.md)）进行FD资源泄漏的监控、分析、定位与修复整套处理方法。

## 运维态FD资源泄漏分析流程

### 标准化排查流程

**整体流程图**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/88J3ZwlnRxOuV9VALiA0tg/zh-cn_image_0000002671650762.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AE5A85F7F0A3987EC9AAC199E5495F6EB41FE1B195A8E8DB591BFDD4A3E0387 "点击放大")

**排查步骤**

1. **故障预警配置：**在APMS平台配置FD泄漏监控告警规则，设置监控时段、频率和触发条件。
2. **问题发现与筛选：**通过故障预警或主动分析页面，筛选FD\_LEAK类型的泄漏问题。
3. **关键信息提取****：**分析故障模块、发生次数、影响设备数等关键信息，定位高优问题。
4. **根因定位****：**通过证据链、持有链分布和现场数据，深入分析泄漏原因。
5. **修复与验证：**根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

**资源泄漏监控信息详情**

故障分析表格会将相同根因类型的故障聚类并排序。表格会展示故障模块、发生次数（占比）、影响设备数（占比）等关键信息，开发者可以通过发生占比和故障模块结合业务实际情况找出高优的问题，并在问题状态和优先级这一栏做出标记，优先解决高优先级的问题。

如下图所示，页面入口：故障分析->资源泄漏->资源泄漏信息详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/DY9Ius0LTgWrVDoYjnH4xg/zh-cn_image_0000002701370585.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=174ADB20CD2E074769E759589AB384E354F69873165D227D6514B130DC7B1486 "点击放大")

**关键指标说明**

* 问题特征ID：故障模块的哈希值，同类故障模块会聚类到一起。
* 故障模块：发生泄漏的模块或组件，用于定位问题范围。
* 发生次数（占比）：泄漏问题发生的频率，帮助判断问题严重程度。
* 影响设备数（占比）：受影响的设备数量，评估问题影响面。
* 最大泄漏数：单次泄漏的最大句柄数。

**故障详情页面介绍**

通过点击查看按钮，进入到故障详情页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/w_yxQt1ZSUWVm7xkA_T2QA/zh-cn_image_0000002701250493.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F85211440D1145F9349DB021FD3B638B29FFE16F9654AF566C4FC26395AA872 "点击放大")

故障详情页面可以通过证据链、现场数据、句柄栈信息进一步深入分析泄漏的原因。

**证据链**

证据链列表根据泄漏数量的大小排序，优先查看泄漏数量最大的句柄名称。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/suTG8U2KR-6TSmZynQAT5Q/zh-cn_image_0000002671490912.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=11581EFD626ECE08E341830182AB23D516A39BEE1317FA77A08A279599244529 "点击放大")

**现场数据**

现场数据展示了当前FD泄漏的Top10的句柄名称，可结合代码、日志分析对应的FD泄漏对象。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/HiADPVFIQxuiZuN-FykJ1g/zh-cn_image_0000002671650764.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A9F3827E5D83FC50D53F24517F5FB72ADD24A6D96D4C19D66AAC800933297E7 "点击放大")

**句柄栈信息**

句柄栈信息中可查看对应的堆栈信息，以及疑似泄漏点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/ctWYeqqIRYygmxVJEk6FLw/zh-cn_image_0000002701370587.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=61012A7802D39FD8655259402C31D0B9DC13FAC16E93A60E7983F03FEFCC3B0E "点击放大")

## APMS平台FD泄漏分析案例

### 灰度任务创建

应用灰度特性是一种运维态功能，用于精准采集故障日志。开发者在端侧集成应用灰度采集功能（可参考：[应用灰度采集介绍](../harmonyos-guides/hiretrieval-intro.md)）后，该应用可参与应用灰度活动。通过云端平台进行[灰度采集](../app/agc-help-apms-gray-scale-collect-0000002619401669.md)，可圈选部分设备开启故障日志精准采集，帮助开发者快速定位故障。

### APMS故障预警

在故障预警平台的告警规则页面新建FD泄漏告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件以及其他告警指标，其中FD泄漏对应的指标类型为FD\_LEAK。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/hd6e59g6RHmwc1Qc0WOMYg/zh-cn_image_0000002701250495.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F77E3B9FAC51C46E121A344EBAB609120FD5B7DF3F3DB7B2FBBCC6678C74CED "点击放大")

创建告警之后，后台会开始收集数据。当达到设置的告警阈值后，会触发故障预警。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/5CbOjSUaSV6_KLUpjmvIAg/zh-cn_image_0000002671490914.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7B7EC7FAC69639F7A8CFD325BF3DB2ED9233EEF6F7A7479CE78714BB69D5964 "点击放大")

### 问题查看与聚类

**聚类规则说明**

FD资源泄漏聚类规则请参考[句柄泄漏聚类规则](../harmonyos-guides/resource-leak-guidelines.md#句柄泄漏聚类规则)。

**问题查看**

* **Top问题查看**

通过故障告警的指引，在故障分析页面筛选出FD\_LEAK的泄漏类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/ZadXHjZmTyqeSW7E9ek23w/zh-cn_image_0000002671650774.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=2929ACAF9AAC04B89AB923D789DEF21F63368C10696F3CA921F178F1AD838467 "点击放大")

点击查看按钮，即可跳转到Top问题查看页签下的FD资源泄漏问题列表。

* **资源泄漏信息详情Top问题**

在左侧页面APMS菜单下的故障分析菜单中，在资源泄漏页签下选择泄漏类型为FD\_LEAK，点击查询按钮，过滤出此应用的FD资源泄漏问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/C_bllC6xRy-PLqntE1v-8Q/zh-cn_image_0000002701370625.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A31CD53DC4ABB00D57886669A0AF65629DAAB82886AD2C53884D454D828881B "点击放大")

在资源泄漏信息详情中，可查看当前应用的FD资源泄漏情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/V951fN6RRYWfLVhdkqbssg/zh-cn_image_0000002701250559.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=351A91881480F7E70C0609DB3D03E598F0B2F25E18AA850E9994D1FF290518E3 "点击放大")

### 根因定位与分析

过滤出FD资源泄漏故障列表后，点击查看按钮，进入到问题个例分析详情页，可查看当前故障的分析报告，包含故障发生时间、泄漏句柄、故障模块、版本信息以及修复建议等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/HiXcZepNSEObk5L2SJIKyA/zh-cn_image_0000002671490976.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=103EF192B561F705D963E8FC1AED2C406E0DEE821845D040E4E9BE4B8419DF86 "点击放大")

**证据链分析**

证据链列表中按照泄漏数量倒序排序，将FD泄漏的句柄名称展示出来，开发者可根据泄漏数量较大的句柄名称，结合代码分析FD泄漏根因。同时提供了日志下载功能，便于进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/zGMPZt_ARHChkObXPMn2qg/zh-cn_image_0000002671650846.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=B26E3590CBCA3D903ED1B3E51A27DA321D1D4FF9A25DAE5322226DFE1AC8E651 "点击放大")

**现场数据分析**

现场数据页中，将展示Top10的泄漏句柄名称，开发者根据泄漏数量较大的句柄名称，并结合代码分析FD泄漏根因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/5cPNGvIsTHeCx2HNZ0yIUw/zh-cn_image_0000002701370681.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=5616F329F4E5AFF42F3142B30BEF900AA7A388BB1C4E91DE40CD11A3E695C743 "点击放大")

**句柄栈信息****分析**

句柄栈信息是发生FD泄漏故障并达到一定条件后，系统从堆栈中抓取的堆栈信息，存在一定的滞后性。开发者可参考堆栈中的疑似泄漏点，进行堆栈还原后，结合代码分析具体的FD泄漏根因，并进行修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/VyBn2L5vTPqcQa8lwtGemw/zh-cn_image_0000002701250593.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F51A21D8891DE0437B3344548B39012BD5910CCE474971BC63E50224890B35D "点击放大")

**下钻分析**

下钻分析的核心逻辑是从一个汇总的指标或表象问题出发，将其拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据故障特征ID进行聚类并筛选Top应用版本，系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/RIG-AM4ER0ONdPOxr-BUkA/zh-cn_image_0000002671491006.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED5BFA4F839CCD5008566B55B90AD5DE66261094B346E00313E7A869B08C4845 "点击放大")

### 修复建议验证与闭环

**修复建议**

故障详情页面会提供修复建议，开发者可以通过给出的建议优化代码。

一般来说，开发者需要根据引用链尝试定位并断开应用侧的引用链路，释放对应的可疑泄漏对象。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/nxTMd4D2SsSYZf8Qr9YUdg/zh-cn_image_0000002671650858.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB4CFA4BC490A5C1E19FD4B5BE096E2C048C5DAEDBC6B81D3762B584AA4CC0F2 "点击放大")

**问题修复与闭环**

* **问题修改**

开发者根据修改建议，在工程中释放FD泄漏对象。

* **问题标记**

优化之后，可以在分析页面对对应的FD泄漏对象标记。

* **应用发布**

应用发布之后，更新平台告警规则，并持续关注新版本的FD资源泄漏数据。对比修复前后的问题发生率，确认修复是否有效。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件，通过该插件查看到应用对应的故障数据，数据和APMS平台上一致，开发者使用该插件以相同的方式分析运维态的泄漏问题。

### Operation Analyzer平台入口

打开DevEco Studio后，在Tool Windows栏的Operation Analyzer进入平台，点击后根据包名选择应用，再点击资源泄漏（Resource Leak）即可查看该类故障相关数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/NUK7B7G-QPGorJb7ANP7MQ/zh-cn_image_0000002701370683.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=336F9E9494D9EFB5F1C14DB5BE8544B8DD90AB518F5034D463F950A7E68E8FA9 "点击放大")

### 问题分析

**证据链****分析**

证据链列表中按照泄漏数量排序，将FD泄漏的句柄名称展示出来，开发者可根据泄漏数量较大的句柄名称，结合代码分析FD泄漏根因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/mtp5A_s5RG67BsGUMitnFA/zh-cn_image_0000002701250595.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=A876DD3B2246FDAA19B75CE968C84576CA3BB538CA617794651C6C48F8A7EEC1 "点击放大")

**现场数据****分析**

现场数据页面将展示Top10的泄漏句柄名称，开发者根据泄漏数量较大的句柄名称，并结合代码分析FD泄漏根因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/7FudRk12S0yTgswpl11Hww/zh-cn_image_0000002671491008.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4ECF33E5FC307E207EA1DD6FEDBCCDF1D7AD4EA8CC3D7E8324A927315C3251D "点击放大")

**句柄栈****信息****分析**

句柄栈信息中将抓取的堆栈信息中疑似泄漏点进行展示，开发者进行堆栈还原后，结合代码分析具体的FD泄漏根因，并进行修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/8kFhpvn7RfCwIPyoUnEBEw/zh-cn_image_0000002671650860.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=A47DACA24067A6EA60CB85CABD641034A922ADB666238473EB1933FC84E0A3E9 "点击放大")
