---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-insight-session-frame
title: Frame分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > 卡顿丢帧分析 > Frame分析
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:07+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:8d8971a2f9cdebc7004c9a049e8a6581966b27914a32c206e069e10668db9f35
---

## 功能介绍

开发应用或元服务过程中，如果发现有表单滑动不顺畅、页面交互延迟、动效不流畅等卡顿现象时，可以使用DevEco Profiler提供的Frame场景分析能力，录制卡顿过程中的关键数据并进行分析，从而识别出导致卡顿丢帧的原因。

Frame模板支持的泳道包括：Frame、Callstack、CPU Core、Process。本文介绍Frame、CPU Core、Process泳道，Callstack泳道的介绍请参考[基础耗时分析：Time分析](ide-hmos-insight-session-time.md)。

**说明** 

卡顿丢帧分析前，需创建Frame分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](ide-hmos-deep-recording.md)，或在会话区点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/oW6KqC2vTK-k-wbwGKxQHw/zh-cn_image_0000002827031103.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=399E896F3B089174D2D3B00965FA5AF4062B29D4DBD810373CC261D8ED6D6068)图标，导入历史数据。

## 查看GPU使用情况

**Frame**泳道显示当前设备的GPU的使用率，将其展开，子泳道显示渲染服务（Render Service）侧帧数据和App侧帧数据。

在带有**RS Frame**和**App Frame**标签的泳道中，正常完成渲染的帧显示为绿色，出现卡顿的帧显示为红色。

**说明** 

* 一帧的绘制，一般需要由App侧提交渲染到Render Service侧，然后Render Service侧再提交给硬件进行合成渲染，因此App侧的帧和Render Service侧的帧存在关联的情况。并且可能多个APP侧的帧/同一APP侧的多个帧提交到同一个Render Service侧帧上，出现帧之间的一对多的关联情况。
* 一帧绘制的期望耗时，与fps的大小有关，一般情况下fps为60，对应的Vsync周期为16.6ms，即App侧/Render Service侧的帧耗时，一般需要在16.6ms以内。App侧帧/Render Service侧帧判断卡顿的标准为帧的实际结束时间晚于帧的期望结束时间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/LLMt5K5ZQf-nUHNPoALYCQ/zh-cn_image_0000002798591220.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DB63534F2948EDF39507ECAE93742FE3DCB4AF1A27EFE3F1E75B56962EEEB0B "单击放大")

## 查看指定时间段内所有进程的Frame数据统计信息

1. 在时间轴上拖拽鼠标选定要查看的时间段。
2. 框选**Frame**主泳道。

   窗口下方的**Statistics**区域中会以进程为维度对选定时间段内的Frame信息进行统计，包括卡顿率、卡顿次数、最大连续卡顿次数、最大卡顿耗时、平均卡顿耗时以及平均正常耗时等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/_etI9BW0Rq6PPnJqtM9-GA/zh-cn_image_0000002827031107.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=6845086392E74278A608C3789EDF5B2D6C0D231AB717E0DACF083877AC989B42 "单击放大")
3. 点击**Statistics**列表中任一进程的跳转按钮，在**Frame List**区域将展现该进程对应的Frame列表。体现各帧的起始时间、总耗时、GPU耗时以及卡顿丢帧类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/DuTJNuG8QFaOqbAH6yfj8g/zh-cn_image_0000002827191071.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=65BD7AA207609435B9F887E3F3EECD94FE953560D64A5588BC15622431E498D5 "单击放大")
4. 单击**Frame List**列表中任意一帧，右侧的**More**区域中会显示该帧更多关键信息。在获取该帧的预期起始时间、预期持续时间之外，您可以单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/zBGLmlY-SM2DYg5bV8RWOg/zh-cn_image_0000002827191055.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=F523BC91C9FBEA89399BBCF7C33F30184078836EBD5FA108BEE22CE365ADF3EB)跳转至关联的切片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/47K0vjXaQVaZaSxxB8ZfBg/zh-cn_image_0000002827031113.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=0988A01B74865F4118E6FF00A4D644F952202BF1A17CF6FD6C541DCA040913ED "单击放大")

## 查看指定时间段内指定进程的Frame数据统计信息

