---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-efficiently-handle-fd-leaks
title: 运维态高效处理FD资源泄漏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 运维态稳定性分析 > 资源泄漏类问题分析 > 运维态高效处理FD资源泄漏
category: best-practices
scraped_at: 2026-12-08T14:48:55+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:e8920819439f6909d924714525a143be71299cde41b38801881c86da5863990e
---

## 概述

FD（全称：File Descriptor，文件描述符）资源泄漏是一种比较常见的泄漏类型，也是应用稳定性优化的重要问题。本文档主要介绍在运维态下如何通过应用质量管理（APMS）平台（[业务介绍](../doccenter-monitoring/agc-help-apms-introduction-0000002236333914.md)）进行FD资源泄漏的监控、分析、定位与修复整套处理方法。

## 运维态FD资源泄漏分析流程

### 标准化排查流程

**整体流程图**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/9UH30zZtQbeNibit5Bq-SA/zh-cn_image_0000002800525346.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=946182E091B305FAB758F59CD0059926F1B7AD3B435F461CD0479376454D976F "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/bBIovjiTQEWbJWh1CflwDA/zh-cn_image_0000002800525348.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E865D938C60DEA93A281EC57062C03029FBCC107F98675CA4DF66362FD929E0 "单击放大")

**关键指标说明**

* 问题特征ID：故障模块的哈希值，同类故障模块会聚类到一起。
* 故障模块：发生泄漏的模块或组件，用于定位问题范围。
* 发生次数（占比）：泄漏问题发生的频率，帮助判断问题严重程度。
* 影响设备数（占比）：受影响的设备数量，评估问题影响面。
* 最大泄漏数：单次泄漏的最大句柄数。

**故障详情页面介绍**

通过点击查看按钮，进入到故障详情页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/QxZSgvdhSHOy3kpIORfNeQ/zh-cn_image_0000002800525356.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E5C5D37CA597691955EA641967ABA307898F1DBF966C99190C41936508ADE1E "单击放大")

故障详情页面可以通过证据链、现场数据、句柄栈信息进一步深入分析泄漏的原因。

**证据链**

证据链列表根据泄漏数量的大小排序，优先查看泄漏数量最大的句柄名称。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/fCAtzE6NQt6lRzGLKCUIyA/zh-cn_image_0000002829205171.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=014961AFB72453FDD4F3ABEF297A0DEC6409527712F92620AA39BB0BC6DFAAF4 "单击放大")

**现场数据**

现场数据展示了当前FD泄漏的Top10的句柄名称，可结合代码、日志分析对应的FD泄漏对象。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/XTpD7dx4Sy6vkbcpfDTBWQ/zh-cn_image_0000002800685300.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8DE745DA2CBE38C8E90965181A9FA5EAA5393ACEFE6AE651468592F60417A07 "单击放大")

**句柄栈信息**

句柄栈信息中可查看对应的堆栈信息，以及疑似泄漏点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/b92YJ1MZQiiNAiMB7BHEwg/zh-cn_image_0000002800685302.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=97B1D409A4430B19F0B61EB2FE1239074445CDCEBCF530395A34971B918897B8 "单击放大")

## APMS平台FD泄漏分析案例

### 灰度任务创建

应用灰度特性是一种运维态功能，用于精准采集故障日志。开发者在端侧集成应用灰度采集功能（可参考：[应用灰度采集介绍](../harmonyos-guides/hiretrieval-intro.md)）后，该应用可参与应用灰度活动。通过云端平台进行[灰度采集](../app/agc-help-apms-gray-scale-collect-0000002619401669.md)，可圈选部分设备开启故障日志精准采集，帮助开发者快速定位故障。

### APMS故障预警

在故障预警平台的告警规则页面新建FD泄漏告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件以及其他告警指标，其中FD泄漏对应的指标类型为FD\_LEAK。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/Gn38RYt0SLWdVfH2RYVD7g/zh-cn_image_0000002829085227.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=00D8A213D2D9AC47545D3B6607F27A5DF2DFDEC554C8FA32251262E2083F47B3 "单击放大")

创建告警之后，后台会开始收集数据。当达到设置的告警阈值后，会触发故障预警。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/1E93ZjeZRvyQjAieBXbw6Q/zh-cn_image_0000002800685308.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CA805A8C1973BEC3287C8F2ECDB07A626986519B4FB9CA5780C520F29710A6F "单击放大")

### 问题查看与聚类

**聚类规则说明**

FD资源泄漏聚类规则请参考[句柄泄漏聚类规则](../harmonyos-guides/resource-leak-guidelines.md#句柄泄漏聚类规则)。

**问题查看**

* **Top问题查看**

通过故障告警的指引，在故障分析页面筛选出FD\_LEAK的泄漏类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/Dt1JMxV5Rb-ZsxQLY1yAyg/zh-cn_image_0000002829085215.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1E75CEDFD5B5DB47EC3BE8EFFD4449A16F707C9DF84825B13AB19A8034893B7 "单击放大")

点击查看按钮，即可跳转到Top问题查看页签下的FD资源泄漏问题列表。

