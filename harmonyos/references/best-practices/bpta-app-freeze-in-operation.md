---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-app-freeze-in-operation
title: 运维态高效处理应用冻屏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 运维态稳定性分析 > 应用冻屏类问题分析 > 运维态高效处理应用冻屏
category: best-practices
scraped_at: 2026-12-01T17:27:14+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:6d3a1e29a89db81abc91bb12e64325a8a5b461f0ba00810972ffb274b42315c4
---

## 概述

应用冻屏是应用性能优化的重要问题，本文介绍在运维态下如何通过应用质量管理（APMS）平台（[业务介绍](../doccenter-monitoring/agc-help-apms-introduction-0000002236333914.md)）对应用冻屏事件进行标准化排查、分析、定位和修复的闭环流程。

## 运维态应用冻屏分析流程

### 标准化排查流程

排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/F2e6iJNsRguBAc82Yp1vsg/zh-cn_image_0000002644931542.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EB87FBDF151221998FFBC8BE752E906FAA0E941AB5B4377C5749D1943ACE89A "点击放大")

**排查步骤**

1. 在APMS平台配置应用冻屏监控告警规则，设置监控时段、频率和触发条件。
2. 通过APMS故障指标、APMS故障分析页面，可筛选冻屏类型问题，查看冻屏趋势、TOP问题列表与TOP耗时函数。
3. 分析故障模块、发生次数、影响设备数等关键信息，定位高优问题。查看问题详情，通过AI分析、证据链、现场数据、采样栈数据，深入分析冻屏原因。
4. 根据修复建议优化代码，并验证修复效果，形成闭环。

### 指标监控与关键信息提取

**1、应用冻屏监控信息详情**

在故障分析页面中，开发者可查看应用的TOP问题列表，结合业务对问题进行描述，标记优先级与问题状态，优先处理未修复的高优先级问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/n5Nluy0ASuGWp5Wjq1tZyQ/zh-cn_image_0000002675091251.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3FF607439361E680C4F784CACD8A6D13CA7F6ACC7E0BDC41CD3AAA1231FA215 "点击放大")

页面也展示应用的TOP耗时函数，开发者可重点关注问题高发的函数并结合业务优先级进行修改优化。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/zk5agqhDRnO2l0wFmpUQLQ/zh-cn_image_0000002675011409.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=85A2AB6EDEF4D50A038713AD3BAE8CA5E6671DC90AE057DC959EFD67218BF7E9 "点击放大")

**2、关键指标说明**

* 故障模块：发生冻屏的模块或组件，用于定位问题范围。
* 发生次数（占比）：冻屏问题发生的频率，帮助判断问题严重程度。
* 影响设备数（占比）：受影响的设备数量，评估问题影响面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/FE6cj1COTISWFXgcc0Xe5w/zh-cn_image_0000002645091456.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC252BB32634782CFE5D41BBAFFCE34DCA33DACA875107C7F11DE187DDAE2FC4 "点击放大")

**3、关键信息提取**

开发者在分析冻屏问题时，需要重点关注问题详情页的以下信息：

* 冻屏趋势图表

  在问题详情页下钻分析可设置筛选条件，查看冻屏在不同时间、不同版本、不同设备维度的发生频率。例如，某次版本更新后该类冻屏量激增，通常表明新引入的问题。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/-VsoYl5CRaehFj98fC1opA/zh-cn_image_0000002644931544.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BDD000AC7030E119CF92837D9BED993F15CD691C2BB148F6AC578311E1CDBF0 "点击放大")
* 环境上下文

  包括设备信息、系统版本、应用版本、前后台状态等，帮助判断冻屏发生的具体环境。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/ngEcU_hvQjufGezATbdhJw/zh-cn_image_0000002675091253.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=28322A31B6831041D6AA3F69C3992D9A69467CC9279E56234E13DB8312F7D9B7 "点击放大")
* 证据链

  证据链可查看堆栈信息，问题堆栈会有红色高亮显示，可查看问题发生的业务代码位置。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/KXt4IFeXRDSKqmYMXZa5Xw/zh-cn_image_0000002675011411.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD2286837E28998480DD89F86111E3297813B25A82F7552A0FF767646B1BB278 "点击放大")

## APMS平台应用冻屏问题分析案例

### APMS故障预警

