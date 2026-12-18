---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-handling-gpu-kernel-leaks
title: 运维态高效处理GPU内核泄漏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 运维态稳定性分析 > 资源泄漏类问题分析 > 运维态高效处理GPU内核泄漏
category: best-practices
scraped_at: 2026-12-19T07:35:41+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:193477945f60ba6f4f4dda03bc51ae8372bf22813863da1a449abdc58c0a2374
---

## 概述

GPU内核泄漏是常见的泄漏类型，也是应用稳定性优化的重点方向。本文档主要介绍在运维态下通过应用质量管理（APMS）（[业务介绍](../doccenter-monitoring/agc-help-apms-introduction-0000002236333914.md)）进行GPU内核泄漏的监控、分析、定位与修复的完整处理方法。

## 运维态GPU内核泄漏分析流程

### 标准化排查流程

**整体流程图**

整体排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/_2z6u-o_TzKbQFB8hPCrRw/zh-cn_image_0000002838551105.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=280BCD6551742D90C67C3C624BF50DBE368CF9CE4BA4BF5B70CA3894C2802080)

**排查步骤**

1. [创建灰度任务](bpta-handling-gpu-kernel-leaks.md#创建灰度任务)：在端侧集成应用灰度采集功能，通过云端平台发布应用灰度任务，圈选设备开启故障日志精准采集。
2. [APMS 故障预警](bpta-handling-gpu-kernel-leaks.md#apms-故障预警)：在APMS平台配置内核泄漏监控告警规则，设置监控时段、频率和触发条件。
3. [问题查看与聚类](bpta-handling-gpu-kernel-leaks.md#问题查看与聚类)：通过APMS故障指标、APMS故障分析页面，可筛选GPU内核泄漏的问题，查看泄漏趋势图与TOP问题列表。
4. [根因定位与分析](bpta-handling-gpu-kernel-leaks.md#根因定位与分析)：通过分析故障模块、发生次数、影响设备数与最大泄漏数等关键信息，定位高优先级问题。查看问题详情，通过证据链与现场数据，深入分析泄漏原因。
5. [修复建议验证与闭环](bpta-handling-gpu-kernel-leaks.md#修复建议验证与闭环)：根据修复建议优化代码，并验证修复效果，形成闭环。

具体排查操作步骤可参考：[APMS平台GPU内核泄漏问题分析案例](bpta-handling-gpu-kernel-leaks.md#apms平台gpu内核泄漏问题分析案例)。

### 指标监控与关键信息提取

**查找内核泄漏关键问题**

进入故障分析页面，单击资源泄漏，在泄漏类型处选择MEMORY\_LEAK/GPU\_LEAK，单击查询后再单击TOP问题即可查看GPU\_LEAK类型的问题数据。开发者可选择问题状态为未解决或者处理中的问题进行处理。同时，开发者应关注如下指标，进一步分析问题。关键指标说明如下：

* 故障模块：发生GPU内核泄漏的模块或组件，用于定位问题范围
* 发生次数（占比）：GPU内核泄漏发生的次数及占比，帮助判断问题出现的概率
* 影响设备数（占比）：受影响的设备数量及占比，评估设备层面的影响
* 最大泄漏数：GPU内核泄漏的内存大小

如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/cYi_UTjLSi-ReLyKdqC04g/zh-cn_image_0000002810391168.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=3265EAA7646B3225F137087E2B83BB3F611A92A9C66D0053EC7169C4246EBCD9)

TOP问题列表根据最大泄漏数进行排序，开发者可单击查看按钮进入故障详情页查看问题的详细信息，进一步分析问题。

**提取故障详情页关键信息**

进入故障详情页后，需要重点关注问题详情页的以下信息：

* 泄漏趋势图表

  进入问题详情页后，单击下钻分析可设置筛选条件查看当前根因的GPU内核泄漏在不同时间、不同版本、不同设备维度的发生频率。例如，某次版本更新后该类泄漏量激增，可以提示新引入的问题。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/kCE9RTqUTH6DcRXEO5laOg/zh-cn_image_0000002838551109.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB90B64AA88D4F989319012D94D493DEA71DD0F5CFC611E8428D94304A9ABA9B)
* 分析报告

  分析报告包括设备信息、系统版本、应用版本、ROM版本、前后台状态等，帮助开发者判断GPU内核泄漏发生的具体环境。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/Z-FuSFlHTB2mERfE9-XqOw/zh-cn_image_0000002838671131.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=0192AABEEB977FDEE84623D3D3241501F46E5A90EBECEA374769B52C87C398B2)
* 证据链

  开发者可以通过单击证据链查看主泄漏堆块、主泄漏方法以及分配栈信息，其中疑似泄漏点会高亮标注，帮助快速定位泄漏信息。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/b2S6QX78RMmpHMGIozphqg/zh-cn_image_0000002838671117.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EAB0AECF72A872DA3E1886E87468EE285FB3FFDC042A2F3FDEC6B39A68F3767)
* 现场数据

  单击现场数据可查看GPU内核泄漏的具体泄漏类型、图片大小、图片数据量以及总泄漏大小。开发者可结合证据链中的堆栈信息，对比图片数据分析泄漏原因，从而定位具体泄漏位置。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/w9vulO7zTLyymP07A-dZUA/zh-cn_image_0000002810391164.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BED1FABC7E8E4A54A84CFC946D028BD040BF86CF2C95EB1817B2844394D84D3)
* 采样栈还原堆栈

  通过上传.map或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/odHXR2RjQP6m_uLO4D6ZbQ/zh-cn_image_0000002838551107.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DEA3BEAD73C48C542B01F142539F26EA257D911E371BFCF42A87A3E5A9723F6)

