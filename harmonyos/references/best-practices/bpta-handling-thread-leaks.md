---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-handling-thread-leaks
title: 运维态高效处理线程泄漏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 运维态稳定性分析 > 资源泄漏类问题分析 > 运维态高效处理线程泄漏
category: best-practices
scraped_at: 2026-12-16T17:15:29+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:e22183121b3423aec13b653526fd53bfd1a8e0f3bedd240222094b21d9845b01
---

## 概述

线程泄漏是指程序在运行过程中，动态创建了线程，但没能正确释放或终止这些线程，导致线程数量持续增长。每个线程会占用一个线程栈，线程泄漏会导致内存泄漏。如果线程持续占用CPU，还会使CPU资源耗尽，最终导致应用前台闪退或系统查杀后台应用。本文主要介绍在运维态下如何通过应用质量管理（APMS）平台（[业务介绍](../doccenter-monitoring/agc-help-apms-introduction-0000002236333914.md)）进行线程泄漏的监控、分析、定位与修复整套处理方法。

## 运维态线程泄漏分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/7H2mBrEdQDC1OxbYQpLsXA/zh-cn_image_0000002835942787.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=4759912F14E75A87030DE95647346E1469BF23EEFD5103C75BC50957BC563C22)

**排查步骤**

**1.故障预警配置**：在APMS平台配置线程泄漏监控告警规则，设置监控时段、频率和触发条件。

**2.问题发现与筛选**：通过故障预警或主动分析页面，筛选THREAD\_LEAK类型的泄漏问题。

**3.关键信息提取**：分析故障模块、发生次数、影响设备数等关键信息，定位高优先级的问题。

**4.根因定位**：通过证据链、现场数据和创建线程调用栈，深入分析泄漏原因。

**5.修复与验证**：根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

**资源泄漏监控信息详情**

故障分析表格会将相同根因类型的故障聚类并排序。表格会展示故障模块、发生次数（占比）、影响设备数（占比）等关键信息，开发者可以通过发生占比和故障模块结合业务实际情况找出高优的问题，并在问题状态和优先级这一栏做出标记，优先解决高优先级的问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/7tNHOM_qTFaEntn375Egiw/zh-cn_image_0000002807502794.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BC64112610F83E08F9B3DCBC79C28BA771ACBCBF706A172756B39C9110782EB)

**关键指标说明**

* **问题特征ID**：按照故障模块信息生成的哈希值。
* **故障模块**：发生泄漏的模块或组件，用于定位问题范围。
* **发生次数（占比）**：泄漏问题发生的频率，帮助判断问题严重程度。
* **影响设备数（占比）**：受影响的设备数量，评估问题影响面。
* **最大泄漏数**：单次泄漏的最大线程数量。

**故障详情页关键信息提取**

故障详情页如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/IObi3uUBQH2urDcss15ITg/zh-cn_image_0000002807782786.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=31674F6A15C036DBB14E023EEF4C3B92C9FE4ABB44F301BBE0E07FA718D547E1)

**证据链**

证据链列表包含以下诊断依据：

* Top 10泄漏线程：按泄漏数量从高到低排序；
* Top 10线程故障模块信息：按线程名称和堆栈聚合，展示对应调用栈帧，按调用频次排序；
* Profiler：呈现线程创建时的原始调用栈；

综合上述信息，将线程名、故障栈、创建栈与业务代码关联分析，可系统性地追溯线程泄漏的根本原因。

证据链列表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/Wf_vA5bDSx2Vnpj3j7fWTw/zh-cn_image_0000002835662787.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB9B1BDC82CE24D2540EBE02EBA5E8F6804AEB1B7F2DFBECE17418668321E21F)

**现场数据**

现场数据展示的是线程泄漏时线程内的调用栈，并按同名线程数量的大小排列。疑似泄漏点为数量最多的线程中最后调用的应用栈帧或非公共系统栈帧。非公共系统栈帧指系统框架层中非公共实现的函数调用帧，区别于无分析价值的公共系统基础栈帧。开发者可根据疑似泄漏点分析线程未退出的原因。

现场数据页面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/koitqlwsSwynqVecUwkR7g/zh-cn_image_0000002835942789.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF75DD1D8D04B009FB5124A2AF269422282C914AE340D39A20FC74024176141B)

**创建线程调用栈信息**

创建线程调用栈信息中可查看创建线程的详细调用栈，通过分析泄漏线程创建时的调用栈信息，并关联业务代码进行综合诊断，可有效锁定导致泄漏的具体线程及其创建逻辑。

创建线程调用栈信息页面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/ahilWbmZR1WxTohCo9w2ig/zh-cn_image_0000002807502796.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=98757403DB63CCCB6F0F3876CE7AE69901E100A1BBF885DD9BBDAF6C8B213287)

## APMS平台线程泄漏分析案例

### APMS故障预警

可以在故障预警平台的故障告警页面新建告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件以及其他告警指标，其中线程泄漏对应的指标类型为THREAD\_LEAK（线程泄漏）。

故障预警配置界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/GmaCc9_YSBSM1rogE6MeAg/zh-cn_image_0000002807782788.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=152E329979BA1A57864278A63432AB6F423A196DC9DCA57AD36ECD114E917838)

创建告警之后，故障触发后台会开始收集数据。当泄漏达到告警阈值后，会触发故障预警。

故障预警通知如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/BqFtcBCRQf2WrQBNJTOT8w/zh-cn_image_0000002835662789.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=74887B3B03707F2E382AFCE1992740E4AB2A44E1789058997C6D785E4D6DEDB1)

### 问题查看与聚类

**聚类规则说明**