可以在故障预警平台的告警规则页面创建告警。根据实际的业务情况，选择合适监控时段、监控频率、告警触发条件等，应用冻屏的指标类型是属于APP\_FREEZE。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/ekkzY8_XTs22IG3j0qnKfw/zh-cn_image_0000002645091458.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=251D1C11AF29BD2B7038E2DEB760F0C32E1F56EF5BC08F0FB5B14E4311D48D4F "点击放大")

配置告警规则后，当应用触发冻屏事件，设备会上报故障信息。系统会开始收集后台数据，当满足告警触发条件后，会触发预警。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/6VeR-oUDSm-HXBg8gE2gSQ/zh-cn_image_0000002644931546.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6530741D8961FD36530E0568EB409D18BB02644712BD1389B4EC5CCCEA3F86E "点击放大")

收到预警后，可以点击查看进入故障指标页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/V05LtS-uTpiZUMP7L-476g/zh-cn_image_0000002675091255.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEFBCEA7571BE0B7EFE1AE3052BBB0DFD16AF085FA1EB630EAEE442975B2F374 "点击放大")

页面包含趋势分析、维度分布和问题列表。开发者可在界面上设置不同的筛选条件，对冻屏问题进行个性化分析。点击TOP问题列表中的“查看”，可进入详情页查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/u-yxQ_6tTUyzBH_-F7dmsQ/zh-cn_image_0000002675011413.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=894E403794F05314447FE507E5263CCE7AAE47B3BF5DE99FCAB1741C310C9163 "点击放大")

开发者也可以直接点击故障分析页面，经过条件筛选后可查看具体的TOP问题列表，点击查看可进入问题详情页进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/1FdW9yiwSWyJfkDRV9mCVw/zh-cn_image_0000002645091462.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=4172F8A7C1222F6C5E3751640811CA71308A507E9937EA9858EAFABA83FE3369 "点击放大")

### 问题查看与聚类

**聚类规则说明**

平台根据以下规则进行问题聚类：

* 相同特征ID：将具有相同特征ID的问题聚合在一起。
* 相同函数名：同一函数发生的冻屏问题会被聚合在一起。

**TOP问题查看**

进入故障分析界面，筛选冻屏问题范围：

在界面可以设置不同的筛选条件对冻屏问题进行个性化分析。筛选条件设置完成后点击“查询”，即可查看指定时间范围和条件下的三类指标数据的变化趋势，包括冻屏率、冻屏次数、冻屏设备数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/pWKrZbC9Sb6MPzGyRElCuw/zh-cn_image_0000002644931548.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB7EF5A8AB9F8D2E729F84664B37E71C0AE221D3735F3ED0ECFCD13A4CAB7AA0 "点击放大")

**TOP根因聚类**

完成筛选后，开发者可进一步查看TOP问题列表，在问题列表中，每个问题都是同一类问题的汇总。APMS平台会将具有相同特征ID的问题聚合成一条记录，并按照发生次数进行排序，开发者可高优处理TOP问题。点击“查看”进入问题详情页，进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/LlOFyq9wQRO9INi7nLDDzw/zh-cn_image_0000002675091259.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0E9D68434B024462D7C972B65E04B81F6A7AB4D0DD0A9AE2671C55BEAA36651 "点击放大")

开发者也可以查看TOP耗时函数，APMS会根据函数名，将相同函数发生的问题聚类成一个记录，并按照故障出现次数进行排序，开发者可根据函数名排查自己的业务逻辑。点击“查看”进入问题详情页，进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/S8gDGkkHTe-rww_cmzG4Tg/zh-cn_image_0000002675011415.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=4914E075D6734FC1C09DBC91FA7DF63D7F2C9F393A2300922A690E9C1CB44E4D "点击放大")

### 根因定位与分析

**基础定位信息**

点击应用冻屏信息详情列表某个问题进入详情页后，APMS将提供以下核心分析信息，帮助开发者定位根因。

