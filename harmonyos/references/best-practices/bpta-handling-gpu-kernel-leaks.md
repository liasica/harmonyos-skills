---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-handling-gpu-kernel-leaks
title: 运维态高效处理GPU内核泄漏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 运维态稳定性分析 > 资源泄漏类问题分析 > 运维态高效处理GPU内核泄漏
category: best-practices
scraped_at: 2026-12-01T17:27:14+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:2698c37455b7a006d63aca667c5bc9b28d493dd0151a86cf18b26e5fcff2a268
---

## 概述

GPU内核泄漏是常见的泄漏类型，也是应用稳定性优化的重点方向。本文档主要介绍在运维态下通过应用质量管理（APMS）（[业务介绍](../doccenter-monitoring/agc-help-apms-introduction-0000002236333914.md)）进行GPU内核泄漏的监控、分析、定位与修复的完整处理方法。

## 运维态GPU内核泄漏分析流程

### 标准化排查流程

**整体流程图**

整体排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/UgdlPA4OQruXD9e-RvQyag/zh-cn_image_0000002671626374.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C9AAF93B8797DE00E3A86D17445A1A7C2701943EF79A83C7427B20DFD0D5227 "点击放大")

**排查步骤**

1. [创建灰度任务](bpta-handling-gpu-kernel-leaks.md#section15567161021317)：在端侧集成应用灰度采集功能，通过云端平台发布应用灰度任务，圈选设备开启故障日志精准采集。
2. [APMS 故障预警](bpta-handling-gpu-kernel-leaks.md#section0763145018135)：在APMS平台配置内核泄漏监控告警规则，设置监控时段、频率和触发条件。
3. [问题查看与聚类](bpta-handling-gpu-kernel-leaks.md#section1182182471617)：通过APMS故障指标、APMS故障分析页面，可筛选GPU内核泄漏的问题，查看泄漏趋势图与TOP问题列表。
4. [根因定位与分析](bpta-handling-gpu-kernel-leaks.md#section161116262205)：通过分析故障模块、发生次数、影响设备数与最大泄漏数等关键信息，定位高优先级问题。查看问题详情，通过证据链与现场数据，深入分析泄漏原因。
5. [修复建议验证与闭环](bpta-handling-gpu-kernel-leaks.md#section1150784112617)：根据修复建议优化代码，并验证修复效果，形成闭环。

具体排查操作步骤可参考：[APMS平台GPU内核泄漏问题分析案例](bpta-handling-gpu-kernel-leaks.md#section9116152181116)。

### 指标监控与关键信息提取

**查找内核泄漏关键问题**

进入故障分析页面，单击资源泄漏，在泄漏类型处选择MEMORY\_LEAK/GPU\_LEAK，单击查询后再单击TOP问题即可查看GPU\_LEAK类型的问题数据。开发者可选择问题状态为未解决或者处理中的问题进行处理。同时，开发者应关注如下指标，进一步分析问题。关键指标说明如下：

* 故障模块：发生GPU内核泄漏的模块或组件，用于定位问题范围
* 发生次数（占比）：GPU内核泄漏发生的次数及占比，帮助判断问题出现的概率
* 影响设备数（占比）：受影响的设备数量及占比，评估设备层面的影响
* 最大泄漏数：GPU内核泄漏的内存大小

如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/zryys4KqT2Weosx4J6zt3g/zh-cn_image_0000002701226099.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=93C2F2927C9ED7EB39C3F0FBF65E61A55C0A097DD57F282E48814DB2E7B2AA76 "点击放大")

TOP问题列表根据最大泄漏数进行排序，开发者可单击查看按钮进入故障详情页查看问题的详细信息，进一步分析问题。

**提取故障详情页关键信息**

进入故障详情页后，需要重点关注问题详情页的以下信息：

* 泄漏趋势图表

  进入问题详情页后，单击下钻分析可设置筛选条件查看当前根因的GPU内核泄漏在不同时间、不同版本、不同设备维度的发生频率。例如，某次版本更新后该类泄漏量激增，可以提示新引入的问题。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/T4U8t7x2TL2ermDvybrJ_w/zh-cn_image_0000002701346199.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C5E6A64D876276D8EF1DBAAC3D6952C7EC99C0DB0307320757B40548F8E5D72 "点击放大")
* 分析报告

  分析报告包括设备信息、系统版本、应用版本、ROM版本、前后台状态等，帮助开发者判断GPU内核泄漏发生的具体环境。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/FnAZEskKRmSHE0Jh0TNhpg/zh-cn_image_0000002671466522.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=D06721A121AB0E9D882158AB8288645D1496AE4D4CDEE12FEE630990A550A724 "点击放大")
* 证据链

  开发者可以通过单击证据链查看主泄漏堆块、主泄漏方法以及分配栈信息，其中疑似泄漏点会高亮标注，帮助快速定位泄漏信息。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/_azOV6dCRuaGUMmhDExVRA/zh-cn_image_0000002671626376.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA1EC68E720BA8E66F6AE30830DD1CB541E31FC198E0D98ECEE0F760476F61E0 "点击放大")
* 现场数据

  单击现场数据可查看GPU内核泄漏的具体泄漏类型、图片大小、图片数据量以及总泄漏大小。开发者可结合证据链中的堆栈信息，对比图片数据分析泄漏原因，从而定位具体泄漏位置。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/H21CJrA1Tdqz76ApI4-d5A/zh-cn_image_0000002701226101.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=C10E2034DB1919D381C50D5BC48BE32601E260B8F6CCC1A422F8DB31BF3596AF "点击放大")
* 采样栈还原堆栈

  通过上传.map或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/B-UmY0vnS4enFQq0G9hPCA/zh-cn_image_0000002701346201.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=249999AE644D1AA2317474B95B819EC2F0FDA1219157563A4004B882DC049D45 "点击放大")

