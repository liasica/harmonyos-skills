---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-realtime-monitor
title: 性能问题定界：实时监控
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > 使用Profiler进行性能调优 > 性能问题定界：实时监控
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:49+08:00
doc_updated_at: 2026-12-17
content_hash: sha256:242cb7e2c0fbd66c80b0ddcfacbd245eea0aeac4945acd9c8b4804b9190cd76e
---

## 功能介绍

解决性能问题，首先对当前应用的运行情况以及设备的资源消耗进行监测，以初步确定可能存在的性能问题以及问题出现的位置。

DevEco Profiler提供实时监控（Realtime Monitor）能力，可以实时监控CPU占用、内存占用、实时帧率、GPU使用率，帮助开发者了解到当前应用具体运行情况和可能出现性能问题的热点区域。

## 实时监控面板和泳道介绍

### 面板整体介绍

整个实时监控页面从上到下，依次展示CPU占用、Memory（内存占用）、FPS（帧率）、GPU使用率等各个维度的数据，帮助您从多个维度来对比识别当前应用的性能热区。

界面左侧为实时数据展示区域，该区域的数据显示了每一项监测内容的瞬时值，并通过饼图或者仪表盘的形式让您更加直观地观察到各项数据的使用占比以及具体数值。界面右侧则是各项数据随着时间推移的变化趋势，通过不同的图像形式（直方图、柱状图、折线图等）来更加清晰的展示某一项资源在一段时间范围内的变化趋势，以帮助您快速判断性能热点区域。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/I4TqybE6RDS8LPfJ57eRBg/zh-cn_image_0000002838367025.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=47E57AACBE6B7797B7E2D62571F5C103E8A77C87CBA3673744D04A01D191840A "单击放大")

### 泳道介绍

* CPU泳道：左侧饼图展示了当前时刻应用/元服务的CPU使用率、其他进程的CPU使用率以及空闲情况。右侧的泳道图则展示了时间窗内的整体CPU使用情况，其中绿色的部分代表系统中其他进程的CPU占用，蓝色部分则展示了当前应用/元服务的CPU占用情况。
* Memory泳道：左侧饼图展示了当前时刻应用/元服务的内存占用、其他进程的内存占用以及未使用的内存。右侧的泳道图则展示了时间窗内的整体内存使用情况，其中绿色的部分代表系统中其他进程的内存占用，蓝色部分则展示了当前应用/元服务的内存占用情况。
* FPS泳道：左侧仪表盘展示了当前设备屏幕的帧率瞬时值，红色、黄色、绿色区域则代表当前屏幕帧率是否达到理想状态。右侧柱状图则展示了每一次采集设备帧率时的数值。
* GPU泳道：左侧仪表盘展示了当前设备GPU使用率的瞬时值，右侧泳道则展示了时间窗内的整体GPU使用率。

## 实时监控常用操作

实时监控页面除了展示各个维度数据的瞬时值以及时间窗内的变化趋势之外，还提供了多种交互方式协助您更加便捷、快速、细致地分析您的数据。

* 启停控制

  点击会话区实时监控页面上的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/T9-5cFfPRYiQHWlX-Kpnyg/zh-cn_image_0000002810327090.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=1279DA475EB57703C12F0E2DD81BF6AA196C33729C1439349CE420DC69B61692 "单击放大")、![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/r9-JJozdRCCiRyvJhGWUpw/zh-cn_image_0000002838447033.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=98BA5D77437954F9E6E6329F94F6125E01374CD5FFB887D520386DB956DF8CDF)按钮来即时控制实时监控界面的录制状态。
* 详细数据展示

  将鼠标悬浮于所关心的泳道数据上时，界面上会出现当前时间点的时间标线以及含有当前时间点上泳道详细数据的Tooltips。更进一步，当您将鼠标悬浮于时间轴之上时，实时监控页面内的所有泳道均会以Tooltips展示出该时刻的数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/MBa5y__uR_6XaVUmXxBIVg/zh-cn_image_0000002838367019.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=AED42A51B72E58FD61B97D11F1E2B7441C328E1FC5513DC23399B6C0309767EB "单击放大")

* 图例选择

  实时监控界面部分泳道内的图例均支持选择/反选来增加/去除泳道内这一数据的展示，内容改变后泳道内的数据会自动缩放以适应泳道的高度，能够更加专注地分析所关心的数据。

## 启动实时监控录制

为了能够正确地监测您的设备资源，首先您需要使用USB连接方式完成设备连接，然后通过DevEco Studio将您开发的应用安装到设备上。随后您可以通过如下步骤来查看应用的实时资源使用情况。

1. [使用本地真机](ide-hmos-run-device.md)完成设备连接，并启动您想要监测的应用。
2. [打开DevEco Profiler](ide-hmos-profiler-layout.md)。
3. 选择待调优的设备、应用或进程，以及选择实时监控的模板后，点击右下角**立即开始**录制，或点击**打开文件**，导入历史数据。

   录制时若设备不止有一个主进程，还存在Extension或者Render进程，那么您需要再手动选择一个您想要监控的进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/3aw_6bxJTt-TNuEzWZKLXg/zh-cn_image_0000002838447039.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB5DCCDED5249525DFAFD2F0DDC26C9A31276B97592F7D3C9AED574A0C1CFE3B "单击放大")
4. 在[数据区](ide-hmos-profiler-data.md#section8296319104115)点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/TRQIH3QcQ7O587SnpYFegQ/zh-cn_image_0000002810167110.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=D13C0D3139EF0D7316C343C6946B0B19E3B769E53A7206CF67EE87818738B3EC "单击放大")、![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/Cs3hH2TRQfCQNEL_ZJ4Ngw/zh-cn_image_0000002838447027.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCF575B507AE272CF639581040C0F2D10F12D7514EA5628D26553DE6FC56215B)，开启/停止会话录制。
