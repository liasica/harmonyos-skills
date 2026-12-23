---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-insight-session-frame
title: Frame分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > 卡顿丢帧分析 > Frame分析
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:59+08:00
doc_updated_at: 2026-12-17
content_hash: sha256:75d51da5035c6fa36529a2af2486c870f1519a1be6393986662272717c99c3e3
---

## 功能介绍

开发应用或元服务过程中，如果发现有表单滑动不顺畅、页面交互延迟、动效不流畅等卡顿现象时，可以使用DevEco Profiler提供的Frame场景分析能力，录制卡顿过程中的关键数据并进行分析，从而识别出导致卡顿丢帧的原因。

Frame模板支持的泳道包括：User Events、Frame、ArkTS Callstack、Callstack、CPU Core、Process。本文介绍User Events、Frame、CPU Core、Process泳道，ArkTS Callstack、Callstack泳道的介绍请参考[基础耗时分析：Time分析](ide-hmos-insight-session-time.md)。

**说明** 

卡顿丢帧分析前，需创建Frame分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](ide-hmos-deep-recording.md)，或在会话区点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/6IYXfA1QTGuLd8vbkEG18Q/zh-cn_image_0000002810167094.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=853BEE6B567AD6E8393B8FF1CBC50368C8F8839BB2307A54D435701DBB1BCEDA)图标，导入历史数据。

## 查看GPU使用情况

**Frame**泳道显示当前设备的GPU的使用率，将其展开，子泳道显示渲染服务（Render Service）侧帧数据和App侧帧数据。

在带有**RS Frame**和**App Frame**标签的泳道中，正常完成渲染的帧显示为绿色，出现卡顿的帧显示为红色。

**说明** 

* 一帧的绘制，一般需要由App侧提交渲染到Render Service侧，然后Render Service侧再提交给硬件进行合成渲染，因此App侧的帧和Render Service侧的帧存在关联的情况。并且可能多个APP侧的帧/同一APP侧的多个帧提交到同一个Render Service侧帧上，出现帧之间的一对多的关联情况。
* 一帧绘制的期望耗时，与fps的大小有关，一般情况下fps为60，对应的Vsync周期为16.6ms，即App侧/Render Service侧的帧耗时，一般需要在16.6ms以内。App侧帧/Render Service侧帧判断卡顿的标准为帧的实际结束时间晚于帧的期望结束时间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/hSb3ffxdRzOcse4l5CjP_Q/zh-cn_image_0000002810167114.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=B467AD7F88B24DDFD7D6D8EA16E80F67EE82E8919411540D3A2EE810F44526AB "单击放大")

## 查看指定时间段内所有进程的Frame数据统计信息

1. 在时间轴上拖拽鼠标选定要查看的时间段。
2. 框选**Frame**主泳道。

   窗口下方的**Statistics**区域中会以进程为维度对选定时间段内的Frame信息进行统计，包括卡顿率、卡顿次数、最大连续卡顿次数、最大卡顿耗时、平均卡顿耗时以及平均正常耗时等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/YAKm-Od6QN6vqmt974ux7g/zh-cn_image_0000002810327086.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA8FD202EA2560BAD8862547EA5576CE7EE3AEED643B2785B1BE37F967ECC05C "单击放大")
3. 点击**Statistics**列表中任一进程的跳转按钮，在**Frame List**区域将展现该进程对应的Frame列表。体现各帧的起始时间、总耗时、GPU耗时以及卡顿丢帧类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/xSXxzfHnSairZH7Qc4d_wg/zh-cn_image_0000002838367031.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=19F9B60678B3627269E04A333902BDF90A96EB2EAB3F325326CA4F47075B1B3A "单击放大")
4. 单击**Frame List**列表中任意一帧，右侧的**More**区域中会显示该帧更多关键信息。在获取该帧的预期起始时间、预期持续时间之外，您可以单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/EI2RBJ4oSpiwpbURZ-vUEQ/zh-cn_image_0000002838447059.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=9823CE170A0D21D4E728699B538480CC8D9A488F96D23100D7D3207CC8B61CF6 "单击放大")跳转至关联的切片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/z8zl8wDDRBqxZ0pqVIGgWg/zh-cn_image_0000002838447043.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=B552257C2DAB383EB1867E9942489F850EA2796AFDF6C737047CD8A823C4148C "单击放大")

