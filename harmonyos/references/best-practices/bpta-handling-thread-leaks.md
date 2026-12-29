---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-handling-thread-leaks
title: 运维态高效处理线程泄漏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 运维态稳定性分析 > 资源泄漏类问题分析 > 运维态高效处理线程泄漏
category: best-practices
scraped_at: 2026-12-29T10:56:59+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:589e264f1d2826172c9493e1356b79865ebbfe3ecdbaf2c220ca4c6de4aae834
---

**说明** 

本文章依赖的应用质量管理服务（APMS）仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 概述

线程泄漏是指程序在运行过程中，动态创建了线程，但没能正确释放或终止这些线程，导致线程数量持续增长。每个线程会占用一个线程栈，线程泄漏会导致内存泄漏。如果线程持续占用CPU，还会使CPU资源耗尽，最终导致应用前台闪退或系统查杀后台应用。本文主要介绍在运维态下如何通过应用质量管理（APMS）平台（[业务介绍](../doccenter-monitoring/agc-help-apms-introduction-0000002236333914.md)）进行线程泄漏的监控、分析、定位与修复整套处理方法。

## 运维态线程泄漏分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/PMAg8g6zTNqiVH0Az--h6Q/en-us_image_0000003600082424.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C0BFB9D54901A46B674CF4CD7DA03C57FF469F9031B16410FDDF9D6A6F5CD68 "Click to enlarge")

**排查步骤**

**1.故障预警配置**：在APMS平台配置线程泄漏监控告警规则，设置监控时段、频率和触发条件。

**2.问题发现与筛选**：通过故障预警或主动分析页面，筛选THREAD\_LEAK类型的泄漏问题。

**3.关键信息提取**：分析故障模块、发生次数、影响设备数等关键信息，定位高优先级的问题。

**4.根因定位**：通过证据链、现场数据和创建线程调用栈，深入分析泄漏原因。

**5.修复与验证**：根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

**资源泄漏监控信息详情**

故障分析表格会将相同根因类型的故障聚类并排序。表格会展示故障模块、发生次数（占比）、影响设备数（占比）等关键信息，开发者可以通过发生占比和故障模块结合业务实际情况找出高优的问题，并在问题状态和优先级这一栏做出标记，优先解决高优先级的问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/-ZeqWq6MRIy8IQ_f14TPLQ/en-us_image_0000003600142371.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=990C809501651BBE2AA6CBBE011D262ED01C0AE35DAFEC527230BC677C196FCD)

**关键指标说明**

* **问题特征ID**：按照故障模块信息生成的哈希值。
* **故障模块**：发生泄漏的模块或组件，用于定位问题范围。
* **发生次数（占比）**：泄漏问题发生的频率，帮助判断问题严重程度。
* **影响设备数（占比）**：受影响的设备数量，评估问题影响面。
* **最大泄漏数**：单次泄漏的最大线程数量。

**故障详情页关键信息提取**

故障详情页如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/wmZmO9V9TAO9qJkC_2S_eA/en-us_image_0000003600201913.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F01BF1B405F925A43D5E62AA530FBBC44DD7D6580C89F606E0579D706FDF30A)

**证据链**

证据链列表包含以下诊断依据：

* Top 10泄漏线程：按泄漏数量从高到低排序；
* Top 10线程故障模块信息：按线程名称和堆栈聚合，展示对应调用栈帧，按调用频次排序；
* Profiler：呈现线程创建时的原始调用栈；

综合上述信息，将线程名、故障栈、创建栈与业务代码关联分析，可系统性地追溯线程泄漏的根本原因。

证据链列表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/DQmg3jAQTo24FiD9n-_-TA/en-us_image_0000003600082425.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=69FC7AF39D99B07CC0C6DCBE7EA14016CC24218A1F700043B85293BE6BF6C1AD)

**现场数据**