聚类规则请参考[线程泄漏聚类规则](../harmonyos-guides/resource-leak-guidelines.md#线程泄漏聚类规则)。

**Top问题查看**

在左侧页面APMS菜单下的故障分析菜单中，在资源泄漏页签下选择泄漏类型为THREAD\_LEAK，单击查询按钮过滤出此应用的线程泄漏问题。

线程泄漏查询界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/DiIcCTDWQvqmnPYhNg-J6g/zh-cn_image_0000002835942791.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=809A9644BB2C41987742F7B2364ECE2A3F8D72CA12AB7099578C8C8904C811FE)

在资源泄漏信息详情中，可查看当前应用的线程泄漏情况。

资源泄漏信息详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/GsyUN5CtS8yWXqAEN_HTpg/zh-cn_image_0000002807502798.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDAF6BAEF8511CE5F620A6A6AB6CF52B9990CF86AC4829E80739DBE1FD72FEEB)

### 根因定位与分析

**证据链分析**

证据链列表汇总了线程泄漏详情。开发者可依据泄漏线程、堆栈及优化建议，定位并修复问题代码。

经分析，本次泄漏核心为线程example.test（泄漏数量1002），关联模块libentry.so及方法LibuvAsyncStartLeakTask()应作为排查重点。

证据链详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/-nKmgOmeTg2JmREMH-5O7w/zh-cn_image_0000002807782790.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6177B8482B3B69E7BA5E52B66A6A7795E2747D7F5F17333D9B234F1A8CBDAF5)

**现场数据分析**

现场数据按照线程名称和线程堆栈进行聚类并按线程数量的大小排序，进行堆栈还原（上传符号表将异常堆栈解析成源码对应的堆栈）后，开发者可根据疑似泄漏点定位到具体的代码行并结合代码分析线程未退出的原因。

现场数据详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/1hluXYoZQByNP6uU2ycZLA/zh-cn_image_0000002835662791.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F246581649B540512550366E94138914D7E0D5AEBF8601F44AA5727A2FBB85A)

**创建线程调用栈信息分析**

创建线程调用栈信息是应用发生线程泄漏故障后，系统抓取创建线程的详细堆栈信息。开发者可参考泄漏堆栈，进行堆栈还原后，结合代码分析具体的线程泄漏根因，并进行修复。

创建线程调用栈信息详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/7S9ynsw6Qky0r8WYbPzuGw/zh-cn_image_0000002835942793.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A9ED4B600E763F46F712DE77C8F1562FE549C4D052A129AD5953D6942709D7E)

**下钻分析**

下钻分析的核心逻辑是从一个汇总的指标或表象问题出发，将其拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据故障特征ID进行聚类并筛选TOP应用版本，系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确的定位问题。

下钻分析界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/BVxMpdrqT9SxXDHlT2VxXQ/zh-cn_image_0000002807502800.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AC6CF5191FDF3BF95C371DCED83080EE02CFD58D152550208D9D553E1D44173)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/4IjBoSsrT6O_6etgYwTonA/zh-cn_image_0000002807782792.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=85DB6680E8EA43241921BFA0A9DFBA8F71EDA97AE9BE39D17BBFE33B2CF26535)

### 问题分析

**分析证据链**

证据链列表汇总了线程泄漏详情。开发者可依据泄漏线程、故障模块及Profiler信息，定位并修复问题代码。

Operation Analyzer证据链界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/Mzt5svGIR9SllXUlUrbG-g/zh-cn_image_0000002835662793.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=52578E7D43DB7977968FBB61031EDDDFB032DCD87CEC91E4135EB8159621C0ED)

**分析现场数据**

现场数据按照线程名称和线程堆栈进行聚类，并按线程数量的大小排序，优先查看线程数量最多的线程堆栈。

现场数据界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/YdnQXoJFT-C-hd4hi38-2w/zh-cn_image_0000002835942795.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF9EE7639CC602C8813034A96ECFBC3F287C7365403D83601A48AEE005BADF74)

**分析创建线程调用栈**

创建线程调用栈信息是应用发生线程泄漏故障并达到一定条件后，系统抓取的堆栈信息，存在一定的滞后性。开发者可参考泄漏堆栈，进行堆栈还原后，结合代码分析具体的线程泄漏根因。

创建线程调用栈界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/Pw2HMTGCRgaCp3xis9qyGg/zh-cn_image_0000002807502802.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5365AEB2CD97E0E3C7CD967D7CB29A14DF50A225B756EB008D2284A9592F240)

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原（已有符号表则不需要上传），辅助分析问题。

关联离线符号表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/nmzBr8K2QjO0tImFILxqJA/zh-cn_image_0000002807782794.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=767046031ECD703F75266DABC7E4B6245F9548325B16234A51AADB341D6C1724)

上传符号表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/BlI_FKN6S2GYmrsElDWwhg/zh-cn_image_0000002835662795.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD80984E43A146AE4BF7BAB71EF24A34882B96E7A1D647F0579F6A80F4AE4094)

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，单击故障处可跳转到对应源码中，可辅助开发者更高效的定位问题。

关联代码界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/2nJ0WJm2QLePHVIJ61-1rg/zh-cn_image_0000002835942797.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EFECE44FDA91369CA5C1530BDAED37AE3D3FC2A0574F909CD2A0B3D5529A556)

查看故障处源码步骤如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/C8H0puARTfyocBDAA8SZVQ/zh-cn_image_0000002807502804.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=81F8CC4F441B523A418608BAC420578CF176C3AE51F12A075A47E063A471646D)

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码。

问题修复界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/Ym1uTtYITYSIlShFiwb8ow/zh-cn_image_0000002807782796.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=43EB4DB299273807ED09304F08E0C23708CC8C7658AC7F54E323B2067F62E5F5)