## 查看指定时间段内指定进程的Frame数据统计信息

1. 在时间轴上拖拽鼠标选定要查看的时间段。
2. 展开**Frame**主泳道，选择要观察的带**App Frame**或带**RS Frame**标签的子泳道。

   窗口下方的**Details**区域中会显示选定时间段内的RS帧统计信息列表，体现各帧的起始时间、总耗时、GPU耗时以及卡顿丢帧类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/KE_onIw5RRuQT74G4DWk3Q/zh-cn_image_0000002810167096.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=79B037154FD5144E4091052F891B13E1771E14A88F9684E720A945385A694676 "单击放大")
3. 单击列表中任意一帧，右侧的**More**区域中会显示该帧更多关键信息。在获取该帧的预期起始时间、预期持续时间之外，您可以单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/kweZq4DsQTmjD7-28NNvqw/zh-cn_image_0000002838367037.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACF58B550F34C6C12CD71619335261644DB1F009E0BF3912070FA46B969BB4EA "单击放大")跳转至关联的切片。

## 查看指定Frame信息

展开**Frame**主泳道，选择带**App Frame**或带**RS Fram****e**标签的子泳道，该泳道图区域上方是耗时最长的非UI函数，下方是UI主线程泳道。将鼠标悬浮在任意帧上，会冒泡显示该帧的Jank信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/VM7lDmAcQOqZ831cTwLriQ/zh-cn_image_0000002838447029.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=35C96F9C078E5700E7158C01224B433A3FDE0F80F2ACC10FB2509397E4462B33 "单击放大")

窗口下方的**Frame**区域中会显示选定帧的关键信息，如VSync编号、开始时间、App应用侧持续时间、App应用侧业务逻辑耗时、Render Service侧持续时间、GPU持续时间、总持续时间、卡顿丢帧类型以及可能出现卡顿的原因等。在带**App Frame**标签的子泳道中，**Non UI**区域中会显示非UI耗时最大的函数，如开始时间、结束时间、持续时间，函数名等。

**说明** 

* 在选定观察对象后，DevEco Profiler会自动关联与其相关的切片，用箭头连接。
* 如果该帧是由于超出期望结束时间引起的，则显示两条线，对应期望开始时间（Expected Start）和期望结束时间（Expected End），用于关联分析同一时刻Trace或者函数采样信息。
* 卡顿丢帧类型（Jank Type）：No Jank（不卡顿）、AppDeadlineMissed（App侧的卡顿）、RenderDeadlineMissed（Render Service侧的卡顿）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/hAKxsoOYRdO_iyfAOkC8rQ/zh-cn_image_0000002810327094.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA1B511D2C34740BD1CDE6ABF87C3F439A115A408E9D6EEBC0A01DF857F0033A "单击放大")

## 查看帧率统计信息

1. 展开**Frame**泳道，框选一段数据。
2. 带**App Frame**和**RS Frame**标签的子泳道会出现FPS标记，展示当前框选范围内的帧率统计信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/vxCwjOQfTbmF1-hQAliPRQ/zh-cn_image_0000002838447021.jpg?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=2100740FA371ED1CF427FA6214D2B42634474D68852159E1939CEC72A8F3727E "单击放大")
3. 在带**RS Frame**标签的子泳道中打开**筛选出ArkWeb数据**开关，筛选过滤出包含ArkWeb帧的数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/QhfyoRLVT86sae3V_Ym_vA/zh-cn_image_0000002838367043.jpg?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=177A711AE47339B789960A27EF809E90884535FA12FA1DD8B1BC92A7035E8837 "单击放大")

## 查看屏幕帧率动态变化场景下丢帧和卡顿信息

