---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-handling-thread-leaks
title: 运维态高效处理线程泄漏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 运维态稳定性分析 > 资源泄漏类问题分析 > 运维态高效处理线程泄漏
category: best-practices
scraped_at: 2026-12-08T14:48:55+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:8975e8b39002bd29f4978a11994bcae2ca23d67e77110d4ac654f350a5186431
---

## 概述

线程泄漏是指程序在运行过程中，动态创建了线程，但没能正确释放或终止这些线程，导致线程数量持续增长。每个线程会占用一个线程栈，线程泄漏会导致内存泄漏。如果线程持续占用CPU，还会使CPU资源耗尽，最终导致应用前台闪退或系统查杀后台应用。本文主要介绍在运维态下如何通过应用质量管理（APMS）平台（[业务介绍](../doccenter-monitoring/agc-help-apms-introduction-0000002236333914.md)）进行线程泄漏的监控、分析、定位与修复整套处理方法。

## 运维态线程泄漏分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/X77tX6LtQZWrruFRdlFwjA/zh-cn_image_0000002800685126.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AC2E18F2DCDEC24AB547FBB30EEA6B9163D30F106C804E6617ABDEE3218AA44 "单击放大")

**排查步骤**

**1.故障预警配置**：在APMS平台配置线程泄漏监控告警规则，设置监控时段、频率和触发条件。

**2.问题发现与筛选**：通过故障预警或主动分析页面，筛选THREAD\_LEAK类型的泄漏问题。

**3.关键信息提取**：分析故障模块、发生次数、影响设备数等关键信息，定位高优先级的问题。

**4.根因定位**：通过证据链、现场数据和创建线程调用栈，深入分析泄漏原因。

**5.修复与验证**：根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

**资源泄漏监控信息详情**

故障分析表格会将相同根因类型的故障聚类并排序。表格会展示故障模块、发生次数（占比）、影响设备数（占比）等关键信息，开发者可以通过发生占比和故障模块结合业务实际情况找出高优的问题，并在问题状态和优先级这一栏做出标记，优先解决高优先级的问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/QskoEmtrRyGHnoDYHJX46w/zh-cn_image_0000002800525166.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A72745FDDC88A36FE37EF707CE21AAD6810AFF429DF891064BC2E3A8A5ACA55 "单击放大")

**关键指标说明**

* **问题特征ID**：按照故障模块信息生成的哈希值。
* **故障模块**：发生泄漏的模块或组件，用于定位问题范围。
* **发生次数（占比）**：泄漏问题发生的频率，帮助判断问题严重程度。
* **影响设备数（占比）**：受影响的设备数量，评估问题影响面。
* **最大泄漏数**：单次泄漏的最大线程数量。

**故障详情页关键信息提取**

故障详情页如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/FTooAMFRRAKUe_4Aht_-aw/zh-cn_image_0000002800685130.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=03C557138BE5C8380B86732340FD27A2A5CB0F4E62007E1D1EDDD01E22FD84B9 "单击放大")

**证据链**

证据链列表包含以下诊断依据：

* Top 10泄漏线程：按泄漏数量从高到低排序；
* Top 10线程故障模块信息：按线程名称和堆栈聚合，展示对应调用栈帧，按调用频次排序；
* Profiler：呈现线程创建时的原始调用栈；

综合上述信息，将线程名、故障栈、创建栈与业务代码关联分析，可系统性地追溯线程泄漏的根本原因。

证据链列表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/Zo_8Om1XSda6clwyHZoAVA/zh-cn_image_0000002800525176.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE45C2A229EF512BDD0B7FCA3E1D8F32C528134215BEDF8E8436C49852A9E9E5 "单击放大")

**现场数据**

现场数据展示的是线程泄漏时线程内的调用栈，并按同名线程数量的大小排列。疑似泄漏点为数量最多的线程中最后调用的应用栈帧或非公共系统栈帧。非公共系统栈帧指系统框架层中非公共实现的函数调用帧，区别于无分析价值的公共系统基础栈帧。开发者可根据疑似泄漏点分析线程未退出的原因。

