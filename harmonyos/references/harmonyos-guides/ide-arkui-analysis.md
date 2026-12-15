---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-analysis
title: ArkUI分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 卡顿丢帧分析 > ArkUI分析
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:53+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:3e4052f5dc58a9690690a03a2be144089e61882d7982e7fa4bdac8c4e969c103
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/m83DzMioTuOWuzygFg28BA/zh-cn_image_0000002821742519.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E87C4FACFCE45CD3C3EAA6A1B43BFE9258EC7D6FC091C1939D81A95520DD509 "单击放大")
3. **Details**详情区域可以查看按照时间线排序的组件详情，同时**More**区域展示以该组件为根节点的组件树信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/LVWtv70OT_CNZCS6jRrkqQ/zh-cn_image_0000002792862602.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=C23F0700BDBB9C91A35B32511038A20FB39EA3C34390243BD404B6E8AAA400AB "单击放大")
4. 点选ArkUI Component泳道中的条块，会打开**Slice Detail**区域，点击Slice Detail中的Name支持跳转至对应Process子泳道并选中trace信息，**More**区域展示以该组件为根节点的组件树信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/4mBfYRbBRjCU-Fd1CG5JKQ/zh-cn_image_0000002792862604.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=57BF3FB5E09E0B119E238FD80AF72D376654E4EB8DFF97292780AA70A6F1214B "单击放大")

   **说明** 

   由于隐私安全政策，已上架应用市场的应用不支持录制ArkUI Component泳道。

## 查看状态变量变化

1. 点击**ArkUI State**泳道，可在下方数据区查看录制过程中发生的状态变量变化。
   * **Summary**区域可查看状态变量名称、变化次数、状态变量类型、所属组件和所属类。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/GHtI4zjASw6ioLyZpbeqEQ/zh-cn_image_0000002793022574.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5650069BCE4EE8478534EE5DA437A281938CB4535166A60659864F4CBB0EEAF "单击放大")
   * **Current Value**区域以时间顺序展示状态变量变化，**Current Values**列展示变化后的值。选择**Current Value**中某一个数据，泳道区域将以虚线展示其时间位置，右侧**More**区域展示该状态变量影响的组件关联关系。打开页面下方的**Delivery Chain**开关，该状态变量影响的组件关联关系将以图形展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/hAJU5ijXTFewvL7Kp7vDoQ/zh-cn_image_0000002793022580.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=E41CC1286E658BA415558F4E580E8C6C596A99941EA74B77C8E10C9ED631BF8A "单击放大")
2. 定位到可能造成卡顿的状态变量变化时间点，框选对应时间段，选择**ArkUI Component**泳道查看对应组件刷新时间。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/xzHgvFdHTgSvTAaXb1Rw1w/zh-cn_image_0000002821822515.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=475D53FFB929D3FE23806AF9FD7566E499E162D349DA9D934EE1E530605F34C5 "单击放大")

**说明** 

* 由于隐私安全政策，已上架应用市场的应用不支持录制ArkUI State泳道。
