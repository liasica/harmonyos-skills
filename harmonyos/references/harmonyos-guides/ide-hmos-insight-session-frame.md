---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-insight-session-frame
title: Frame分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > 卡顿丢帧分析 > Frame分析
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:07+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:00ea7397601cafcf12e7052343f0316f9add347c4ebcd4295a9f8a26fae1f2c3
---

## 功能介绍

开发应用或元服务过程中，如果发现有表单滑动不顺畅、页面交互延迟、动效不流畅等卡顿现象时，可以使用DevEco Profiler提供的Frame场景分析能力，录制卡顿过程中的关键数据并进行分析，从而识别出导致卡顿丢帧的原因。

Frame模板支持的泳道包括：Frame、Callstack、CPU Core、Process。本文介绍Frame、CPU Core、Process泳道，Callstack泳道的介绍请参考[基础耗时分析：Time分析](ide-hmos-insight-session-time.md)。

**说明** 

卡顿丢帧分析前，需创建Frame分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](ide-hmos-deep-recording.md)，或在会话区点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/l5aPY1Z4SmqlCenQCsewoA/zh-cn_image_0000002827031103.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A30D6A3525B6344D11B0639B17F02EE85D66AE19F642BD9AE73085464620A8E)图标，导入历史数据。

## 查看GPU使用情况

**Frame**泳道显示当前设备的GPU的使用率，将其展开，子泳道显示渲染服务（Render Service）侧帧数据和App侧帧数据。

在带有**RS Frame**和**App Frame**标签的泳道中，正常完成渲染的帧显示为绿色，出现卡顿的帧显示为红色。

**说明** 

* 一帧的绘制，一般需要由App侧提交渲染到Render Service侧，然后Render Service侧再提交给硬件进行合成渲染，因此App侧的帧和Render Service侧的帧存在关联的情况。并且可能多个APP侧的帧/同一APP侧的多个帧提交到同一个Render Service侧帧上，出现帧之间的一对多的关联情况。
* 一帧绘制的期望耗时，与fps的大小有关，一般情况下fps为60，对应的Vsync周期为16.6ms，即App侧/Render Service侧的帧耗时，一般需要在16.6ms以内。App侧帧/Render Service侧帧判断卡顿的标准为帧的实际结束时间晚于帧的期望结束时间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/u4Zdg7_fRwCnwVCD_szU5w/zh-cn_image_0000002798591220.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=03705478F9F62BA9B844ABAB40CD667CF56CEA5719EFA996CFACF60C76FEBB32 "单击放大")

## 查看指定时间段内所有进程的Frame数据统计信息

1. 在时间轴上拖拽鼠标选定要查看的时间段。
2. 框选**Frame**主泳道。

   窗口下方的**Statistics**区域中会以进程为维度对选定时间段内的Frame信息进行统计，包括卡顿率、卡顿次数、最大连续卡顿次数、最大卡顿耗时、平均卡顿耗时以及平均正常耗时等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/182vtVUJRKiYfIP4rNsu3A/zh-cn_image_0000002827031107.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=F102DE8B13FFCAE79195B178D2A2CE46F3C06D9A937A095149CA8E3DA7E73F81 "单击放大")
3. 点击**Statistics**列表中任一进程的跳转按钮，在**Frame List**区域将展现该进程对应的Frame列表。体现各帧的起始时间、总耗时、GPU耗时以及卡顿丢帧类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/Md1BhIOfQgWZCDpDtqPSMg/zh-cn_image_0000002827191071.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=53DDAABBF3593DEA9059E75497D1A33E651DF2E190F1B6138559BF1E5F2B30E9 "单击放大")
4. 单击**Frame List**列表中任意一帧，右侧的**More**区域中会显示该帧更多关键信息。在获取该帧的预期起始时间、预期持续时间之外，您可以单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/Xrur0oZLTjGXs_caEijJcg/zh-cn_image_0000002827191055.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=84A86B1E115ACBCB3791813347AE6E03BE0E2958872FDDDF39FFC7DEA702675F)跳转至关联的切片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/Cir5J2uJS7eYXi5yPxUKoA/zh-cn_image_0000002827031113.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6C0EBB04E17798101701DD3B60E4F2F678FAE3C85718A551554E96D30A62EDF "单击放大")

## 查看指定时间段内指定进程的Frame数据统计信息