现场数据展示的是线程泄漏时线程内的调用栈，并按同名线程数量的大小排列。疑似泄漏点为数量最多的线程中最后调用的应用栈帧或非公共系统栈帧。非公共系统栈帧指系统框架层中非公共实现的函数调用帧，区别于无分析价值的公共系统基础栈帧。开发者可根据疑似泄漏点分析线程未退出的原因。

现场数据页面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/qQyKeOdGTea32OWi-pdrgg/en-us_image_0000003600142372.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=875288CE8852287B2ADA0F1624081826499B4B1D466865F8EE9BE7C4F36E09AD)

**创建线程调用栈信息**

创建线程调用栈信息中可查看创建线程的详细调用栈，通过分析泄漏线程创建时的调用栈信息，并关联业务代码进行综合诊断，可有效锁定导致泄漏的具体线程及其创建逻辑。

创建线程调用栈信息页面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/hlgShg4NTPSODfOkH9MgoQ/en-us_image_0000003600201914.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7FC787BBE965D086D08EE2A25347E6F930970922C5CA2CC67E19D8E5B8CEE4C)

## APMS平台线程泄漏分析案例

### APMS故障预警

可以在故障预警平台的故障告警页面新建告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件以及其他告警指标，其中线程泄漏对应的指标类型为THREAD\_LEAK（线程泄漏）。

故障预警配置界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/AZe127naRBCXsp3ttVOu3Q/en-us_image_0000003600082426.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8ACCBA9835D4663F4DD5E54283517501B8D7EF14EEFBA72151749B2C07DA03D)

创建告警之后，故障触发后台会开始收集数据。当泄漏达到告警阈值后，会触发故障预警。

故障预警通知如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/WdGjrNZDTYivZ_D-_arKlQ/en-us_image_0000003600142373.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB690C2C0A0C2BFAD0381D5130B33C4E79EBE731A96D35E2C7194AA9A6C9EE82)

### 问题查看与聚类

**聚类规则说明**

聚类规则请参考[线程泄漏聚类规则](../harmonyos-guides/resource-leak-guidelines.md#线程泄漏聚类规则)。

**Top问题查看**

在左侧页面APMS菜单下的故障分析菜单中，在资源泄漏页签下选择泄漏类型为THREAD\_LEAK，单击查询按钮过滤出此应用的线程泄漏问题。

线程泄漏查询界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/khHzCQ07SzyLgnNTARw9Uw/en-us_image_0000003600201915.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C34271E4DA1C087A90EFF290049A3BC7AF39B0C93DB1B823633CB4C26611AE9)

在资源泄漏信息详情中，可查看当前应用的线程泄漏情况。

资源泄漏信息详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/F2dGzi0pSv2lYJL6PMp4Bg/en-us_image_0000003600082427.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=9086C545BB6E95B22C673BA08E1A47FBBE91BA777474D857790FFF16BC5F2C07)

### 根因定位与分析

**证据链分析**

证据链列表汇总了线程泄漏详情。开发者可依据泄漏线程、堆栈及优化建议，定位并修复问题代码。

经分析，本次泄漏核心为线程example.test（泄漏数量1002），关联模块libentry.so及方法LibuvAsyncStartLeakTask()应作为排查重点。

证据链详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/u3WWGiVqQg23vcUKeTqBpQ/en-us_image_0000003600142374.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=26A33096F4F03B87F076C52CBF97B2D4D41C3ED954E14EC492DDF3CABA3165F1)

**现场数据分析**

现场数据按照线程名称和线程堆栈进行聚类并按线程数量的大小排序，进行堆栈还原（上传符号表将异常堆栈解析成源码对应的堆栈）后，开发者可根据疑似泄漏点定位到具体的代码行并结合代码分析线程未退出的原因。

现场数据详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/yvEhD9ChRNWexIsdDVle8w/en-us_image_0000003600201916.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF3F40D440B5B76C2BEA84E5B9FD092F2AC647B8E232F29648E583C313A420DE)

