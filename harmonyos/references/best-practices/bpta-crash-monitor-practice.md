---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-crash-monitor-practice
title: 崩溃监测实践
breadcrumb: 最佳实践 > 稳定性 > 稳定性运维 > 崩溃监测实践
category: best-practices
scraped_at: 2026-12-29T10:57:00+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:76e97c64cf90a2576ed98f5b5850563613912b6fe6dfa721f95a936644559036
---

## 概述

崩溃（Crash）是指应用程序在运行过程中突然停止或因错误而无法继续执行。

崩溃率是衡量应用质量的关键指标。监测崩溃点并解决崩溃问题对维护应用稳定性具有重要意义：

* 用户体验：崩溃会直接影响用户体验，可能导致用户不再使用或卸载应用。
* 用户留存率：应用稳定性直接影响用户留存，低崩溃率是关键指标。
* 数据安全：应用崩溃可能导致数据丢失，影响数据完整性。在编辑类应用场景中，减少崩溃对用户数据的保护至关重要。

针对应用崩溃事件的监测，推荐以下两种方式：

1. HiAppEvent（[事件订阅](../harmonyos-guides/hiappevent.md)）

   HiAppEvent应用事件允许记录故障、行为、安全和统计等事件。应用可以使用HiAppEvent系统能力实现埋点数据采集。

   如果需要对Crash数据进行定制化处理，可以通过HiAppEvent收集数据并上传到指定服务器。
2. HarmonyOS开发者中心崩溃服务（[业务介绍](../AppGallery-connect-Guides/agc-crash-introduction-0000001055732708.md)）

   订阅崩溃服务，获取崩溃提醒。应用崩溃时，及时接收通知并分析详细信息，有助于查找问题原因，快速修复，提升应用质量和用户体验。

在监听和采集Crash问题上，两种方式有以下相似和差异点：

|  | 相似点 | 差异点 |
| --- | --- | --- |
| HiAppEvent | 事件打点机制，可以订阅多种事件，包括崩溃；  属于系统自带API； | 结构化数据，可收集上传到指定服务器；  自行对数据进行分析处理操作； |
| HarmonyOS开发者中心崩溃服务 | 实时监控服务，可以订阅崩溃提醒；  无需集成SDK； | 数据透明传输，基于HarmonyOS开发者中心一站式服务；  无需代码开发，查看可视化数据报告； |

**说明** 

在语言层面，二者都支持ArkTS和C/C++的运行时崩溃监测，针对C/C++的崩溃故障问题，可参考[CppCrash类问题分析方法](bpta-stability-app-crash-cpp-way.md)。

## HiAppEvent订阅崩溃事件

## HiAppEvent简介

HiAppEvent是一种系统层面的事件打点机制，为应用开发者提供故障信息、统计信息、安全信息和用户行为信息的记录功能，帮助开发者分析应用运行情况，支持访问数、用户活跃数量、操作习惯等关键因素的统计分析。

HiAppEvent的接口设计由系统决定回调时机。在回调执行时，开发者可以获取已订阅事件的结构化数据。

### 场景与事件选型

应用在运行态，通常需要关注以下质量问题：

1. APP\_CRASH应用崩溃事件
2. APP\_FREEZE应用卡死事件
3. RESOURCE\_OVERLIMIT应用资源泄露事件
4. ADDRESS\_SANITIZER应用踩内存事件
5. MAIN\_THREAD\_JANK应用主线程超时事件

目前HiAppEvent在这些问题上都具备相应的事件记录能力，更多事件选型参考[@ohos.hiviewdfx.hiAppEvent (应用事件打点)](../harmonyos-references/js-apis-hiviewdfx-hiappevent.md#hiappeventevent)。通过订阅相关事件，可以获取相应日志，进行问题定位分析。

本文重点介绍崩溃故障场景，具体是指在应用发生APP\_CRASH或APP\_FREEZE后，监听并处理相应的崩溃信息。

使用HiAppEvent监听应用崩溃。应用崩溃后，用户重新进入应用处理崩溃信息。

### 详细步骤

HiAppEvent订阅崩溃事件的开发流程可分别参考[订阅崩溃事件（ArkTS）](../harmonyos-guides/hiappevent-watcher-crash-events-arkts.md)与[订阅崩溃事件（C/C++）](../harmonyos-guides/hiappevent-watcher-crash-events-ndk.md)。

## 使用HarmonyOS开发者中心崩溃服务

### HarmonyOS开发者中心简介

HarmonyOS开发者中心提供一站式服务，涵盖应用的创意、开发、分发、运营和经营，构建全场景智慧应用生态。HarmonyOS开发者中心整合多项服务，降低开发运维难度，提高版本质量，帮助开发者获得用户并增长收入。

HarmonyOS开发者中心崩溃服务帮助开发者快速发现、定位、解决应用崩溃问题，使用简便，无需编写代码即可实时查看可视化数据报告。

### 详细步骤

HarmonyOS开发者中心崩溃服务的开发使用流程如下：

**创建项目与应用**

1. 需要[注册账号](../doccenter-getting-started/hdc-registration-0000002723008096.md)，并完成实名认证。
2. 项目是HarmonyOS开发者中心资源的组织实体，开发者可以将一个应用的不同平台版本添加到同一个项目中。登录HarmonyOS开发者中心后，在“我的项目”中点击“添加项目”。可参考[操作步骤](../app/agc-help-createproject-0000001100334664.md#section1734611188612)。
3. 要使用HarmonyOS开发者中心提供的各类服务，还需要创建应用，在已创建的项目页面中点击“添加应用”，注意应用包名要与DevEco Studio项目中包名一致。具体可参考[创建HarmonyOS应用/元服务](../app/agc-help-createharmonyapp-0000001945392297.md)。

**开通崩溃服务**

1. 登录HarmonyOS开发者中心，找到已创建的项目，选择需要启用崩溃服务的应用。
2. 选择“质量 > APMS > 异常管理”，进入异常管理页面，点击“立即开通”。

**测试崩溃服务**

配置完成后，需测试崩溃服务是否正常运行。手动制造一次崩溃，然后在HarmonyOS开发者中心上查看上报情况。

1. 参照示例，手动触发一次崩溃。

   ```screen
   let test:string = "{name:'xiaoming' age:10}";
   let result:object = JSON.parse(test);
   ```
2. 前往HarmonyOS开发者中心崩溃服务查看崩溃数据，分析问题。

**分析崩溃问题**

1. 登录HarmonyOS开发者中心，点击“我的项目”。
2. 在项目列表中找到对应项目，然后在该项目的应用列表中找到对应应用。
3. 点击“质量 > APMS > 异常管理”，进入异常管理页面。
4. 点击不同类型的崩溃页签，可以查看相应的崩溃事件，例如CPP\_CRASH、JS\_ERROR、OOM和PROCESS\_KILL。
5. 在具体页签中的“异常崩溃列表”区域，可以查看崩溃的详细信息。其中，崩溃服务提取了应用崩溃堆栈日志中的关键帧，并自动将崩溃代码出现位置相同的崩溃聚合成一类崩溃事件。借助服务提供的一系列数据，开发者可以分析崩溃发生的原因，具体数据指标及使用见[崩溃](../app/agc-help-apms-crash-0000002577579282.md)。

**说明** 

运行在HarmonyOS ROM版本 ≥ 3.0.0.25的ArkTS应用无需集成SDK，创建应用并开通服务即可。
