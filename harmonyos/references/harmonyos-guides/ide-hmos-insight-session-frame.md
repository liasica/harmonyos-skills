---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-insight-session-frame
title: Frame分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > 卡顿丢帧分析 > Frame分析
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:55+08:00
doc_updated_at: 2026-12-17
content_hash: sha256:3fd154bcedb959841878d0c00196fce573263c19cad87dec0f500caaa0ed9b5b
---

## 功能介绍

开发应用或元服务过程中，如果发现有表单滑动不顺畅、页面交互延迟、动效不流畅等卡顿现象时，可以使用DevEco Profiler提供的Frame场景分析能力，录制卡顿过程中的关键数据并进行分析，从而识别出导致卡顿丢帧的原因。

Frame模板支持的泳道包括：User Events、Frame、ArkTS Callstack、Callstack、CPU Core、Process。本文介绍User Events、Frame、CPU Core、Process泳道，ArkTS Callstack、Callstack泳道的介绍请参考[基础耗时分析：Time分析](ide-hmos-insight-session-time.md)。

**说明** 

卡顿丢帧分析前，需创建Frame分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](ide-hmos-deep-recording.md)，或在会话区点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/W7i6213rTJmVg8Cw0uMHWQ/zh-cn_image_0000002810167094.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=917E41025653441F93582E23934C98658535EACE4283DA5EA760D2914886C950)图标，导入历史数据。

## 查看GPU使用情况

**Frame**泳道显示当前设备的GPU的使用率，将其展开，子泳道显示渲染服务（Render Service）侧帧数据和App侧帧数据。

在带有**RS Frame**和**App Frame**标签的泳道中，正常完成渲染的帧显示为绿色，出现卡顿的帧显示为红色。

**说明** 

* 一帧的绘制，一般需要由App侧提交渲染到Render Service侧，然后Render Service侧再提交给硬件进行合成渲染，因此App侧的帧和Render Service侧的帧存在关联的情况。并且可能多个APP侧的帧/同一APP侧的多个帧提交到同一个Render Service侧帧上，出现帧之间的一对多的关联情况。
* 一帧绘制的期望耗时，与fps的大小有关，一般情况下fps为60，对应的Vsync周期为16.6ms，即App侧/Render Service侧的帧耗时，一般需要在16.6ms以内。App侧帧/Render Service侧帧判断卡顿的标准为帧的实际结束时间晚于帧的期望结束时间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/Tg0_LmkeRh2mIOMX4ocNhA/zh-cn_image_0000002810167114.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD81835224F627C4474BD903088AFBE021DEF7BC287C5F62ACD4FE8E8F7B2128 "单击放大")

## 查看指定时间段内所有进程的Frame数据统计信息

1. 在时间轴上拖拽鼠标选定要查看的时间段。
2. 框选**Frame**主泳道。

   窗口下方的**Statistics**区域中会以进程为维度对选定时间段内的Frame信息进行统计，包括卡顿率、卡顿次数、最大连续卡顿次数、最大卡顿耗时、平均卡顿耗时以及平均正常耗时等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/yYZOJrW7Q5ylEp1s79rOng/zh-cn_image_0000002810327086.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=62CE1878D1E8D2549572B8827F8F54F4AAB9BE3D705418B4132B3316F83A8D6A "单击放大")
3. 点击**Statistics**列表中任一进程的跳转按钮，在**Frame List**区域将展现该进程对应的Frame列表。体现各帧的起始时间、总耗时、GPU耗时以及卡顿丢帧类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/JQ5T7N12S3Wqqp_jsee3Dw/zh-cn_image_0000002838367031.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B0F45DFDF4B732FB9F04476A4D9083A1AF30F8B6A6681C6B0BDF5E32623373E "单击放大")
4. 单击**Frame List**列表中任意一帧，右侧的**More**区域中会显示该帧更多关键信息。在获取该帧的预期起始时间、预期持续时间之外，您可以单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/ZBKlRSqVR5C6cjw9sUIo8Q/zh-cn_image_0000002838447059.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B5896D06E4D2F09A7567471B08A4CA2529A1E986CD68B46D448ADEBC39EAD21 "单击放大")跳转至关联的切片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/5EowixJ4RFKDejAZEAY43w/zh-cn_image_0000002838447043.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=91046F0B33D7937115177383045C3B78EB5EF9AADBE5A43D23359DEC938D28FC "单击放大")