**创建线程调用栈信息分析**

创建线程调用栈信息是应用发生线程泄漏故障后，系统抓取创建线程的详细堆栈信息。开发者可参考泄漏堆栈，进行堆栈还原后，结合代码分析具体的线程泄漏根因，并进行修复。

创建线程调用栈信息详情如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/Nw2534NSROa4dyYnyoqzPA/en-us_image_0000003600082428.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FD25B9F0B331961D4797B76895DC2DC2488E83E6A529B204A3AF3BEEF048D9D)

**下钻分析**

下钻分析的核心逻辑是从一个汇总的指标或表象问题出发，将其拆分成多个组成部分，然后挑出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据故障特征ID进行聚类并筛选TOP应用版本，系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确的定位问题。

下钻分析界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/IAXtJ3yLSn2RrSIIsvvbKg/en-us_image_0000003600142375.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DF96F5E957D6955E914F11E9E240E2E48BB42F22286476238E9C9E2B40D7044)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/8bPEBRWNR42zVIP-PU_jUg/en-us_image_0000003600201917.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=783C5F5226AB95A34E8BFFA76D1C2E7C56516F8CFF0EE0F3D16D04FF7A50E936)

### 问题分析

**分析证据链**

证据链列表汇总了线程泄漏详情。开发者可依据泄漏线程、故障模块及Profiler信息，定位并修复问题代码。

Operation Analyzer证据链界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/pi4NWL8qQFWN4DrTUG6N8Q/en-us_image_0000003600082429.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=590CA909E5B52050F38C9C00DBF78E12DFFEB63F359E8ACDFC74385DEED0CF7E)

**分析现场数据**

现场数据按照线程名称和线程堆栈进行聚类，并按线程数量的大小排序，优先查看线程数量最多的线程堆栈。

现场数据界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/7ChEwTeyQkywWY3FZY4AqQ/en-us_image_0000003600142376.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=22714EBCF65EE044ACC153046A47AE5702A0C63D50464C85F1184D0F7DCA506C)

**分析创建线程调用栈**

创建线程调用栈信息是应用发生线程泄漏故障并达到一定条件后，系统抓取的堆栈信息，存在一定的滞后性。开发者可参考泄漏堆栈，进行堆栈还原后，结合代码分析具体的线程泄漏根因。

创建线程调用栈界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/PtHvPE4LQC-MpegC0ubfSw/en-us_image_0000003600201918.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=41DA39FDB04641F5B9F8D4F9862F950FE6957D6765197ED10369B6009E42FCAC)

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原（已有符号表则不需要上传），辅助分析问题。

关联离线符号表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/fgRtlQ4-RVKF_jHUPXTi9g/en-us_image_0000003600082430.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=E64585835600DCC98310DAC3A5962BFEC607BFAAB03B4002E0F08A55E7F89F5B)

上传符号表界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/enq8zqUHTeaUyd0OQqZAjA/en-us_image_0000003600142377.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E483C7A4EF3E596F345A31659B4CC3D96D3F935B0EE669383D205B93A07F6D1)

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，单击故障处可跳转到对应源码中，可辅助开发者更高效的定位问题。

关联代码界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/g9RmfpBtQZaON0381VWyLg/en-us_image_0000003600201919.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=34D95BA126F166221EB2487459CEBFBCD59EEAA2A23AF0E92A913F76A629D8E2)

查看故障处源码步骤如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/2C1dN52PQe6hYvL7y75eSg/en-us_image_0000003600082431.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=F793CE617C4FCB352D7BB646CF474B95A8862D6E474B7D17FD10CB187C86EA0E)

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码。

问题修复界面如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/AkIBbm79T8OGlve-gvbNkA/en-us_image_0000003600142378.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1A478836DED1269A297EA2228BDA2B3565BB5DEB7C5FD4942F45814A94EAA2A)