## APMS平台GPU内核泄漏问题分析案例

### 创建灰度任务

应用灰度特性是一种运维态功能，用于精准采集故障日志。开发者在端侧集成[应用灰度采集介绍](../harmonyos-guides/hiretrieval-intro.md)功能后，该应用可参与应用灰度活动。通过云端平台进行[灰度采集](../app/agc-help-apms-gray-scale-collect-0000002619401669.md)，可圈选部分设备开启故障日志精准采集，帮助开发者快速定位故障。

### APMS 故障预警

**1. 配置告警规则**

在故障预警平台的告警规则页面创建告警。根据实际业务情况，选择合适的监控时段、监控频率、告警触发条件等。平台将GPU\_LEAK归属到MEMORY\_LEAK，因此开发者在配置告警规则时指标类型需要选择MEMORY\_LEAK。配置完告警规则后，平台才会触发告警。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/mDHPJYDkTzC2KVso-V4GtA/zh-cn_image_0000002810391194.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=92844A8E3FB2B4AD48DCB124FCFF9D973B6E29A0278589A388BAC6ED1FED091D)

**2. 查看告警**

配置告警规则后，当应用触发MEMORY\_LEAK事件后设备会进行上报故障信息。APMS平台会开始收集后台数据，当满足告警触发条件后，会触发预警。收到预警后，单击查看可进入故障指标页面。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/PFGA_duYQsCI49gtuOPNHg/zh-cn_image_0000002810391176.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=020DD094C9B3EA650051AE921E8358D6AF0E371F9DB5BA72B35A9E4DE8A6CBC8)

**3. 查看故障数据**

查看故障数据的方式有两种，分别是通过故障指标页查看故障数据和通过故障分析页查看故障数据。

* 通过故障指标页查看故障数据

  故障指标页面包含了趋势分析、维度分布和TOP问题列表。开发者可以在界面选择GPU\_LEAK泄漏类型并设置筛选条件，以过滤出GPU内核泄漏数据，从而进行个性化分析。TOP问题列表根据最大泄漏数进行排序，开发者可结合问题状态筛选需要优先处理的问题。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/Pl0RU4p8TY-8dKSaQchw6A/zh-cn_image_0000002810391190.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4345D5BB532A00CB40201B036BECA5DE5B12BB9BED4149412BFEF4C7F999CA2)
* 通过故障分析页查看故障数据

  开发者也可以直接单击故障分析页面，经过条件筛选后可查看具体的TOP问题列表。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/sNtcBrp0T_uc9elujFoHbA/zh-cn_image_0000002838551119.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F243F90580A57F209B037371BB67B48ECB97F088AB93C041C2C9EF74B36CDF2)