## 查看指定时间段内指定进程的Frame数据统计信息

1. 在时间轴上拖拽鼠标选定要查看的时间段。
2. 展开**Frame**主泳道，选择要观察的带**App Frame**或带**RS Frame**标签的子泳道。

   窗口下方的**Details**区域中会显示选定时间段内的RS帧统计信息列表，体现各帧的起始时间、总耗时、GPU耗时以及卡顿丢帧类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/MLtFk-7zSxesH3ZvjT4QIA/zh-cn_image_0000002810167096.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CEBEEA065E596D2A6923E251719369C40690EA51F3F121A4935013E18265CAA "单击放大")
3. 单击列表中任意一帧，右侧的**More**区域中会显示该帧更多关键信息。在获取该帧的预期起始时间、预期持续时间之外，您可以单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/fiLktjk4TYeUzfhcZ_3XuA/zh-cn_image_0000002838367037.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=0303795BC914BF0D40312F766F39EE6DED612DF60B2175BF198D5C69B52F31EB "单击放大")跳转至关联的切片。

## 查看指定Frame信息

展开**Frame**主泳道，选择带**App Frame**或带**RS Fram****e**标签的子泳道，该泳道图区域上方是耗时最长的非UI函数，下方是UI主线程泳道。将鼠标悬浮在任意帧上，会冒泡显示该帧的Jank信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/GYF4BO4VT9aLwoPwe65IeQ/zh-cn_image_0000002838447029.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=82CF4FB4D6554221DB84450C55E9C09766FE598F3033989B9CCC2649B11553BF "单击放大")

窗口下方的**Frame**区域中会显示选定帧的关键信息，如VSync编号、开始时间、App应用侧持续时间、App应用侧业务逻辑耗时、Render Service侧持续时间、GPU持续时间、总持续时间、卡顿丢帧类型以及可能出现卡顿的原因等。在带**App Frame**标签的子泳道中，**Non UI**区域中会显示非UI耗时最大的函数，如开始时间、结束时间、持续时间，函数名等。

**说明** 

* 在选定观察对象后，DevEco Profiler会自动关联与其相关的切片，用箭头连接。
* 如果该帧是由于超出期望结束时间引起的，则显示两条线，对应期望开始时间（Expected Start）和期望结束时间（Expected End），用于关联分析同一时刻Trace或者函数采样信息。
* 卡顿丢帧类型（Jank Type）：No Jank（不卡顿）、AppDeadlineMissed（App侧的卡顿）、RenderDeadlineMissed（Render Service侧的卡顿）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/5tA5TSwxRPKeBc_gSJm3eA/zh-cn_image_0000002810327094.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA18C09C880F81D58DEED4DD401A696CE58491D2FDA0887D78F3751972B00014 "单击放大")

## 查看帧率统计信息

1. 展开**Frame**泳道，框选一段数据。
2. 带**App Frame**和**RS Frame**标签的子泳道会出现FPS标记，展示当前框选范围内的帧率统计信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/iluCyt1MR1ulMEH9ZEW6OQ/zh-cn_image_0000002838447021.jpg?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=997F19E0D7E1697E33708D9DDF7E48AF44B9EAADB6661970EA1EC10B643ACE83 "单击放大")
3. 在带**RS Frame**标签的子泳道中打开**筛选出ArkWeb数据**开关，筛选过滤出包含ArkWeb帧的数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/wdaACwHKS96JzOMFWM6H5w/zh-cn_image_0000002838367043.jpg?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=611C746F59D6D7357AD575352B62237647648F6C99B7C02CC53BF063C86416BC "单击放大")

## 查看屏幕帧率动态变化场景下丢帧和卡顿信息