* 问题概要：展示问题的核心身份信息，包括问题特征ID、故障原因、故障模块，帮助开发者快速判断冻屏的基本属性。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/Q9tygMEzSL21MbcsWjexFQ/zh-cn_image_0000002645091464.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF4F02994E2B8335E487B6B49EFEE166DE971787CADF8088789910CA9E267F8B "点击放大")
* 聚类数据：基于堆栈关键行和过滤条件，筛选同类故障并进行聚类，从而帮助开发者评估问题的影响范围与严重程度。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/zRZmn62QSzeLlymE8AvbAg/zh-cn_image_0000002644931550.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC1A206B1E192F76A2579272D04558077673E3FC6200906518E24EF42918CCAC "点击放大")
* 分析报告：提供问题发生时的完整上下文，包括环境信息（设备型号、系统版本、ROM 版本、前后台状态等）、堆栈信息、日志文件，并基于分析结果给出修复建议，辅助开发者高效完成问题排查与闭环。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/BFF-dvYPTEOOTy5LmItsoQ/zh-cn_image_0000002675091261.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=721B8FA3319B22AE2492CFAC471286EA5E32DF32EF1F260E6A7D8E294C33F08C "点击放大")
* 故障详情：可根据平台解析出的故障原因，参照修复建议定位代码问题，完成问题修复与验证。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/pzITghhvSauOJGOZIKEaOA/zh-cn_image_0000002675011417.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9BC3A7AF80A358A4D26760D91D7913010CC2F27D833B14300B08BC725397A5B "点击放大")
* 证据链：证据链会展示问题发生的堆栈并标出故障处，同时会说明问题根因的判断依据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/4R0tdih2S5yJQhJSghUoqA/zh-cn_image_0000002645091466.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=643A74D19F0408D8A7FB23CF6B0626AF67F37C1402E73BB376C670617A906F76 "点击放大")
* 现场数据：现场数据为开发者提供冻屏时刻的完整运行上下文（包含堆栈信息、页面导航轨迹、CPU信息、内存信息与热档位等），便于精准还原用户操作路径与触发场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/InyBsV3xSEOZY5OSIuKZcg/zh-cn_image_0000002644931552.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F2D66ABD24C1172AC309BC7BE28D0887BDEC45625E2B2D2AFCFEB40EF30964A "点击放大")
* 采样栈还原堆栈：通过上传SourceMap或.so符号表文件，可将混淆后的堆栈地址还原为可读的代码行号与函数名。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/SYwXsiWTSC-0MNP14IqzUQ/zh-cn_image_0000002675091263.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=88C754546CFF7F4D51201DE7A48103EC6225D71429512DDA3C1C4619F9EB0B6D "点击放大")

**下钻分析**

下钻分析的核心逻辑是：从一个汇总的指标或表象问题出发，将其拆分为多个组成部分，然后挑出最关键的线索继续向下拆分。重复这一过程，直至定位到具体的根因。平台会根据聚类id或pathname（函数/so路径名称）进行聚类并筛选TOP应用版本、系统版本以及设备型号。开发者可根据此重点关注问题高发的版本及设备，更精确的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/RDp4f8wyR5WHK78tCXxLXA/zh-cn_image_0000002675011419.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=D51F4ACEA3597F13AC6E610C0FA33DE2D7A6EB39ACBF35613DAE4AC72911283E "点击放大")

**AI分析**

平台提供了AI分析日志的功能，会解析问题堆栈，并给出问题根因以及修复建议，协助开发者处理问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/fFxCKFZ1TAiEqmEUX-vegQ/zh-cn_image_0000002645091468.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1AA899BDA6A219029C42A195513F6FC22CDD8FDC13B21583A851062502A4450 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/-Ivr9O1pS1-hWR7ddqi-6A/zh-cn_image_0000002644931554.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=43E1CFB1756E1D6ED8BC1044F09230A66B3DDB8318922E3137884EF07873BF6A "点击放大")

### 修复建议与问题闭环

**修复建议**

故障详情页面会给到修复建议，开发者可以通过给出的建议优化代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/QfKqG1iKQ22XrmdvRfk9pw/zh-cn_image_0000002675091265.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F9FCC4097E318C7564CF008F97C762F9CD6DE73A98B0E2D3729375FA399EF65 "点击放大")

**问题闭环**

1. 修改问题之后，可以在分析页面的问题列表中，将对应的问题处标记已修复，并关注新版本的冻屏数据。
2. 对比修复前后的问题发生率，确认修复是否有效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/EcLhiUL6ReKaS1aPtveheQ/zh-cn_image_0000002675011421.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C03727104FC8AF15F758BEAE8985E9931F678E6695350A051B0B190973DE9D0 "点击放大")

**故障模式库**

故障模式库中会收录常见的应用冻屏事件，针对不同的冻屏事件提供最佳实践和修复方案，并提供案例库，收录冻屏问题案例和解决过程。开发者可以根据故障匹配到对应的案例，更方便高效的优化问题。

## 基于Operation Analyzer平台分析