Frame泳道下新增Lost Frames和Hitch Time子泳道，用于识别和优化卡顿和丢帧问题。

* Lost Frames子泳道：展示当前时间段内丢帧数。Lost Frames计算出的结果，六舍七入统计取整。
* Hitch Time子泳道：展示当前时间段内卡顿时长。计算方式为渲染前后两帧的间隔减去单帧耗时，若计算结果大于单帧耗时\*70%，则视为出现卡顿现象。

1. 创建Frame模板并录制会话，如存在卡顿和丢帧现象，会在**Lost Frames**和**Hitch Time**子泳道对应时间显示矩形图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/nxM_SD_WRC228duZlCHOiw/zh-cn_image_0000002838367013.jpg?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E6B47EB82CB8EFDD35ACFD750B3E8B94A14117888402B5155C49CF7F159F997 "单击放大")
2. 鼠标悬浮到泳道图区域某一时间点，提示信息会显示该点所属时间段内的丢帧数以及卡顿时间。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/D9i0qhw4S7-PW84pzYiReQ/zh-cn_image_0000002810327074.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=1934DC4290B4050BA4C4F41708D28021304CB01DDD2AB4FD664A34194BD6E52F "单击放大")

## 查看用户事件耗时

开发者在卡顿丢帧场景可通过User Events泳道查看用户事件，可查看用户事件开始时间、应用开始处理时间以及应用处理耗时等情况。

1. 选择**User Event****s**泳道，在时间轴上拖拽鼠标选定要查看的时间段。
2. 详情区列表给出录制时间段内用户事件详情，包括用户事件ID、事件开始时间Input Time、应用开始处理时间Processing Start、应用处理耗时Duration和事件类型User Event Type。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/MPGF865vT8ePk9Y8RlLeUA/zh-cn_image_0000002838367045.jpg?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E8238940351F49F82E2824E35CEC3899D0B99F93D70EB49080F2A94B7D0E559 "单击放大")
3. 点选User Events泳道中的条块，**Slice Detail**区域展示该事件的详情信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/cspp-sXzRDuj5lUkmdChPQ/zh-cn_image_0000002838447025.jpg?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=44FE8FB969D95C6E48B6FD1B143D4B5F536C8E82854FD8892BBBC0033E886B4C "单击放大")

## 查看各CPU使用情况

1. **CPU Core**泳道显示当前选择调优应用或元服务的CPU的使用率，在泳道右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/OFECD0K9TiiqH7s60ztzCA/zh-cn_image_0000002838367023.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=656F42AD212D7CBAE7FDAF30FE607E07DFF18E722FDA2DDB4CA79AA3A6F5C874)图标下拉列表中选择显示内容：
   * **Slice and Frequency**：每个子泳道包含时间片和频率两部分，时间片显示占用该CPU核心的进程、线程。
   * **Usage and Frequency**：每个子泳道包含CPU核心使用率和频率两部分。

   框选主泳道，可对所选时间段内的CPU使用情况进行汇总统计，可查询多时间片的进程维度统计信息、线程维度状态统计信息、线程状态统计信息、状态分类统计信息，以及所有时间片的数据统计信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/TYm8dYxeQTWuUXXEqHKntw/zh-cn_image_0000002838367015.jpg?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C240BF896C6AE59999DEAE27B826FBA92C85EA8B6EC5EF1A8B1042ACB5E19B7 "单击放大")
2. 将其展开，子泳道显示各CPU核心调度信息、各CPU核心频率信息以及各CPU核心使用率信息。

   **说明** 

   将鼠标悬浮在某时间片上时，能够置灰非同进程时间片，通过此方法可以确定时间片的关联性。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/rrnF4j_NQ3uUX_XSgBZTqA/zh-cn_image_0000002810167122.jpg?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=0902E96203FBFBE024E7516E968299197D9F079580E7FFD087228DA451D17E2B "单击放大")