Frame泳道下新增Lost Frames和Hitch Time子泳道，用于识别和优化卡顿和丢帧问题。

* Lost Frames子泳道：展示当前时间段内丢帧数。Lost Frames计算出的结果，六舍七入统计取整。
* Hitch Time子泳道：展示当前时间段内卡顿时长。计算方式为渲染前后两帧的间隔减去单帧耗时，若计算结果大于单帧耗时\*70%，则视为出现卡顿现象。

1. 创建Frame模板并录制会话，如存在卡顿和丢帧现象，会在**Lost Frames**和**Hitch Time**子泳道对应时间显示矩形图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/XogXB3JnQJSpKGU3THmfdg/zh-cn_image_0000002838367013.jpg?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0AB93A9E0C5EF85D2587BF0AE3AB3FE3354DB659C3741DC04CBF4AA285B96D0 "单击放大")
2. 鼠标悬浮到泳道图区域某一时间点，提示信息会显示该点所属时间段内的丢帧数以及卡顿时间。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/TRzzcn9xQna6bazv2kui_w/zh-cn_image_0000002810327074.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2B98B0A271F90A86BC8F74D3D4612B00FCD9E061B9BC9C06B318D95C34929BC "单击放大")

## 查看用户事件耗时

开发者在卡顿丢帧场景可通过User Events泳道查看用户事件，可查看用户事件开始时间、应用开始处理时间以及应用处理耗时等情况。

1. 选择**User Event****s**泳道，在时间轴上拖拽鼠标选定要查看的时间段。
2. 详情区列表给出录制时间段内用户事件详情，包括用户事件ID、事件开始时间Input Time、应用开始处理时间Processing Start、应用处理耗时Duration和事件类型User Event Type。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/O1iyV_ibTvCLSTcLMlvncA/zh-cn_image_0000002838367045.jpg?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE5332D53915236E2CF2E8FB066B0FCEBFE63D95C8465F83B082751E9477DBD6 "单击放大")
3. 点选User Events泳道中的条块，**Slice Detail**区域展示该事件的详情信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/8K8nTEXwQsmdY6O85Feiwg/zh-cn_image_0000002838447025.jpg?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E96C92CC89746254348B748505F2780D4C96461E27E2E3EFF35E5A5235E09E1 "单击放大")

## 查看各CPU使用情况

1. **CPU Core**泳道显示当前选择调优应用或元服务的CPU的使用率，在泳道右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/1HmBk9s_Td6gu-vXuuWuoA/zh-cn_image_0000002838367023.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F34B0B804A0ACD14B958AA95D615445E5383D1124ACE4C86F12F9E25B29DDDA)图标下拉列表中选择显示内容：
   * **Slice and Frequency**：每个子泳道包含时间片和频率两部分，时间片显示占用该CPU核心的进程、线程。
   * **Usage and Frequency**：每个子泳道包含CPU核心使用率和频率两部分。

   框选主泳道，可对所选时间段内的CPU使用情况进行汇总统计，可查询多时间片的进程维度统计信息、线程维度状态统计信息、线程状态统计信息、状态分类统计信息，以及所有时间片的数据统计信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/VomKzIJvS4qBZAzGM0Lshw/zh-cn_image_0000002838367015.jpg?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=260D607DF2740EBC11662350EFBDDE4D56BE58A643BA84B4B6A3BB63919F1828 "单击放大")
2. 将其展开，子泳道显示各CPU核心调度信息、各CPU核心频率信息以及各CPU核心使用率信息。

   **说明** 

   将鼠标悬浮在某时间片上时，能够置灰非同进程时间片，通过此方法可以确定时间片的关联性。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/Q_6iSyG1STaSdgk2c8LECg/zh-cn_image_0000002810167122.jpg?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=F37DAEF7F73F5415669B64A1F2100EF58C243BBCDB96CCFC8E6DAB9526033825 "单击放大")
