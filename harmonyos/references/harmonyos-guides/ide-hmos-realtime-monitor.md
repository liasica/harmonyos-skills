---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-realtime-monitor
title: 性能问题定界：实时监控
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > 使用Profiler进行性能调优 > 性能问题定界：实时监控
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:38+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:302eef851ee94d5e204afc84e866f54e929949c68ffeb3fd02202f89cdc13ae3
---

## 功能介绍

解决性能问题，首先对当前应用的运行情况以及设备的资源消耗进行监测，以初步确定可能存在的性能问题以及问题出现的位置。

DevEco Profiler提供实时监控（Realtime Monitor）能力，可以实时监控CPU占用、内存占用、实时帧率、GPU使用率，帮助开发者了解到当前应用具体运行情况和可能出现性能问题的热点区域。

## 实时监控面板和泳道介绍

### 面板整体介绍

整个实时监控页面从上到下，依次展示CPU占用、Memory（内存占用）、FPS（帧率）、GPU使用率等各个维度的数据，帮助您从多个维度来对比识别当前应用的性能热区。

界面左侧为实时数据展示区域，该区域的数据显示了每一项监测内容的瞬时值，并通过饼图或者仪表盘的形式让您更加直观地观察到各项数据的使用占比以及具体数值。界面右侧则是各项数据随着时间推移的变化趋势，通过不同的图像形式（直方图、柱状图、折线图等）来更加清晰的展示某一项资源在一段时间范围内的变化趋势，以帮助您快速判断性能热点区域。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/c8J5S6XWTFO2v1Rxg8_Huw/zh-cn_image_0000002798751192.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CE983B252CB29E48484A77AF85D8B166CA85FB7F2867F9267D0E4727BB88AE6 "单击放大")

### 泳道介绍

* CPU泳道：左侧饼图展示了当前时刻应用/元服务的CPU使用率、其他进程的CPU使用率以及空闲情况。右侧的泳道图则展示了时间窗内的整体CPU使用情况，其中绿色的部分代表系统中其他进程的CPU占用，蓝色部分则展示了当前应用/元服务的CPU占用情况。
* Memory泳道：左侧饼图展示了当前时刻应用/元服务的内存占用、其他进程的内存占用以及未使用的内存。右侧的泳道图则展示了时间窗内的整体内存使用情况，其中绿色的部分代表系统中其他进程的内存占用，蓝色部分则展示了当前应用/元服务的内存占用情况。
* FPS泳道：左侧仪表盘展示了当前设备屏幕的帧率瞬时值，红色、黄色、绿色区域则代表当前屏幕帧率是否达到理想状态。右侧柱状图则展示了每一次采集设备帧率时的数值。
* GPU泳道：左侧仪表盘展示了当前设备GPU使用率的瞬时值，右侧泳道则展示了时间窗内的整体GPU使用率。

## 实时监控常用操作

实时监控页面除了展示各个维度数据的瞬时值以及时间窗内的变化趋势之外，还提供了多种交互方式协助您更加便捷、快速、细致地分析您的数据。

* 启停控制

  点击会话区实时监控页面上的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/Wi8BBarMSSWuUV36Valgmw/zh-cn_image_0000002798591270.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=63821FA702E33F1A8761D3A907BF32C6293C4E3503C68330D9EE2C7FB12C414E)、![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/CIDLN86CRlCi_8qmUVOOiw/zh-cn_image_0000002827031159.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA8EAC632D525FC61D8C0AC389886CBCFA33EA2DD739AA26EB7D3A39B9D3939C)按钮来即时控制实时监控界面的录制状态。
* 详细数据展示

  将鼠标悬浮于所关心的泳道数据上时，界面上会出现当前时间点的时间标线以及含有当前时间点上泳道详细数据的Tooltips。更进一步，当您将鼠标悬浮于时间轴之上时，实时监控页面内的所有泳道均会以Tooltips展示出该时刻的数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/7pijA42KQjS1Qlb-QMxqzQ/zh-cn_image_0000002798591272.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=F29AD53707588F9A3C418116189F2139A34190169139D18B4A2C0D85EA889E46 "单击放大")

* 图例选择

  实时监控界面部分泳道内的图例均支持选择/反选来增加/去除泳道内这一数据的展示，内容改变后泳道内的数据会自动缩放以适应泳道的高度，能够更加专注地分析所关心的数据。

## 启动实时监控录制

1. [使用USB连接方式](ide-hmos-run-device.md)完成设备连接，并启动您想要监测的应用。
2. 通过如下两种方式打开Profiler：

   方式一：在鸿蒙电脑DevEco Studio图标右键，选择**调优**打开DevEco Profiler。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/KZTLsbcRQpyUpB0hd7F7wA/zh-cn_image_0000002827191113.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5290232191CF4B9947116E477D643CB2E94DE4F82FDD693264F15926D1834D4 "单击放大")

   方式二：打开DevEco Studio后，在菜单栏点击**运行** > **调优**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/3fzLqXkoSUKNnz5D8fikWg/zh-cn_image_0000002798591278.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=905F9F5CF2D503C401FCB45BE3556C394DF2B7E283F4A29B59553ED2A03CCEE2 "单击放大")
3. 选择待调优的设备、应用或进程，以及选择实时监控的模板后，点击右下角**立即开始**录制，或点击**打开文件**，导入历史数据。

   录制时若设备不止有一个主进程，还存在Extension或者Render进程，那么您需要再手动选择一个您想要监控的进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/7UNRoj-CTRCyuuLkkhY_8g/zh-cn_image_0000002798751190.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=642941AB672EF712A591E9DABAC6D4D0D30C2D99CC9E8DD4D66F848E18325298 "单击放大")
4. 在[数据区](ide-hmos-profiler-data.md#section8296319104115)点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/JqwtEXdFTR-gwKeMqXBrNQ/zh-cn_image_0000002827191119.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=033A4B027CB7ECB0FEE68B5A1598800117D4DF615B8D739E68EF8884B7466267)、![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/JA9sLiVUR7mdILJU9crptA/zh-cn_image_0000002798751194.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=03EB9E6E2B5D05D96AFC6920C45AD4297ECDBA73DD618F9104E5D70313CBF974)，开启/停止会话录制。