1. 在时间轴上拖拽鼠标选定要查看的时间段。
2. 展开**Frame**主泳道，选择要观察的带**App Frame**或带**RS Frame**标签的子泳道。

   窗口下方的**Details**区域中会显示选定时间段内的RS帧统计信息列表，体现各帧的起始时间、总耗时、GPU耗时以及卡顿丢帧类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/1qBMxItDTcmUPTJ9ovu-PQ/zh-cn_image_0000002798591230.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D84EB7C7341B99EF3F8A5AD5026A3240AE26554363AC9A92414D66E61B5DC13 "单击放大")
3. 单击列表中任意一帧，右侧的**More**区域中会显示该帧更多关键信息。在获取该帧的预期起始时间、预期持续时间之外，您可以单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/-1a23g0AQXafSxoz5rooew/zh-cn_image_0000002827031123.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B6988B01C1B61E64B6E52060D6EB36E806BB111B3C723CFD811679E504F6DAB "单击放大")跳转至关联的切片。

## 查看指定Frame信息

展开**Frame**主泳道，选择带**App Frame**或带**RS Fram****e**标签的子泳道，该泳道图区域上方是耗时最长的非UI函数，下方是UI主线程泳道。将鼠标悬浮在任意帧上，会冒泡显示该帧的Jank信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/ZRgB0tbKS6-muQCh2_k61Q/zh-cn_image_0000002827191057.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBDAC8B742ECD5D648B773247280F5EBB9AEDB2F94A9677391FAD62FBCD8EBAB "单击放大")

窗口下方的**Frame**区域中会显示选定帧的关键信息，如VSync编号、开始时间、App应用侧持续时间、App应用侧业务逻辑耗时、Render Service侧持续时间、GPU持续时间、总持续时间、卡顿丢帧类型以及可能出现卡顿的原因等。在带**App Frame**标签的子泳道中，**Non UI**区域中会显示非UI耗时最大的函数，如开始时间、结束时间、持续时间，函数名等。

**说明** 

* 在选定观察对象后，DevEco Profiler会自动关联与其相关的切片，用箭头连接。
* 如果该帧是由于超出期望结束时间引起的，则显示两条线，对应期望开始时间（Expected Start）和期望结束时间（Expected End），用于关联分析同一时刻Trace或者函数采样信息。
* 卡顿丢帧类型（Jank Type）：No Jank（不卡顿）、AppDeadlineMissed（App侧的卡顿）、RenderDeadlineMissed（Render Service侧的卡顿）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/kIVUJ2tUQVm6QhOltWzaLw/zh-cn_image_0000002798591226.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F12A0683DBE9FDEDD970071625E5A1B7F308D933E3A0172A1BB42475371FC27 "单击放大")

## 查看帧率统计信息

1. 展开**Frame**泳道，框选一段数据。
2. 带**App Frame**和**RS Frame**标签的子泳道会出现FPS标记，展示当前框选范围内的帧率统计信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/YYy3OVmxTHWGLdOHcogrMA/zh-cn_image_0000002798591236.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=25F9FBE22BB74A28A67726EA7308AEB3ABD74B27EA8EB85E6A15C864079FC0D6 "单击放大")
3. 在带**RS Frame**标签的子泳道中打开**筛选出ArkWeb数据**开关，筛选过滤出包含ArkWeb帧的数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/nmmgVqbISj-hbjJUDjY0iw/zh-cn_image_0000002827031109.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=0088C7C022B3B07081EA785067630590206E41A95990F4FC3492CC77CA1CD1E2 "单击放大")

## 查看各CPU使用情况

1. **CPU Core**泳道显示当前选择调优应用或元服务的CPU的使用率，在泳道右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/orl4WHSQT5G6hDQoj9j0FQ/zh-cn_image_0000002798591218.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=F074BF82835F917487273F08B0D9E2ADDB801DAE1920CE7E72AFAFF80DFE4D98)图标下拉列表中选择显示内容：
   * **Slice and Frequency**：每个子泳道包含时间片和频率两部分，时间片显示占用该CPU核心的进程、线程。
   * **Usage and Frequency**：每个子泳道包含CPU核心使用率和频率两部分。

   框选主泳道，可对所选时间段内的CPU使用情况进行汇总统计，可查询多时间片的进程维度统计信息、线程维度状态统计信息、线程状态统计信息、状态分类统计信息，以及所有时间片的数据统计信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/0aJ4upJ4RaOMN_BL882_tA/zh-cn_image_0000002798591224.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=9943E02B501B8568FEA80B3175987A2214FC7A6D2B0046AF8B6303D371FC1829 "单击放大")