3. 指定时间片，查看统计信息。
   * 单击某个运行状态的时间片，可查询这个时间片的基本运行信息及调度时延信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/QonAOf0HTnWUQafS97i3dg/zh-cn_image_0000002810327106.jpg?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A83D4D2BFE309FD89F9FE664A9BF716C5EAEF1B04E429CE499D1900B839310A "单击放大")
   * 框选多个时间片，则可查询多时间片的进程维度统计信息以及所有时间片的数据统计信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/FBkqJW_ITFeeDA25s_N14w/zh-cn_image_0000002838447057.jpg?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=90C995B3BE20821BD11F214693508214C87C0E967AE582343FDCF3A5AA6BFD63 "单击放大")
   * 开启**查看完整调度链**后，点击CPU时间片泳道的节点可以查看某一个CPU运行线程的完整唤醒调度链。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/MkJkee9WQl2jb6r-_gTHXQ/zh-cn_image_0000002838367011.jpg?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBF6CB4289B36D8057DBB878A1A3146ABD9C0585068182ADB18A14A35C5803FA "单击放大")

## 查询进程详情

进程泳道显示进程对各CPU核心的占用情况。展开进程泳道，显示进程下的线程列表以及线程的运行状态。

* 单击运行状态的时间片，显示线程在该片段的运行详情，包括起始时间、持续时长、运行状态、所属进程，支持跳转到上个或者下个线程运行状态，支持跳转到唤醒线程状态等。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/CSbvqSfUTGa1_Pn91YRR0Q/zh-cn_image_0000002838367047.jpg?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=26F997D9AFF047DD95175DA7B60741EB07115A4BEEB686EAA713BB957E06E76E "单击放大")
* 框选Thread泳道中多个运行状态的时间片，可查看此时间段内的不同运行状态的线程的统计信息，包括总耗时时长、最大耗时、最小耗时、平均耗时、处于当前状态的线程数量以及线程中的中载和重载数据统计。

  **说明** 

  中载、重载数据每100ms做一次统计，24ms < Running时长 ≤ 48ms 记为中载，Running时长大于48ms记为重载。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/QHuV3EA7Q9er5sF3VHphEA/zh-cn_image_0000002838367009.jpg?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=C755A54DD172B0D16D19605222245F00FC639784693D088F6B977C3A4574598B "单击放大")
* 框选应用进程Process主泳道，可查看此时间段内该进程下的线程并行度统计信息。并行度数据每100ms做一次统计，可以查看100ms内运行的总线程数量、各线程数并行的总时间和并行度。点选某一行，可以查看对应线程编号和运行时间段。

  **说明** 

  并行度（Parallelism）取值范围是[1, cpu核数]，数值越小代表并行度越低。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/a6PIN63RRJ6X3FmzephdYg/zh-cn_image_0000002838367041.jpg?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=7138A40D577F04A7C8F220FBCE4F7217A73C506D64AA75AE71D141E781AE3257 "单击放大")

## 查看Trace详情

当存在Trace任务时，可在对应的线程泳道查看到当前线程已触发的Trace任务层叠图。选择待查询的Trace。

* 点选泳道中的Trace片段，可查看单个Trace详情，包括名称、起始时间、持续时长、深度等。

  **说明** 

  + 如果用户对线程进行了自定义打点，在此处亦可查看到对应的User Trace打点信息。
  + 从所在线程名称可分辨当前Trace的类型，系统Trace对应的线程名称为“线程名+线程号”，User Trace对应的线程名称为“打点任务名”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/YbElpS46RZqo7nIZ78UXNQ/zh-cn_image_0000002838367035.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=602E22FEDDADA2B08CC3A2339689C5F1D6B7D3A0C1B8845040EE00578AFF6EE7 "单击放大")
* 框选多个Trace片段，可查看到Trace统计信息列表，包括Trace名称、此类Trace的总耗时、单个Trace的平均耗时、以及该时间段内该类Trace的触发次数等。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/812TP9V6S6KFtpXBqmmQHw/zh-cn_image_0000002810327082.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB89D1E2FA36282B28C53F6DAFA519D6D7163EF5909E87F14C0BF85566BE9A70 "单击放大")
