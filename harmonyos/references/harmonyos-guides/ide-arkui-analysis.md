---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-analysis
title: ArkUI分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 卡顿丢帧分析 > ArkUI分析
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:48+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:bf993e9a0eb52e38f74362ec5c17e5f05cfde95ab270037301b1336228152c05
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/ZhzclAFJQp2uDB71Jxmu-g/zh-cn_image_0000002810431408.png?HW-CC-KV=V1&HW-CC-Date=20261223T001548Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7E25D5C57179CCB34DA78BE5DA6C01565F31992CAA4AC8F71512E3605ACFF5C "单击放大")
3. **Details**详情区域可以查看按照时间线排序的组件详情，同时**More**区域展示以该组件为根节点的组件树信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/MNMMvDFlTTeQH7UMboYmVQ/zh-cn_image_0000002810431412.png?HW-CC-KV=V1&HW-CC-Date=20261223T001548Z&HW-CC-Expire=31536000000&HW-CC-Sign=F97267212097D8BC351B7C6D262882B3D3F68EB8ED09F5176ED3591EE07B55F1 "单击放大")
4. 点选ArkUI Component泳道中的条块，会打开**Slice Detail**区域，点击Slice Detail中的Name支持跳转至对应Process子泳道并选中trace信息，**More**区域展示以该组件为根节点的组件树信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/ULFnP8OrR82gNVn_6PAehw/zh-cn_image_0000002810591402.png?HW-CC-KV=V1&HW-CC-Date=20261223T001548Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CD67D7B1F0D1E82ABE4026366D499EEFA32260B038C4317D2261C9E85E4CB64 "单击放大")

   **说明** 

   由于隐私安全政策，已上架应用市场的应用不支持录制ArkUI Component泳道。

## 查看状态变量变化

1. 点击**ArkUI State**泳道，可在下方数据区查看录制过程中发生的状态变量变化。
   * **Summary**区域可查看状态变量名称、变化次数、状态变量类型、所属组件和所属类。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/XDYPWSndTr6cNUOAX3dUQg/zh-cn_image_0000002810431404.png?HW-CC-KV=V1&HW-CC-Date=20261223T001548Z&HW-CC-Expire=31536000000&HW-CC-Sign=641E6CBFC00443130862E60C9E4071FF3201320FEB57553AE7F7AB1911CF04A7 "单击放大")
   * **Current Value**区域以时间顺序展示状态变量变化，**Current Values**列展示变化后的值。选择**Current Value**中某一个数据，泳道区域将以虚线展示其时间位置，右侧**More**区域展示该状态变量影响的组件关联关系。打开页面下方的**Delivery Chain**开关，该状态变量影响的组件关联关系将以图形展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/yOJhnA5UQ6Ka8LOZ1FUoGQ/zh-cn_image_0000002838591321.png?HW-CC-KV=V1&HW-CC-Date=20261223T001548Z&HW-CC-Expire=31536000000&HW-CC-Sign=77BB9A6A668F33358B44BEF8A1BDC4D2886C7EC744349633A12CCE35F85D4816 "单击放大")
2. 定位到可能造成卡顿的状态变量变化时间点，框选对应时间段，选择**ArkUI Component**泳道查看对应组件刷新时间。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/2QehXtAkS2uknuXnNuaR9g/zh-cn_image_0000002838591323.png?HW-CC-KV=V1&HW-CC-Date=20261223T001548Z&HW-CC-Expire=31536000000&HW-CC-Sign=C14EFADB247C833B0009C140B9D99C2E1D92E3F84573ECD81BD81E41989FE553 "单击放大")

**说明** 

* 由于隐私安全政策，已上架应用市场的应用不支持录制ArkUI State泳道。