Operation Analyzer平台是指DevEco Studio的Operation Analyzer插件。在DevEco Studio上可以通过此插件查看到应用对应的故障数据，数据和APMS平台上一致。

### Operation Analyzer平台入口

打开DevEco Studio后，在左侧可看到Operation Analyzer图标，点击后选择应用，再点击应用冻屏即可查看该类故障数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/RphDyTVVQd6ju8nCaYZrvw/zh-cn_image_0000002645091470.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=2506EA6964F62A57EA5661774404EF698404BDDDCBF2082552A4EC4F7C489D36 "点击放大")

如果左侧没有出现Operation Analyzer平台图标，也可通过上方导航栏的视图窗口进入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/avVDy5n8S0CBQkVmYuG3Ow/zh-cn_image_0000002644931558.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD13CA46E6F312620D1489303DF3DA167D01EF062E07F47F00B19D292E49D7BD "点击放大")

### 问题分析

**Operation Analyzer平台问题查看**

开发者可自定义筛选条件来筛选需要查看的问题，可点击功能列表下具体的问题进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/n6C5uZVWRvicFYKbozaD3w/zh-cn_image_0000002675091269.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=E37C98CDBE3E1B6076A9E8170919A9D82D22A8EAB5F970641C2B7BA635D88E89 "点击放大")

开发者也可以点击耗时函数列表，然后点击具体的耗时函数，进一步查看问题详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/lTdfa3kbRt2fvUE9XknQ-w/zh-cn_image_0000002675011423.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=84FDF4C3B8BC4AE9E62A10A2B5D8D7948E4FF84D323D56B2FBFC007E4BFF5456 "点击放大")

**Operation Analyzer平台问题详情**

平台的问题详情页同APMS平台功能相同，开发者可查看故障分析与修复建议排查问题。如果修复建议不能支撑解决问题，可进一步查看证据链、现场数据、采样栈日志进行具体分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/nXYlByRaQjaEupaXDV7OBw/zh-cn_image_0000002645091472.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECF2C0EE39B81DA6E35B3F41454E4FB91F3E0BED7A9E8047830C6319D56176FF "点击放大")

开发者也可以查看问题分布图表，定位问题高发的应用版本、设备型号与系统版本，辅助进一步分析。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/hD-0_clQRvStIgc6h_AqSg/zh-cn_image_0000002644931560.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=3879C1F189FE4E52043547CA2DCB166EF36374AC54AE481CF4BF4C9BC285A5C5 "点击放大")

**Operation Analyzer关联离线符号表**

Operation Analyzer平台提供了堆栈还原的能力，可以通过上传符号表（.so/.map/.json文件）完成堆栈还原，辅助分析问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/FYUgKSSdScm8MbU7dGu8kQ/zh-cn_image_0000002675091271.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=5632B9F81EA1187BC8F57EE43933B4CA4D30DA26AE0EEAE1824069416AAC0AEE "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/ci2T6exfTrKDPPXTgEo0Ug/zh-cn_image_0000002675011425.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B3193779D2FD3C70CDC6BE601331019218D238F3320711AA7BE1BCECBBB60B5 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/D3efTcigToCO0kBvZ_5jWA/zh-cn_image_0000002645091474.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD6BC9405DA9067BCC65D098EE7C54F8993C9628B7108715DC8267A7EB397CB6 "点击放大")

**Operation Analyzer关联代码**

堆栈还原后，Operation Analyzer平台可将故障处与项目代码相关联。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/7hafY4RjT2yG1B56rR3D_Q/zh-cn_image_0000002644931562.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=94CF17BBE7946B6FD3201BAAE3A53AE509D00EC4D78F7C566C45CDD7C484C01A "点击放大")

点击故障处可跳转到源码中对应的代码行，可辅助开发者更高效的定位问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/0WgN6BmpSbS5Pl64e-betw/zh-cn_image_0000002675091273.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4EE8CADB0F8269DD95BEDDE37B83031110C3BADF553CDC73E3B2413F6F0D986 "点击放大")

### 问题修复

Operation Analyzer平台会给出故障分析与修复建议，开发者可根据修复建议修复问题代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/_7_HGnOaROWqxGzEnyAXLw/zh-cn_image_0000002675011427.png?HW-CC-KV=V1&HW-CC-Date=20261201T092714Z&HW-CC-Expire=31536000000&HW-CC-Sign=E14501C039A7DDCA61BCC61BA1CF15591ABB3336FD7F8C399331274D0D5E2368 "点击放大")