### 问题查看与聚类

**聚类规则说明**

相同特征ID：平台会将GPU内核泄漏的数据根据相同故障模块聚合成一条记录，生成问题特征ID。

**TOP问题查看**

筛选GPU内核泄漏问题范围：在界面可以设置不同的筛选条件对GPU内核泄漏问题进行个性化分析。筛选条件设置完成后单击“查询”，即可查看指定时间范围和条件下的三类指标数据的变化趋势，包括泄漏率、泄漏次数、泄漏设备数。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/70nClKj5TUWwnXpB-iU-9w/zh-cn_image_0000002838551111.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDFCB925653DEC2A0620C12B73FEAE37DB102324F8B000228817102871796AF9)

**TOP根因聚类**

完成筛选后，开发者可进一步查看TOP问题列表，在问题列表中，每个问题都是同一类问题的汇总。APMS平台会将具有相同特征ID的问题聚合成一个，并按照发生次数进行排序，开发者可高优先级处理TOP问题。单击“查看”进入问题详情页，进一步查看问题详情。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/h0dy7CdqQqavdvQjUB2wDg/zh-cn_image_0000002810391172.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=7896827240038F5899B58D1C155DED5A6B24B60DC2E6EA747B8BA2B5ED597A4D)

### 根因定位与分析

单击资源泄漏信息详情列表某个问题进入详情页后，开发者可按照如下步骤定位问题根因。

**基础定位信息分析**

1. 查看问题概要：问题概要会展示问题的核心身份信息，包括问题特征ID、故障原因、故障模块，帮助开发者快速判断GPU内核泄漏的基本属性。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/s4GEprVQS5iTQhyibzHGOg/zh-cn_image_0000002838671127.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=50CE501D3BE004C62BCF91079B36BD339AFE96F71B2405E4B1F7A029C1E7F944)

1. 查看分析报告：分析报告会提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、ROM版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/_5KjU7b9QEaF9iqu5Zx8Jw/zh-cn_image_0000002810391192.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5A526FE7D71AED82642C98542A3351E824EA49CB0CC841A4767AB119C884E5C)

1. 查看故障详情：开发者可根据平台给出的修复建议定位代码问题，完成问题修复。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/EkbaRXY-Tfmk7hTWjUw2Qw/zh-cn_image_0000002810551196.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5616E147454519A5A35461D337ABE8C17A80FB18419F7240C83F3F5F4F6E651)

1. 查看证据链：开发者可以通过证据链查看主泄漏堆块、主泄漏方法以及分配栈信息，其中疑似泄漏点会高亮标注。开发者可结合分配栈中的方法信息定位到业务代码中的泄漏处。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/20GrrmPQTT610h6TKCOmUQ/zh-cn_image_0000002838551093.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=160BC0EFF0298597C370E86AD363B33874093D28255DBC393AA309D7AF0344F4)

1. 查看现场数据：现场数据展示了GPU内核泄漏的具体泄漏类型、图片大小、图片数据量以及总泄漏大小。开发者可结合证据链中的堆栈信息，对比图片数据分析泄漏原因，从而定位具体泄漏位置。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/H0UVU0BVRQa9mX1JFflo4A/zh-cn_image_0000002810391196.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=171D2BC07999D3A3BC5217A9A09479CEE967CBC2FE093F727B193C129C9D7C0E)

1. 查看采样栈信息：通过上传SourceMap或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/VR1mnqJiRPOQO-cY4wpujw/zh-cn_image_0000002838551115.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=40A893993B178D9F5F6B34378278711F4CC0224FAFD87A89981D6235C08EBF1B)

**下钻分析**

下钻分析的核心逻辑是从一个汇总的指标或表象问题出发，将其拆分成多个组成部分。然后筛选出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据故障特征ID进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确地定位问题。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/hbXxW7F-SfS_dDK2knp85w/zh-cn_image_0000002810391186.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=67E784ED060423BA69D7492FB4BBF24CED4E25D4D2FCCECEE39DAD5BB808AADF)