2. 将其展开，子泳道显示各CPU核心调度信息、各CPU核心频率信息以及各CPU核心使用率信息。

   **说明** 

   将鼠标悬浮在某时间片上时，能够置灰非同进程时间片，通过此方法可以确定时间片的关联性。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/eoLN9QhlTjqxymXnWhjk0g/zh-cn_image_0000002798591228.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AE49E740000425C5D4FFB971B8C1B5F0863659E316B25E49E43EB7D97ED7EF3 "单击放大")
3. 指定时间片，查看统计信息。
   * 单击某个运行状态的时间片，可查询这个时间片的基本运行信息及调度时延信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/U34J0u1XRROTnQniMirXVg/zh-cn_image_0000002798751130.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=B946C196D5BE4A3462C83D9580EAF5B756B50475A484B151272EB638269F7CD8 "单击放大")
   * 框选多个时间片，则可查询多时间片的进程维度统计信息以及所有时间片的数据统计信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/LlDpphodSg-blZml-mgjfA/zh-cn_image_0000002798751150.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9D0C5525BC46B40F2D413A42B19C1CBB508EED43A130C9143330BACD5058A7B "单击放大")
   * 开启**查看完整调度链**后，点击CPU时间片泳道的节点可以查看某一个CPU运行线程的完整唤醒调度链。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/Fj9q3mNPStWcnOy-WqZ_ZQ/zh-cn_image_0000002827191075.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADD6A79320BD6AE3C4E09687A2967210870D1587CFCF973EBADC80B26CC4A528 "单击放大")

## 查询进程详情

进程泳道显示进程对各CPU核心的占用情况。展开进程泳道，显示进程下的线程列表以及线程的运行状态。

* 单击运行状态的时间片，显示线程在该片段的运行详情，包括起始时间、持续时长、运行状态、所属进程，支持跳转到上个或者下个线程运行状态，支持跳转到唤醒线程状态等。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/KYtiXh5xRLitQOSOBxFAUA/zh-cn_image_0000002827031115.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7DC85EF83E98CA2CCB6DE523F0491FCD511CDE8E59155DE0F7A9F962DFEDE6B "单击放大")
* 框选Thread泳道中多个运行状态的时间片，可查看此时间段内的不同运行状态的线程的统计信息，包括总耗时时长、最大耗时、最小耗时、平均耗时、处于当前状态的线程数量以及线程中的中载和重载数据统计。

  **说明** 

  中载、重载数据每100ms做一次统计，24ms < Running时长 ≤ 48ms 记为中载，Running时长大于48ms记为重载。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/wouXlVLvTn-fvvhFZjOfDg/zh-cn_image_0000002798591216.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=A460885D08EDCCE2FE8014E8C9A85DB80FFB79A0D4ABF7B411F4CCA780526DC2 "单击放大")
* 框选应用进程Process主泳道，可查看此时间段内该进程下的线程并行度统计信息。并行度数据每100ms做一次统计，可以查看100ms内运行的总线程数量、各线程数并行的总时间和并行度。点选某一行，可以查看对应线程编号和运行时间段。

  **说明** 

  并行度（Parallelism）取值范围是[1, cpu核数]，数值越小代表并行度越低。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/gnY-OFDBSDeWHKWZcw2wag/zh-cn_image_0000002827031111.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=17E4467494F7F93A1AB44CBA1B660EE532F69407C863843F66A8F92CD99A2842 "单击放大")

## 查看Trace详情

当存在Trace任务时，可在对应的线程泳道查看到当前线程已触发的Trace任务层叠图。选择待查询的Trace。

* 点选泳道中的Trace片段，可查看单个Trace详情，包括名称、起始时间、持续时长、深度等。

  **说明** 

  + 如果用户对线程进行了自定义打点，在此处亦可查看到对应的User Trace打点信息。
  + 从所在线程名称可分辨当前Trace的类型，系统Trace对应的线程名称为“线程名+线程号”，User Trace对应的线程名称为“打点任务名”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/dCc9Jv-IQyWROipcSQ0-Wg/zh-cn_image_0000002827031105.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=777821211DA7FD63420D118B68426E46520F520A76EDF7813E7776309DABB778 "单击放大")
* 框选多个Trace片段，可查看到Trace统计信息列表，包括Trace名称、此类Trace的总耗时、单个Trace的平均耗时、以及该时间段内该类Trace的触发次数等。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/jhl9HJTxQJKhI5zORVIgog/zh-cn_image_0000002798751148.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=967CFBC53CC84C1A547206C11025B3B772CE6D900D4009789C0E47E432246B42 "单击放大")