## APMS平台GPU内核泄漏问题分析案例

### 创建灰度任务

应用灰度特性是一种运维态功能，用于精准采集故障日志。开发者在端侧集成[应用灰度采集介绍](../harmonyos-guides/hiretrieval-intro.md)功能后，该应用可参与应用灰度活动。通过云端平台进行[灰度采集](../app/agc-help-apms-gray-scale-collect-0000002619401669.md)，可圈选部分设备开启故障日志精准采集，帮助开发者快速定位故障。

### APMS 故障预警

1. **配置告警规则**

在故障预警平台的告警规则页面创建告警。根据实际业务情况，选择合适的监控时段、监控频率、告警触发条件等。平台将GPU\_LEAK归属到MEMORY\_LEAK，因此开发者在配置告警规则时指标类型需要选择MEMORY\_LEAK。配置完告警规则后，平台才会触发告警。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/Fje-Le8uSsGONoY6N8HWbw/zh-cn_image_0000002671466524.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEE768E0E935D7DDC948771295263698FFC8F8FBAC2A8BCB5743597FDBD2557F "点击放大")

2. **查看告警**

配置告警规则后，当应用触发MEMORY\_LEAK事件后设备会进行上报故障信息。APMS平台会开始收集后台数据，当满足告警触发条件后，会触发预警。收到预警后，单击查看可进入故障指标页面。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/gvwSghAiTuueNrqfqXp9LA/zh-cn_image_0000002671626378.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=99FBE33633BA57DDF20623979FF5FE181006B66062E2F2110D0EDEED0576364E "点击放大")

3. **查看故障数据**

查看故障数据的方式有两种，分别是通过故障指标页查看故障数据和通过故障分析页查看故障数据。

* 通过故障指标页查看故障数据

  故障指标页面包含了趋势分析、维度分布和TOP问题列表。开发者可以在界面选择GPU\_LEAK泄漏类型并设置筛选条件，以过滤出GPU内核泄漏数据，从而进行个性化分析。TOP问题列表根据最大泄漏数进行排序，开发者可结合问题状态筛选需要优先处理的问题。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/F5zjFt_NT_ytvQLXpxu4eA/zh-cn_image_0000002701226103.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1A6AD9F85727CBA9526990DE218BFB4A7CAC87B1F51D9342755892E7E82D00F "点击放大")
* 通过故障分析页查看故障数据

  开发者也可以直接单击故障分析页面，经过条件筛选后可查看具体的TOP问题列表。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/8EAvY8QPQTWyG3nIdAmGnA/zh-cn_image_0000002701346203.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AAA55164FDB1307AAAB20D011CB7AF2D10FBED17E5A703DA6666BD0714F3DB1 "点击放大")

