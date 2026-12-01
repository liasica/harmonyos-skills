---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-analysis
title: ArkUI分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 卡顿丢帧分析 > ArkUI分析
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:24+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:8848a569d98caffcf43681bead4902161a19be51a6673166013b533262891138
---

## 功能介绍

ArkUI模板用于定位由于组件耗时、页面布局、状态变量更新导致的卡顿问题。常见场景包含：布局嵌套过多引起的性能问题；数据结构设计不合理，应用使用一个较大的Object，在更新时，只更新某些属性，导致其他没变化的属性也会更新，产生冗余刷新；父组件中的子组件重复绑定同一个状态变量进行更新；未正确使用装饰器，如错误使用@Prop传递一个大的对象进行深度拷贝等。

ArkUI模板支持的泳道包括：APP Frame、ArkUI Component、ArkUI State、ArkTS Callstack、Callstack、CPU Core、Process。本文介绍ArkUI Component、ArkUI State泳道，其他泳道的详细信息请参考对应模板内容。

* APP Frame泳道的介绍请参考[Frame分析](ide-insight-session-frame.md)。
* ArkTS Callstack、Callstack泳道的介绍请参考[基础耗时：Time分析](ide-insight-session-time.md)。
* CPU Core、Process泳道的介绍请参考[CPU活动分析](ide-insight-session-cpu.md)。

**说明** 

任务分析前，需创建ArkUI分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](deep-recording.md)，或在[会话区](ide-profiler-session.md)选择**Open File**，导入历史数据。

## 查看组件绘制耗时

开发者通过**ArkUI Component**泳道可以直观感知组件绘制频率、耗时等统计情况。

1. 在时间轴上拖拽鼠标选定要查看的时间段。
2. **Summary**区域展示录制时段内自定义组件以及系统组件的绘制统计情况，包括绘制次数、总耗时、最小耗时、平均耗时、最大耗时、耗时标准差。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/ehWYAgDiTzqIXsEgFakbpw/zh-cn_image_0000002821742519.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4A9448D0E16E77C2E6E0943EE7E02B441FD94CFF0D16F7F84EA975D0DC73A4C "点击放大")
3. **Details**详情区域可以查看按照时间线排序的组件详情，同时**More**区域展示以该组件为根节点的组件树信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/ADVKEwFYQ5ywdiVapxiypw/zh-cn_image_0000002792862602.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DD8760951D8850696171742CF53C01DAE983E23EB8C713CE389C08E1BB0FAD2 "点击放大")
4. 点选ArkUI Component泳道中的条块，会打开**Slice Detail**区域，点击Slice Detail中的Name支持跳转至对应Process子泳道并选中trace信息，**More**区域展示以该组件为根节点的组件树信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/qnYXDiEcTIWssF-mSdDvOQ/zh-cn_image_0000002792862604.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3468D864BB1E88BC0B0F14D250317C20EA4DBF38FA6B0AD11FF7741AA9CBA73 "点击放大")

   **说明** 

   由于隐私安全政策，已上架应用市场的应用不支持录制ArkUI Component泳道。

## 查看状态变量变化

1. 点击**ArkUI State**泳道，可在下方数据区查看录制过程中发生的状态变量变化。
   * **Summary**区域可查看状态变量名称、变化次数、状态变量类型、所属组件和所属类。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/Yo5kYYMeRmObzKap-0bG9w/zh-cn_image_0000002793022574.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FB15419A24966884DF714807498E6EF53C02B0D10CCFDCE7ABC18F573954438 "点击放大")
   * **Current Value**区域以时间顺序展示状态变量变化，**Current Values**列展示变化后的值。选择**Current Value**中某一个数据，泳道区域将以虚线展示其时间位置，右侧**More**区域展示该状态变量影响的组件关联关系。打开页面下方的**Delivery Chain**开关，该状态变量影响的组件关联关系将以图形展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/gx-OC6u2R0CDai_C6ZR_sg/zh-cn_image_0000002793022580.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=347C700B72577B5A65215932B79C8A3E858135298AC8F75253DD071C24BD043C "点击放大")
2. 定位到可能造成卡顿的状态变量变化时间点，框选对应时间段，选择**ArkUI Component**泳道查看对应组件刷新时间。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/HGNTLxRaTHmKIO9v4M5oEQ/zh-cn_image_0000002821822515.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEED31AB0A72B04D447C769D7AF5B2E23F02042DA1CD6B7A3119DC5704B0C3DB "点击放大")

**说明** 

* 由于隐私安全政策，已上架应用市场的应用不支持录制ArkUI State泳道。