1. 在时间轴上拖拽鼠标选定要查看的时间段。
2. 展开**Frame**主泳道，选择要观察的带**App Frame**或带**RS Frame**标签的子泳道。

   窗口下方的**Details**区域中会显示选定时间段内的RS帧统计信息列表，体现各帧的起始时间、总耗时、GPU耗时以及卡顿丢帧类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/ebqqmuv5SvCUV6TTC-_uYw/zh-cn_image_0000002798591230.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=A639A43FDC2DA8B5EC73E1FD2980CDE2C9EF1A77CC0FBC9D64E5D1E1B97F2E3D "单击放大")
3. 单击列表中任意一帧，右侧的**More**区域中会显示该帧更多关键信息。在获取该帧的预期起始时间、预期持续时间之外，您可以单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/1HNAWCwMSDOrK1qyvMXDJQ/zh-cn_image_0000002827031123.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=E07CF8BF507650AE6040AC73D71BB60634339B9698EE18DC7BFE6B4788156683 "单击放大")跳转至关联的切片。

## 查看指定Frame信息

展开**Frame**主泳道，选择带**App Frame**或带**RS Fram****e**标签的子泳道，该泳道图区域上方是耗时最长的非UI函数，下方是UI主线程泳道。将鼠标悬浮在任意帧上，会冒泡显示该帧的Jank信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/qpy-S2QwSoWaniP96TgI_w/zh-cn_image_0000002827191057.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AA7E5B9EE32E4F100D2DA2DE3CAE7C8A3A34B1CDA94C1C98D3C7A9428741D89 "单击放大")

窗口下方的**Frame**区域中会显示选定帧的关键信息，如VSync编号、开始时间、App应用侧持续时间、App应用侧业务逻辑耗时、Render Service侧持续时间、GPU持续时间、总持续时间、卡顿丢帧类型以及可能出现卡顿的原因等。在带**App Frame**标签的子泳道中，**Non UI**区域中会显示非UI耗时最大的函数，如开始时间、结束时间、持续时间，函数名等。

**说明** 

* 在选定观察对象后，DevEco Profiler会自动关联与其相关的切片，用箭头连接。
* 如果该帧是由于超出期望结束时间引起的，则显示两条线，对应期望开始时间（Expected Start）和期望结束时间（Expected End），用于关联分析同一时刻Trace或者函数采样信息。
* 卡顿丢帧类型（Jank Type）：No Jank（不卡顿）、AppDeadlineMissed（App侧的卡顿）、RenderDeadlineMissed（Render Service侧的卡顿）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/KWKi4t0kTlij1mbVgs1H_g/zh-cn_image_0000002798591226.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=0761AA146E183D3555ECF5892948879496F28AAF2CF9091F4F9F9B425CE78A4D "单击放大")

## 查看帧率统计信息

1. 展开**Frame**泳道，框选一段数据。
2. 带**App Frame**和**RS Frame**标签的子泳道会出现FPS标记，展示当前框选范围内的帧率统计信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/rbGAaNbtTsKGJjPM_oIGag/zh-cn_image_0000002798591236.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7EF435DBC72037BADFAEB4826FE60E7D4C73AE246AEE49B1E50E8307CBD1FD9 "单击放大")
3. 在带**RS Frame**标签的子泳道中打开**筛选出ArkWeb数据**开关，筛选过滤出包含ArkWeb帧的数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/Ej5hasAjSuCAyCohdTlJYQ/zh-cn_image_0000002827031109.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BC3E986A4D9879D48E7895ABA8488954C9D749174940C7E88986EDC5FE6B6C0 "单击放大")

## 查看各CPU使用情况

1. **CPU Core**泳道显示当前选择调优应用或元服务的CPU的使用率，在泳道右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/d05qEWz3S3OOOkb7OCg9Wg/zh-cn_image_0000002798591218.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=F14A0103251593F782062566A766C9AD6D75B4E38EF69FB50438ADF777C3A001)图标下拉列表中选择显示内容：
   * **Slice and Frequency**：每个子泳道包含时间片和频率两部分，时间片显示占用该CPU核心的进程、线程。
   * **Usage and Frequency**：每个子泳道包含CPU核心使用率和频率两部分。

   框选主泳道，可对所选时间段内的CPU使用情况进行汇总统计，可查询多时间片的进程维度统计信息、线程维度状态统计信息、线程状态统计信息、状态分类统计信息，以及所有时间片的数据统计信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/KEnh0JNXTmiWCfD_HEnp_g/zh-cn_image_0000002798591224.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBC5715169990A6BCD0B6C2C591012F025C6159C7619F8D31E39B40162762FF4 "单击放大")