### 修复建议验证与闭环

**修复建议**

故障详情页面会给到修复建议，开发者可以通过给出的建议优化代码。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/qIhfdI2BSBaM44doxlC8vg/zh-cn_image_0000002810551170.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA4F8EEC47C4CA99EACD73C5B0B2125812DDD3BB6E37BDEB2E5883364CD0B1A9)

**修复建议与闭环**

1. 修改问题之后，可以在分析页面的问题列表中，将对应的问题处标记已修改，并关注新版本的GPU内核泄漏数据。
2. 应用发布后，可在故障分析页面筛选新版本数据和旧版本数据，对比修复前后的泄漏率，确认修复是否有效。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/2tzjGXfNQyOssQ4o3vViYA/zh-cn_image_0000002838551117.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=39E6E6E4C9A6B3EA79B5E54B8107D2ED2FE13AB9BE6E3E493A7BFB7B1A3F33CB)

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致。

**Operation Analyzer平台入口**

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，单击后选择应用，再单击资源泄漏，查看GPU\_LEAK类型的数据。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/pINj0JKzQCu6fjyHHbk1tA/zh-cn_image_0000002838551091.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3ED31BC6BA571571AF4FE2CEB62BC0021F2E63EDEFF544CF6007C3A4EF81E35)

如果左侧没有出现Operation Analyzer平台图标，也可通过上方导航栏的视图窗口进入。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/s2WWS5VkTWqz8cNnE5yHuw/zh-cn_image_0000002810551186.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0DF38B6B7E9E54A3D53F301CE681DC5CC6E78B5FB069F6D9C27AECB53299BED)

**问题分析**

* Operation Analyzer平台问题查看

开发者可自定义筛选条件，筛选需要查看的问题，单击TOP Issues，选择下方类型为GPU\_LEAK的数据，单击即可查看当前GPU内核泄漏问题的详细信息。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/jItWdMVOQzydVGthFsWxsg/zh-cn_image_0000002838551085.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D94EDAF588148B2DF8058540DCB1649DA27620633DF178A95AE6A46292F18DE)

平台的问题详情页同APMS平台功能相同，开发者可参考修复建议进行修复。如果修复建议不能支撑解决，可进一步查看证据链、现场数据进行具体分析。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/IvHNyRznRVGVOt_IcUMARw/zh-cn_image_0000002810551190.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=01C5837BAEBE0A279AE26A93F9E2F8A9BFFACD5D73D5B68C8082C76FA3017C6A)

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/Y5_jQe_8SyeinSCIyLFUVA/zh-cn_image_0000002838671105.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=087F35588927B0B56B9163AB6BC539CFF872A570F77A55FF5076F7D17D3733C4)

* Operation Analyzer关联离线符号表

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原，辅助分析问题。

选择本地符号表，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/-nfvRziDTRWMU2Zz0oIxEA/zh-cn_image_0000002810391170.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=2187885BA8DC597655D7062E9A55289B60295C98A25D5EC319918130A49F0BF5)

完成堆栈还原，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/sGwUL2r-SZawqLArbrRBVQ/zh-cn_image_0000002810391160.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0C75A8591E861F0B86F52DAC265B875AE5600AF04DF6E6D34A751613D8EAB70)

* Operation Analyzer关联代码

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，单击故障处可跳转到对应源码中，可辅助开发者更高效地定位问题。

关联项目代码，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/QZistvngRbyN0SteVynw-Q/zh-cn_image_0000002838671119.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BC329DC60C13F6E3ECF903C8CF905AF46783BEBC9D23C05195F0B6A1BBB4341)

关联效果确认，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/5SKEBNxgRTG7vjFAAN9rwQ/zh-cn_image_0000002838551095.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=34F01E2BE40920E13977B11223276033D786AC3DA7E1C4F12E5F6A4137C90228)

**问题修复**

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/FDFgJYxgS_WCkRIJ6LI77w/zh-cn_image_0000002838671113.png?HW-CC-KV=V1&HW-CC-Date=20261218T233540Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A0F3545914AF8508F1F8840293E6825B3C94C58AC562CA99A55E747B2204993)