现场数据页面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/XZJyqjACTlm5viK3BMYKNA/zh-cn_image_0000002829204989.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F07BD9683175F86598D954DE4A75B1EF0538DC3A14560E4F7AD80870021685E "单击放大")

**创建线程调用栈信息**

创建线程调用栈信息中可查看创建线程的详细调用栈，通过分析泄漏线程创建时的调用栈信息，并关联业务代码进行综合诊断，可有效锁定导致泄漏的具体线程及其创建逻辑。

创建线程调用栈信息页面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/qreCSYYlS3qrXTCKdPwJ-g/zh-cn_image_0000002800685122.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B0731F8B6A5DAEAAB1B746C5719F8FABD07FD31613515A4C930BF8D50F58C76 "单击放大")

## APMS平台线程泄漏分析案例

### APMS故障预警

可以在故障预警平台的故障告警页面新建告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件以及其他告警指标，其中线程泄漏对应的指标类型为THREAD\_LEAK（线程泄漏）。

故障预警配置界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/tb1i_gngTMuGf9FiiSwSZA/zh-cn_image_0000002829204977.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EBFA7DCA6ED361A65269835564CB723CA6403DFCDF9B5915B73E0B856568077 "单击放大")

创建告警之后，故障触发后台会开始收集数据。当泄漏达到告警阈值后，会触发故障预警。

故障预警通知如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/QZrucBc0TuWnxN4adMbi0w/zh-cn_image_0000002829085047.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FB230B721A76E71191F334CCD4F56321DF7D477D706FB44487302961CCC80FB "单击放大")

### 问题查看与聚类

**聚类规则说明**

聚类规则请参考[线程泄漏聚类规则](../harmonyos-guides/resource-leak-guidelines.md#线程泄漏聚类规则)。

**Top问题查看**

在左侧页面APMS菜单下的故障分析菜单中，在资源泄漏页签下选择泄漏类型为THREAD\_LEAK，单击查询按钮过滤出此应用的线程泄漏问题。

线程泄漏查询界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/xdKenlNCS1-sIcnZoE6Uwg/zh-cn_image_0000002829085037.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=746058751D90F3B945CFE9F2DFE951A102D02135152C834556BE84957062251B "单击放大")

在资源泄漏信息详情中，可查看当前应用的线程泄漏情况。

资源泄漏信息详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/wCoQcTX-Qs6M86On5ZcB5Q/zh-cn_image_0000002800525164.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=A79D2AA54C965AA1F8EC0A7D6DDF2E9C1834D31C60E33741E76DFA5673C36DA0 "单击放大")

### 根因定位与分析

**证据链分析**

证据链列表汇总了线程泄漏详情。开发者可依据泄漏线程、堆栈及优化建议，定位并修复问题代码。

经分析，本次泄漏核心为线程example.test（泄漏数量1002），关联模块libentry.so及方法LibuvAsyncStartLeakTask()应作为排查重点。

证据链详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/lzbl_Au4QSeUBxZgoDZfNQ/zh-cn_image_0000002800685116.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=52510AD4EB4E04C1921DCC429553C9F705DE914DB29C1433091B209EB0CC8643 "单击放大")

**现场数据分析**

现场数据按照线程名称和线程堆栈进行聚类并按线程数量的大小排序，进行堆栈还原（上传符号表将异常堆栈解析成源码对应的堆栈）后，开发者可根据疑似泄漏点定位到具体的代码行并结合代码分析线程未退出的原因。

现场数据详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/BuG-aLksSimDdqflTlwQng/zh-cn_image_0000002829204987.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=A699508B574C26B3046F4396BA19B5F51DF59D10BA79F2CB96F08BCC11C08EF2 "单击放大")

**创建线程调用栈信息分析**

创建线程调用栈信息是应用发生线程泄漏故障后，系统抓取创建线程的详细堆栈信息。开发者可参考泄漏堆栈，进行堆栈还原后，结合代码分析具体的线程泄漏根因，并进行修复。

创建线程调用栈信息详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/FJIrFS84TxqV3s_TXhnqiw/zh-cn_image_0000002800525170.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=151E6BF6123A7144E9327E0498D1A5A44C555CBC62E242C58FBD8114810E0F96 "单击放大")