3. 指定时间片，查看统计信息。
   * 单击某个运行状态的时间片，可查询这个时间片的基本运行信息及调度时延信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/XDV4Gx3-R1i1Q-6MAtanKA/zh-cn_image_0000002810327106.jpg?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=D672B6A4DBC397DAD0C095D3124906DA37803126E03EEEEA73F78D7A10EF3698 "单击放大")
   * 框选多个时间片，则可查询多时间片的进程维度统计信息以及所有时间片的数据统计信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/RwSnt5K9RF2gV4vaoYWCmw/zh-cn_image_0000002838447057.jpg?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=E98F277CB9EA91BCFA4FEE070D383E899483518B87659EE2144040B105A76CA6 "单击放大")
   * 开启**查看完整调度链**后，点击CPU时间片泳道的节点可以查看某一个CPU运行线程的完整唤醒调度链。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/m1P_pWqDTQionYgJ9sCmQg/zh-cn_image_0000002838367011.jpg?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=1333ED68B6B46482D36AFEA501A0E9E29F8C650B2F2F5927D252C17892CB809B "单击放大")

## 查询进程详情

进程泳道显示进程对各CPU核心的占用情况。展开进程泳道，显示进程下的线程列表以及线程的运行状态。

* 单击运行状态的时间片，显示线程在该片段的运行详情，包括起始时间、持续时长、运行状态、所属进程，支持跳转到上个或者下个线程运行状态，支持跳转到唤醒线程状态等。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/kgpOGssFSSu45-UFuhw3eA/zh-cn_image_0000002838367047.jpg?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=003CAA5A0F9B0462150537ACB47A638EE30B28C991297404A7B292FD751BCDFD "单击放大")
* 框选Thread泳道中多个运行状态的时间片，可查看此时间段内的不同运行状态的线程的统计信息，包括总耗时时长、最大耗时、最小耗时、平均耗时、处于当前状态的线程数量以及线程中的中载和重载数据统计。

  **说明** 

  中载、重载数据每100ms做一次统计，24ms < Running时长 ≤ 48ms 记为中载，Running时长大于48ms记为重载。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/8UlhrB22SRC26XXwwisgiw/zh-cn_image_0000002838367009.jpg?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5159EDCB65FD2F0F47E5086408AE7A6CE2833FDE7FA679052D6055742762312 "单击放大")
* 框选应用进程Process主泳道，可查看此时间段内该进程下的线程并行度统计信息。并行度数据每100ms做一次统计，可以查看100ms内运行的总线程数量、各线程数并行的总时间和并行度。点选某一行，可以查看对应线程编号和运行时间段。

  **说明** 

  并行度（Parallelism）取值范围是[1, cpu核数]，数值越小代表并行度越低。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/fwHOkmC6Q22GYJyueqGwcA/zh-cn_image_0000002838367041.jpg?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B52E012F94681B80FD97210DAD23F12982D1C2F6F5DD816E21585CB87C73D1B "单击放大")

## 查看Trace详情

当存在Trace任务时，可在对应的线程泳道查看到当前线程已触发的Trace任务层叠图。选择待查询的Trace。

* 点选泳道中的Trace片段，可查看单个Trace详情，包括名称、起始时间、持续时长、深度等。

  **说明** 

  + 如果用户对线程进行了自定义打点，在此处亦可查看到对应的User Trace打点信息。
  + 从所在线程名称可分辨当前Trace的类型，系统Trace对应的线程名称为“线程名+线程号”，User Trace对应的线程名称为“打点任务名”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/yZLX9x8fT_mu1-b3oyLKTg/zh-cn_image_0000002838367035.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=18789984530FD2951DA3FB0AFDBAFC8744B8B35A7D81D8A8E745A58A17666C40 "单击放大")
* 框选多个Trace片段，可查看到Trace统计信息列表，包括Trace名称、此类Trace的总耗时、单个Trace的平均耗时、以及该时间段内该类Trace的触发次数等。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/zM9p1P_XSqadt9yasmZl1A/zh-cn_image_0000002810327082.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4010208773DFC41DA7704B9C1CDD2BAA9FCA97329570EEC75F786BA855952EA "单击放大")