### 问题查看与聚类

**聚类规则说明**

相同特征ID：平台会将GPU内核泄漏的数据根据相同故障模块聚合成一条记录，生成问题特征ID。

**TOP问题查看**

筛选GPU内核泄漏问题范围：在界面可以设置不同的筛选条件对GPU内核泄漏问题进行个性化分析。筛选条件设置完成后单击“查询”，即可查看指定时间范围和条件下的三类指标数据的变化趋势，包括泄漏率、泄漏次数、泄漏设备数。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/rMILM5ftTyWaeaGYr1B7Mg/zh-cn_image_0000002671466528.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=865A41C6DD64E60312E3676D8B1D9E909826A8122F9D6FA033A14F6B03EFEE03 "点击放大")

**TOP根因聚类**

完成筛选后，开发者可进一步查看TOP问题列表，在问题列表中，每个问题都是同一类问题的汇总。APMS平台会将具有相同特征ID的问题聚合成一个，并按照发生次数进行排序，开发者可高优先级处理TOP问题。单击“查看”进入问题详情页，进一步查看问题详情。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/zzpQbui6SlqaFlNoeKu1IQ/zh-cn_image_0000002671626380.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=507984267EB8BEE441D045B73D64B706F74FEF3FFC08C1B5EF05A5206F5F47F1 "点击放大")

### 根因定位与分析

单击资源泄漏信息详情列表某个问题进入详情页后，开发者可按照如下步骤定位问题根因。

**基础定位信息分析**

1. 查看问题概要：问题概要会展示问题的核心身份信息，包括问题特征ID、故障原因、故障模块，帮助开发者快速判断GPU内核泄漏的基本属性。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/bNCM2ESVTQqv6-vQ0GD_Tg/zh-cn_image_0000002701226107.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9832A69E4B15833F640BCB51D1C57015BAFF75B24DE55B721DA55F6BADB8C46 "点击放大")

2. 查看分析报告：分析报告会提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、ROM版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/GWhJdN40R7-xOBfK8CmOUQ/zh-cn_image_0000002701346205.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8FBBE5FFFBB66B250E8589A2CFF93261E32601D229DA24F48EE703A45078E20 "点击放大")

3. 查看故障详情：开发者可根据平台给出的修复建议定位代码问题，完成问题修复。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/4C3LvYrBSAW1OhuvltFBNA/zh-cn_image_0000002671466530.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3960E55B4D74317AA05BA05C6DE9F4A0B85D33D3F266E2B1FD2CC4860F15DDB "点击放大")

4. 查看证据链：开发者可以通过证据链查看主泄漏堆块、主泄漏方法以及分配栈信息，其中疑似泄漏点会高亮标注。开发者可结合分配栈中的方法信息定位到业务代码中的泄漏处。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/ul4pCucwQzuV1sujM8QL9Q/zh-cn_image_0000002671626382.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BC0B719028FB12FA112622DD32FEEE5D88A0C506F9E635DAA54DE49FEF29B20 "点击放大")

5. 查看现场数据：现场数据展示了GPU内核泄漏的具体泄漏类型、图片大小、图片数据量以及总泄漏大小。开发者可结合证据链中的堆栈信息，对比图片数据分析泄漏原因，从而定位具体泄漏位置。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/Yxq8MO8hQZSKePN-pPdFaw/zh-cn_image_0000002701226109.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DAA39B9C7AA0911C6959D83B8A20F0B98DF6EBDB50A566529BE9D5386B08453 "点击放大")

6. 查看采样栈信息：通过上传SourceMap或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/jeCtDKsYQpGum4h7epKobA/zh-cn_image_0000002701346207.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=72293298D53BFB3A14C6A80942DFCF697C6BB894F3C6F5C86074AAD66DD24A8E "点击放大")

**下钻分析**

下钻分析的核心逻辑是从一个汇总的指标或表象问题出发，将其拆分成多个组成部分。然后筛选出最关键的线索继续向下拆分，不断重复这个过程，直到定位到具体的根因。平台会根据故障特征ID进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确地定位问题。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/MCZdqAkYQX6dO42XYGMlUg/zh-cn_image_0000002671466532.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=787A7516043CD0ACE9A9660B7EF872413785A708029BDBB49A685F6D0E61B5C0 "点击放大")