* **资源泄漏信息详情Top问题**

在左侧页面APMS菜单下的故障分析菜单中，在资源泄漏页签下选择泄漏类型为FD\_LEAK，点击查询按钮，过滤出此应用的FD资源泄漏问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/wG81OcTWSJmXDWNm5GZWag/zh-cn_image_0000002800685296.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC9639F648F94AFFBC4D859433601359F2C84118950DCD97F72991FEE541A74E "单击放大")

在资源泄漏信息详情中，可查看当前应用的FD资源泄漏情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/INstKxNyS_aS-qaop4pd4g/zh-cn_image_0000002800525354.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA717F9ED2C0272D306C40EB9B6FE80B834B8A37843006E7C3C44BE49B184DFA "单击放大")

### 根因定位与分析

过滤出FD资源泄漏故障列表后，点击查看按钮，进入到问题个例分析详情页，可查看当前故障的分析报告，包含故障发生时间、泄漏句柄、故障模块、版本信息以及修复建议等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/Xm3ULfS4RXWZuMwg7yi__A/zh-cn_image_0000002800685312.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=18C1A1576DEFD8DC48B8E87072010ABF316FA7DB601872B4DA97AAD0FF6B3CCD "单击放大")

**证据链分析**

证据链列表中按照泄漏数量倒序排序，将FD泄漏的句柄名称展示出来，开发者可根据泄漏数量较大的句柄名称，结合代码分析FD泄漏根因。同时提供了日志下载功能，便于进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/EdRtP1XsQ9CZAdFvxhakYA/zh-cn_image_0000002800525352.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=34E1CBA924E33EB84F6AADD32F8D148A0FAF21A2831AFB8D188C2702C775A30B "单击放大")

**现场数据分析**

现场数据页中，将展示Top10的泄漏句柄名称，开发者根据泄漏数量较大的句柄名称，并结合代码分析FD泄漏根因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/dK6Hw41DRjmBM7DKRxWyXg/zh-cn_image_0000002829085213.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=62EA074616E34C21AD8D7C2C853648E6BA8DCE49B97F0F0885FC7E2AD39FF31B "单击放大")

**句柄栈信息****分析**

句柄栈信息是发生FD泄漏故障并达到一定条件后，系统从堆栈中抓取的堆栈信息，存在一定的滞后性。开发者可参考堆栈中的疑似泄漏点，进行堆栈还原后，结合代码分析具体的FD泄漏根因，并进行修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/alTZJDDERt6en0XIJyZmgw/zh-cn_image_0000002800685310.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=69F40C6D5B9F27AD08BC3AC13856D6E7C059280FEF110DA22AFC02BA1D088D75 "单击放大")

**下钻分析**

下钻分析的核心逻辑是从一个汇总的指标或表象问题出发，将其拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据故障特征ID进行聚类并筛选Top应用版本，系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/7gk2xZA0QW-HQcIBBp6PDw/zh-cn_image_0000002829205175.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FFBD25D9FD55FF867F34F719CDB6D5D4B45D16B5E6047D33CA1E42BB00D7C38 "单击放大")

### 修复建议验证与闭环

**修复建议**

故障详情页面会提供修复建议，开发者可以通过给出的建议优化代码。

一般来说，开发者需要根据引用链尝试定位并断开应用侧的引用链路，释放对应的可疑泄漏对象。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/mx9kgJClQkmONOxrwszUPw/zh-cn_image_0000002829205167.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=A50587CDB20E4DCC60AC3033350B8ACBF8DAA43133F24648051B20C1E0C06123 "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/5gPHzrvQRgaFmYD4CNcXcw/zh-cn_image_0000002829085219.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=255DCB556216D092BB42E65A2FFD39384ACA3FE661CECB283D2850CEEA057DA5 "单击放大")

### 问题分析

**证据链****分析**

证据链列表中按照泄漏数量排序，将FD泄漏的句柄名称展示出来，开发者可根据泄漏数量较大的句柄名称，结合代码分析FD泄漏根因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/VSeNTOz-TEOKF-wULxdDfA/zh-cn_image_0000002800525360.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCB7DE5D7B825611D650FF64475DF4B3FBD6C70B18190B12422F28B4046034B2 "单击放大")

**现场数据****分析**

现场数据页面将展示Top10的泄漏句柄名称，开发者根据泄漏数量较大的句柄名称，并结合代码分析FD泄漏根因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/NOyak3FERKuNzkOGbFdwcA/zh-cn_image_0000002829085229.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDF63C8DF213D45C978E0327B029063D8D65B09F5E048498B723A1236AFB814A "单击放大")

**句柄栈****信息****分析**

句柄栈信息中将抓取的堆栈信息中疑似泄漏点进行展示，开发者进行堆栈还原后，结合代码分析具体的FD泄漏根因，并进行修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/b1bympVqTz-V0UIKClbH8Q/zh-cn_image_0000002800685298.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E7B3B36560862B1631335AFF5914E5E465E14A7B1E5FDB34F36FFA7C607F154 "单击放大")