**下钻分析**

下钻分析的核心逻辑是从一个汇总的指标或表象问题出发，将其拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据故障特征ID进行聚类并筛选TOP应用版本，系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确的定位问题。

下钻分析界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/HJ4V3M2mS9mFN3wccV5D2Q/zh-cn_image_0000002829204979.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C80128C0AD89FF28E621A30F5AE77FBA1474C8AB21416C68B26C501EB6B618A "单击放大")

### 修复建议验证与闭环

**修复建议**

故障详情页面会提供修复建议，开发者可以通过给出的建议优化代码。

修复建议界面如下所示：

**应用发布**

应用发布之后，更新平台告警规则，并持续关注新版本的线程泄漏数据。对比修复前后的问题发生率，确认修复是否有效。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致，开发者在IDE上也可以使用相同的方式分析运维态的泄漏问题。

### Operation Analyzer平台入口

打开DevEco Studio后，在Tool Windows栏的Operation Analyzer进入平台，单击后根据包名选择应用，再单击资源泄漏（Resource Leak）即可查看该类故障相关数据。

Operation Analyzer平台界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/2ytBFgEjRXWg7FeKlMPa_g/zh-cn_image_0000002829085029.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C248DCACA058E873CC7C144A51A4CDD123551E276DD076BD7E383A9D7FF902C "单击放大")

### 问题分析

**分析证据链**

证据链列表汇总了线程泄漏详情。开发者可依据泄漏线程、故障模块及Profiler信息，定位并修复问题代码。

Operation Analyzer证据链界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/tZWvZx3sRO-4Bw08bFZsdw/zh-cn_image_0000002800685124.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=309B008A17E4AF3A92EBE8FDBCC0F3DD439DEA582D1EDA4EE26E5FA327E0748C "单击放大")

**分析现场数据**

现场数据按照线程名称和线程堆栈进行聚类，并按线程数量的大小排序，优先查看线程数量最多的线程堆栈。

现场数据界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/agGsY-VJTOyB4yTGyVPLNA/zh-cn_image_0000002829085035.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=413180DFC768D516D07761C1C3AAE2EA492D1D466F5C648152104B7DD4FBA0C6 "单击放大")

**分析创建线程调用栈**

创建线程调用栈信息是应用发生线程泄漏故障并达到一定条件后，系统抓取的堆栈信息，存在一定的滞后性。开发者可参考泄漏堆栈，进行堆栈还原后，结合代码分析具体的线程泄漏根因。

创建线程调用栈界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/X5RkGwyQSXeq0JZs55gJOw/zh-cn_image_0000002829085033.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=63499B00C87998B3A975BD9A5019BECFC7D715145924B0EB7CFA965FA436F63B "单击放大")

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原（已有符号表则不需要上传），辅助分析问题。

关联离线符号表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/dGE_uChATEeu6-_EHg1AnQ/zh-cn_image_0000002800685114.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=A84F77709BCE13720FAE87DCA05EB6F22241BA741DA6F308329D7F6F5A692F44 "单击放大")

上传符号表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/ZgU-N3J0Tta-iQeYDnG9AA/zh-cn_image_0000002829204981.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D5E6C215830119870E36BFC074CFBF1AA6566DF0F112DC5FF6DAD93698A6613 "单击放大")

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，单击故障处可跳转到对应源码中，可辅助开发者更高效的定位问题。

关联代码界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/Rp9CU1l2QcqhpnM8QtSzFQ/zh-cn_image_0000002829085049.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E8456A63C22462982C1D6972E26135901142F0A02A991E0288A199BA2290879 "单击放大")

查看故障处源码步骤如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/NGRj-rF_RWSmsKkRLtTjBw/zh-cn_image_0000002800525168.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=29DE179BF613A39378DD4A6EC065D1F6A6FB90900E416D81E9662A34804FF832 "单击放大")

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码。

问题修复界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/9cSlqJ3PSJ6EkrjvRqA9gw/zh-cn_image_0000002829085031.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=773323DCF56E961092F3BD1FE81D3C303CCCCAEBC837AF4E03F39D58DC9610D6 "单击放大")