### 修复建议验证与闭环

**修复建议**

故障详情页面会给到修复建议，开发者可以通过给出的建议优化代码。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/YmcnLgVrTM-jPqiBxOB0EA/zh-cn_image_0000002671626384.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9E4416CBC8E695AB74224C7DB50F03D6BC5490EE4C43962D0AEEC486698A952 "点击放大")

**修复建议与闭环**

1. 修改问题之后，可以在分析页面的问题列表中，将对应的问题处标记已修改，并关注新版本的GPU内核泄漏数据。
2. 应用发布后，可在故障分析页面筛选新版本数据和旧版本数据，对比修复前后的泄漏率，确认修复是否有效。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/-2S0QQnsSz-Dl2SvHY94PQ/zh-cn_image_0000002701226111.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=967D82D0FF56191C0A51F7578E8742E952E7DD5EB5ADCE0B5B3D6CD750A9D7D6 "点击放大")

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致。

**Operation Analyzer平台入口**

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，单击后选择应用，再单击资源泄漏，查看GPU\_LEAK类型的数据。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/BQFXrVYgQC-ccxv12f0IgQ/zh-cn_image_0000002701346209.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9D840D28BCB8D722D58A807CB548222AD655FE5A9088169A9E0AF296905EC3E "点击放大")

如果左侧没有出现Operation Analyzer平台图标，也可通过上方导航栏的视图窗口进入。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/h1O00XAuRYGsi5Fib8FTFw/zh-cn_image_0000002671466534.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=1406C3699C39CC577F6A3839507E65C9E26F1FE197B147EB33AD8191ADFE8557 "点击放大")

**问题分析**

* Operation Analyzer平台问题查看

开发者可自定义筛选条件，筛选需要查看的问题，单击TOP Issues，选择下方类型为GPU\_LEAK的数据，单击即可查看当前GPU内核泄漏问题的详细信息。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/f0AMsETpQVm06_2wvfYUzA/zh-cn_image_0000002671626386.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=02A3D4349CD7D8783970DFFAC0D753D8AB99256E1A63F17F050698A0B4B4E0BB "点击放大")

平台的问题详情页同APMS平台功能相同，开发者可参考修复建议进行修复。如果修复建议不能支撑解决，可进一步查看证据链、现场数据进行具体分析。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/8tSJkvOlR2G9_u1KKrfOYQ/zh-cn_image_0000002701226115.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=057ADA5AE6FBEC539ABEE12DECC14A30C6EDB94E2A9E866CEEF9ABCC2FB4B54A "点击放大")

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/0jliLvdyQ4ij_eD74_Mo1Q/zh-cn_image_0000002701346211.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=21EBD8A7E27266F27337772DE9109A6E82C711A23950BECE1106C22BF89E1D2F "点击放大")

* Operation Analyzer关联离线符号表

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原，辅助分析问题。

选择本地符号表，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/2WKAPswIQcyprCYXFepqDg/zh-cn_image_0000002671466538.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DC5494805F89293C031B4E0F42FBF02F755384AF14941B441B4482BF82C5689 "点击放大")

完成堆栈还原，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/LYwZno0IRcmcWlAT2zyQbg/zh-cn_image_0000002671626390.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AD3A5C7C78590C371D5B2EDA4B0836208CD6FF1AF16F2A34A3CC0DDA614DD47 "点击放大")

* Operation Analyzer关联代码

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联，单击故障处可跳转到对应源码中，可辅助开发者更高效地定位问题。

关联项目代码，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/Y2zvpFPlRyik6-WBKTVP9g/zh-cn_image_0000002701226117.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAA0D9E145C1F931666CBA0C99877409153DE48EDC7035489B95890C722B2A56 "点击放大")

关联效果确认，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/wLJMdlDURdGdVBrxqNGanA/zh-cn_image_0000002701346213.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=27C548D1062B0ED8E49C0A93548FBE8EB9641229B8639257419CADFF16CD8E06 "点击放大")

**问题修复**

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/SmU-043dQtK-ck2ZhFpOIA/zh-cn_image_0000002671466544.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=48785E98668F0106CAE35953C4CE9929E663E7AD9409E5A50DB6FFA71665A1CB "点击放大")