2. 将其展开，子泳道显示各CPU核心调度信息、各CPU核心频率信息以及各CPU核心使用率信息。

   **说明** 

   将鼠标悬浮在某时间片上时，能够置灰非同进程时间片，通过此方法可以确定时间片的关联性。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/XUk5jd9QTKOt19Engeei7g/zh-cn_image_0000002798591228.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B981C41BB35D8D09C0657E5072A8B5EC12C6F3BBE9F1EC37C03488E8979FD54 "单击放大")
3. 指定时间片，查看统计信息。
   * 单击某个运行状态的时间片，可查询这个时间片的基本运行信息及调度时延信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/tZm-lfJoS1Glo-JxddPKqw/zh-cn_image_0000002798751130.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF9DD888FF5246D5B46E9FFBE300D234C5206796A755D14D13573862F4475F8B "单击放大")
   * 框选多个时间片，则可查询多时间片的进程维度统计信息以及所有时间片的数据统计信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/8eZ8BfU-TgK7h_kv1tm7wg/zh-cn_image_0000002798751150.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F54F25C2EA3083C69119E06E341F676A8A40F99FBC65E3FFA4719A8B12A5CDE "单击放大")
   * 开启**查看完整调度链**后，点击CPU时间片泳道的节点可以查看某一个CPU运行线程的完整唤醒调度链。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/nk37DIXBTxS2z6kInGYtsA/zh-cn_image_0000002827191075.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B077CC73A99499137C0CBAB88B6E5D55276C9ACF44AE137FD52920FD2E0B594 "单击放大")

## 查询进程详情

进程泳道显示进程对各CPU核心的占用情况。展开进程泳道，显示进程下的线程列表以及线程的运行状态。

* 单击运行状态的时间片，显示线程在该片段的运行详情，包括起始时间、持续时长、运行状态、所属进程，支持跳转到上个或者下个线程运行状态，支持跳转到唤醒线程状态等。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/Xjy2aV-lQuuus_qJ9-ExbA/zh-cn_image_0000002827031115.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADA7044704C9BD27ACA0220918AB74AE4D23713CEF0A0CF645FD27F700F145DF "单击放大")
* 框选Thread泳道中多个运行状态的时间片，可查看此时间段内的不同运行状态的线程的统计信息，包括总耗时时长、最大耗时、最小耗时、平均耗时、处于当前状态的线程数量以及线程中的中载和重载数据统计。

  **说明** 

  中载、重载数据每100ms做一次统计，24ms < Running时长 ≤ 48ms 记为中载，Running时长大于48ms记为重载。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/PDT01G6AThSxswwmQMkAzQ/zh-cn_image_0000002798591216.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7C85FEDCD772B3264A38499C115402E98C2898F22EEEFDA76D5403A1F67A4A8 "单击放大")
* 框选应用进程Process主泳道，可查看此时间段内该进程下的线程并行度统计信息。并行度数据每100ms做一次统计，可以查看100ms内运行的总线程数量、各线程数并行的总时间和并行度。点选某一行，可以查看对应线程编号和运行时间段。

  **说明** 

  并行度（Parallelism）取值范围是[1, cpu核数]，数值越小代表并行度越低。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/ptmdlJ7xSs6a8gOGMLZK8g/zh-cn_image_0000002827031111.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A34271FE938DD0EF88FAB27997C059B7559F87B3A8E113F63A9189065017AD9 "单击放大")

## 查看Trace详情

当存在Trace任务时，可在对应的线程泳道查看到当前线程已触发的Trace任务层叠图。选择待查询的Trace。

* 点选泳道中的Trace片段，可查看单个Trace详情，包括名称、起始时间、持续时长、深度等。

  **说明** 

  + 如果用户对线程进行了自定义打点，在此处亦可查看到对应的User Trace打点信息。
  + 从所在线程名称可分辨当前Trace的类型，系统Trace对应的线程名称为“线程名+线程号”，User Trace对应的线程名称为“打点任务名”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/khv6rB76RUGarQuNSP9ZtA/zh-cn_image_0000002827031105.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=05243A8EF33F158FDD3D34E6662B6E6BAE9ED61C30290D8CC791387E89387D22 "单击放大")
* 框选多个Trace片段，可查看到Trace统计信息列表，包括Trace名称、此类Trace的总耗时、单个Trace的平均耗时、以及该时间段内该类Trace的触发次数等。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/sazj90cgRti07_jl-Rklvg/zh-cn_image_0000002798751148.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=99FC839C6855D1683A02019FA51C083636E05CCA66C726AEEDE40B84CAFD4018 "单击放大")
