---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-frame
title: Frame分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 卡顿丢帧分析 > Frame分析
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:53+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:a5d34f8d8b3feb1f7fbfd62c0bfa93de63108dca4025ca0bf9c5063cf157bd8b
---

## 功能介绍

开发应用或元服务过程中，如果发现有表单滑动不顺畅、页面交互延迟、动效不流畅等卡顿现象时，可以使用DevEco Profiler提供的Frame场景分析能力，录制卡顿过程中的关键数据并进行分析，从而识别出导致卡顿丢帧的原因。

Frame模板支持的泳道包括：Anomaly、User Events、Frame、ArkUI Component、ArkUI State、User Trace、ArkTS Callstack、Callstack、Network Traffic、Network Request、Energy、CPU Core、Process。本文介绍Anomaly、User Events、Frame泳道，其他泳道的详细信息请参考对应模板内容。

* ArkUI Component、ArkUI State泳道的介绍请参考[ArkUI分析](ide-arkui-analysis.md)。
* User Trace、ArkTS Callstack、Callstack泳道的介绍请参考[基础耗时：Time分析](ide-insight-session-time.md)。
* Network Traffic、Network Request泳道的介绍请参考[网络诊断：Network分析](ide-profiler-network.md)。
* Energy泳道的介绍请参考[能耗诊断：Energy分析](ide-profiler-energy.md)。
* CPU Core、Process泳道的介绍请参考[CPU活动分析](ide-insight-session-cpu.md)。

**说明** 

卡顿丢帧分析前，需创建Frame分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](deep-recording.md)，或在[会话区](ide-profiler-session.md)选择**Open File**，导入历史数据。

## 查看GPU使用情况

**Frame**泳道显示当前设备的GPU的使用率，将其展开，子泳道显示渲染服务（Render Service）侧帧数据和App侧帧数据。

在带有**RS Frame**和**App Frame**标签的子泳道中，正常完成渲染的帧显示为绿色，出现卡顿的帧显示为红色。

**说明** 

* 一帧的绘制，一般需要由App侧提交渲染到Render Service侧，然后Render Service侧再提交给硬件进行合成渲染，因此App侧的帧和Render Service侧的帧存在关联的情况。并且可能多个APP侧的帧/同一APP侧的多个帧提交到同一个Render Service侧帧上，出现帧之间的一对多的关联情况。
* 一帧绘制的期望耗时，与fps的大小有关，一般情况下fps为60，对应的Vsync周期为16.6ms，即App侧/Render Service侧的帧耗时，一般需要在16.6ms以内。App侧帧/Render Service侧帧判断卡顿的标准为帧的实际结束时间晚于帧的期望结束时间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/WSUxKCNVQY6vjgcBJw6grA/zh-cn_image_0000002821822911.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=252CDBAF75D1BD27ED88F46C453AE40E1F137A2DD735841A49D1141C88FE3369 "单击放大")

## 查看指定时间段内所有进程的Frame数据统计信息

1. 在时间轴上拖拽鼠标选定要查看的时间段。
2. 框选**Frame**主泳道。窗口下方的**Statistics**区域以进程维度展示了选定时间段内的Frame相关信息，包括卡顿率、卡顿次数、最大连续卡顿次数、最大卡顿耗时、平均卡顿耗时以及平均正常耗时等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/_vnH-imORqOFiC3zrSmaww/zh-cn_image_0000002821742915.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5D6083F08DEFAB415D97E00632C9327C95ABF2B66AD77632DDB11AE1347B98C "单击放大")
3. 点击**Statistics**列表中任一进程的跳转按钮会跳转至**Frame List**，该区域展现该进程各帧的起始时间、总耗时、GPU耗时以及卡顿丢帧类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/0Sm3BfSQQQut_iCHX6SnvA/zh-cn_image_0000002821822901.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=36AD2C6D5BAFA5755D32FA1AC36FE587176308D0344AA500A31B9CCCF72932FA "单击放大")
4. 点击Frame List中任意一帧，在右侧的**More**区域中会显示该帧更多关键信息。在获取该帧的预期起始时间、预期持续时间之外，您可以单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/bMaud9iaRnCCBgne302-_A/zh-cn_image_0000002793022960.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9D4FDFD2B6DFAD3F1DF93D31C8EFECCD61736A634539E21ACB50C95538982C0 "单击放大")跳转至关联的切片。

## 查看指定时间段内指定进程的Frame数据统计信息

1. 在时间轴上拖拽鼠标选定要查看的时间段。
2. 展开**Frame**主泳道，选择要观察的带**App Frame**或带**RS Frame**标签的子泳道。

   窗口下方的**Details**区域中会显示选定时间段内的RS帧统计信息列表，体现各帧的起始时间、总耗时、GPU耗时以及卡顿丢帧类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/jc7CVThuSl2dksG5wGmVSw/zh-cn_image_0000002821742909.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D4EBA0849DCE850F34632E82742F83BBBA7B0F64A64864EF9851F99FA8B74FD "单击放大")
3. 单击列表中任意一帧，右侧的**More**区域中会显示该帧更多关键信息。在获取该帧的预期起始时间、预期持续时间之外，您可以单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/0z9Gsj-OSCC7TEsxosWTjA/zh-cn_image_0000002792862976.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4CF707BCEDD6EF87DE5EBCC9CAC88B82FBD9C0BC2EE9D04964498E6B1C062A1 "单击放大")跳转至关联的切片。

## 查看指定Frame信息

展开**Frame**主泳道，选择带**App Frame**或带**RS Fram****e**标签的子泳道，该[泳道图区域](ide-profiler-data.md)上方是耗时最长的非UI函数，下方是UI主线程泳道。将鼠标悬浮在任意帧上，会冒泡显示该帧的Jank信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/2SLoOFiLT02P-HBUrQTIkg/zh-cn_image_0000002792862986.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D1FFAF91D06B78A6A5D588E66E2942D0A14041543A78AFE196754EB8F53EECD "单击放大")

窗口下方的**Frame**区域中会显示选定帧的关键信息，如VSync编号、开始时间、App应用侧持续时间、App应用侧业务逻辑耗时、Render Service侧持续时间、GPU持续时间、总持续时间、卡顿丢帧类型以及可能出现卡顿的原因等。在带**App Frame**标签的子泳道中，**Non UI**区域中会显示非UI耗时最大的函数，如开始时间、结束时间、持续时间，函数名等。

**说明** 

* 在选定观察对象后，DevEco Profiler会自动关联与其相关的切片，用箭头连接。
* 如果该帧是由于超出期望结束时间引起的，则显示两条线，对应期望开始时间（Expected Start）和期望结束时间（Expected End），用于关联分析同一时刻Trace或者函数采样信息。
* 卡顿丢帧类型（Jank Type）：No Jank（不卡顿）、AppDeadlineMissed（App侧的卡顿）、RenderDeadlineMissed（Render Service侧的卡顿）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/tvbhWpppQjuEhQKq_0GtYg/zh-cn_image_0000002793022952.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=25E7ED7A1B0C01010DA08EA413A5928E90DDB4D2C553B2E4EE682F6272511C3C "单击放大")

## 查看指定Frame页面布局信息

从DevEco Studio 5.1.0 Release版本开始，支持查看最新录制的Session中指定的Frame页面布局信息。

从DevEco Studio 6.1.0 Beta1版本开始，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/YD77Cc1HRuqGEQbRhtHvKQ/zh-cn_image_0000002821742879.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA486D10CBA9182105ACF4205229D3DEE9D6D804FAD7DCA6076CE33D57880C50 "单击放大")按钮中新增Frame Layout开关，开发者可自行设置开关状态。开关关闭时，不支持查看最新录制的Session中指定的Frame页面布局信息，默认关闭。

暂不支持在Wearable设备上查看指定Frame页面布局信息。

1. 展开**Frame**主泳道，单击带**App Frame**或带**RS Frame**标签的子泳道中任意一帧，**Details**区域会展示该帧具体信息。点击**Open Layout**按钮，将在ArkUI Inspector中直接打开相应arkli文件；点击**Download Layout**将arkli文件下载到指定目录，之后可手动导入[ArkUI Inspector](ide-arkui-inspector.md)查看页面布局信息。

   **说明** 

   单击Download Layout或 Open Layout前，应用进程需置于前台，才能正确回放全量渲染数据，获取arkli文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/HukyIdisTh-caX2eyqriDw/zh-cn_image_0000002821822925.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=034DDE42342AF957A71ACE956513F558D8157D9A17C5A9A4C788A6AD7A10A469 "单击放大")
2. 在ArkUI Inspector中可查看组件树和组件属性信息，当前支持BackgroundFilter、nodeGroup、nodeGroupReuseCache组件。
   * BackgroundFilter：背景滤波器。
   * nodeGroup：节点组类型，0表示非节点组节点，1表示被动画标记的节点组，2表示被UI标记的节点组，4表示被用户标记的节点组，8表示被前景滤波器标记的节点组。
   * nodeGroupReuseCache： 0表示在生成缓存或无需缓存，1表示在重用缓存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/xUlFXt7SRZ2wD6RaKtsWoQ/zh-cn_image_0000002821742891.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A8AF5AC13CCD85F3893D7EF8683755A3DB903D88C8F6E0D3B21CC762BB8A5D2 "单击放大")

## 查看帧率统计信息

1. 展开**Frame**泳道，框选一段数据。
2. 带**App Frame**和**RS Frame**标签的子泳道会出现FPS标记，展示当前框选范围内的帧率统计信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/lwg_aTy6Qt2-4DDfDGbTPg/zh-cn_image_0000002793022946.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=D22CAFEC940C26E82C7167CAD03FA7DB527D0223D5EC1DF6EE16C3198B0F9256 "单击放大")
3. 在带**RS Frame**标签的子泳道中打开Only ArkWeb data开关，筛选过滤出包含ArkWeb帧的数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/H9n34_YTS7uuO3J1G1JJhg/zh-cn_image_0000002821822903.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F3178D94B5A9E2465DF45DD8EC58E0E88F7B361AEB967A312DEBF9F67160914 "单击放大")

## 查看动效详细信息

开发者在开发应用时，会使用到动效，动效的卡顿影响到用户的使用体验。DevEco Profiler提供动效场景的调优，能帮助开发者优化动效场景。

展开**Frame**主泳道，查看**Animation**子泳道，将鼠标放置在某个动效上，泳道会显示该动效的详细信息，包括响应时延、动效持续时间、完成时延、期望帧率、FPS。

* 响应时延：<=85ms 绿色，85ms~150ms 浅绿色，150ms ~250ms 浅红色，>250ms深红色。
* 动效持续时间：根据帧率展示颜色，FPS大于达标帧率即为绿色，小于则为深红色。智能刷新率模式下，帧率可变，颜色为灰色。达标帧率与期望帧率的大小有关，一般情况下期望帧率为60HZ，则达标帧率= 60HZ \* 91.7%。
* 完成时延：响应时延和动效持续时间只要有一个为深红色，完成时延为深红色。
* 期望帧率：当前系统运行满帧帧率，如60HZ、90HZ、120HZ。智能刷新率模式下，不展示期望帧率。

**说明** 

在[Launch模板](ide-insight-session-launch.md)中，点击Frame泳道，**Details**区展示启动动效的详情信息，**More**区域展示动效帧的Animation Data List信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/s8eX4SEZQYmquTsqyBFXZQ/zh-cn_image_0000002821742881.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEF7F3D12DE691B8798C72BAC421FFD021185145D5705EE883BB398FEC6E334F "单击放大")

## 查看组件动画信息

从DevEco Studio 6.0.0.828版本开始，Frame泳道下新增Component Animation子泳道，用于从组件的角度展示应用中包含的各种动画类型，包括属性动画 (animation)、显式动画 (animateTo)、关键帧动画 (keyframeAnimateTo)以及页面间转场 (pageTransition)。

在**Details**区域，可以查看每个动画的详细信息，包括起止时间、帧率、动画曲线类型以及影响的组件属性等。单击列表中任意一动画，右侧的**More**区域中会显示该动画所影响的组件属性的具体变化过程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/s5e8Uq_eR9-PJjJsTK486Q/zh-cn_image_0000002792863002.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=D40F40CF2E42BF455AF167E226E7B1981C1906655A5AF6ADDED0D2BD423DFB8E "单击放大")

## 查看屏幕帧率动态变化场景下丢帧和卡顿信息

Frame泳道下新增Lost Frames和Hitch Time子泳道，用于识别和优化卡顿和丢帧问题。

* Lost Frames子泳道：展示当前时间段内丢帧数。Lost Frames计算出的结果，六舍七入统计取整。
* Hitch Time子泳道：展示当前时间段内卡顿时长。计算方式为渲染前后两帧的间隔减去单帧耗时，若计算结果大于单帧耗时\*70%，则视为出现卡顿现象。

1. 创建Frame模板并录制会话，如存在卡顿和丢帧现象，会在**Lost Frames**和**Hitch Time**子泳道对应时间显示矩形图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/3e9OBNq4ROm8_VgBJgfO7Q/zh-cn_image_0000002821742899.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=263A2E87D6CEFE132EC72718FEA9010F13156DCC73D953B70840FC0EABC9F1EA "单击放大")
2. 鼠标悬浮到泳道图区域某一时间点，提示信息会显示该点所属时间段内的丢帧数以及卡顿时间。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/vJy21ViUTIabPAGvy1h9kg/zh-cn_image_0000002821742877.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=793FAC80709113D46965FC85317DB1B28F34B2AF824C41E91429C21B390E5321 "单击放大")

## 查看组件帧率信息

Frame泳道下新增两个子泳道，分别为Display Vsync与DisplaySync\_cb(tid)，用于对可变帧率的检测调优。

* Display Vsync子泳道：该泳道显示对应时间段的屏幕刷新率，支持对框选的时间段内的vsync进行分布统计。区分“<=30HZ”、“30~60HZ”、“60~90HZ”、“>90HZ”。统计值包括框选时间段内各区间的分布比率、最小/最大/平均时长以及平均HZ。如果某场景满足了帧率改变的要求，当底层系统根据机制进行变帧，相应的情况会展现在对应的泳道，帮助开发者了解vsync的变化情况是否符合预期。该泳道仅支持在配备硬件屏幕的设备上进行数据采集。
* DisplaySync\_cb(tid)子泳道：该泳道显示对应组件的帧率，如DisplaySync、XComponent两类接口组件动画对应的帧率。调测时，不同场景下由于帧率可变，系统实际表现是否符合预期，需要有实际的检测手段。尤其是由于DisplaySync的渲染均在UI主线程执行，当存在多个需要渲染的组件需要同时执行时，只能在UI主线程排队，此时任何一个组件的延迟都会对其他组件的渲染产生影响，导致UI卡顿。

  如下图所示，vsync2和vsync4中，vsync周期内的组件由于渲染耗时长，导致以下两个vsync周期挤掉下一个vsync周期的渲染时间，导致掉帧的情况产生。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/mvbQLwx1RleU56WOQxZJRQ/zh-cn_image_0000002792862978.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=44FD7C6D47BBAC24DF47F5A2514FF24A481FEBA400092B7CD188CAEEB7E7A31C "单击放大")

1. 选择**Display Vsync**子泳道，在时间轴上拖拽鼠标选定要查看的时间段。
2. 详情区显示当前时间段的屏幕刷新率，当前帧最大持续时间、最小持续时间、平均持续时间以及该时间段内平均帧数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/jqRBqUPQRDGZEormgi-K6Q/zh-cn_image_0000002793022974.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A6B09656718D7D8678BB89544C9D445A189D87D402F0F23342EB3171D7CC808 "单击放大")
3. 选择**Display Vsync**子泳道，可以查看当前帧的耗时和帧率。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/yBYH9DWuT6WZV4PKOZgLmw/zh-cn_image_0000002792863014.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=51B9D9E6B40D0881E0DD4B70BA60B6EA37CF0FE4CAB01EE256AB90F243987FFD "单击放大")
4. 框选**DisplaySync\_cb****(tid)**子泳道，可以查看应用侧对应组件的帧率，渲染时间等信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/1yDTW7TqQROD8G_Hpl3aMw/zh-cn_image_0000002821742913.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDF2B406CE467A01E957204AC68AB5259E34B5CCA6BAEAEE1869A1F875AA6043 "单击放大")
5. 同时如果组件有可能的掉帧情况，**DisplaySync\_cb**子泳道显示对应的掉帧情况并标红展示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/7-jlcEMWT-iAYv8dK0UnJw/zh-cn_image_0000002821742885.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BCFCE26A89B1D6B85E00C3DEF66DEEEBB22560E8F5E52476402AF372DB398BF "单击放大")

## 查看解码过度耗时和超过阈值的序列化、反序列化操作

如果工程中存在图片资源，并感知到解码绘制/渲染过程存在卡顿，可以通过Anomaly泳道查看主线程解码过程中是否存在解码过度耗时告警，并确认发生告警的时段。

如果应用中使用了worker、Taskpool工作线程等场景，通常会触发跨线程对象传递，并触发序列化和反序列化的操作。对于耗时超过阈值的序列化、反序列化操作，Anomaly泳道也会给出对应的耗时告警，并给出发送这个操作的开始时间和耗时时间。

1. 在时间轴上拖拽鼠标选定出现告警的时间段。当耗时超过VSync周期的50%时，将在**Anomaly**泳道中出现红色告警，提示“Image decoding has exceeded 50% of the VSync time”。
2. 详情区给出录制时段内解码过度耗时的统计情况，包括类型，图片名，计数，总耗时，最小耗时、平均耗时、最大耗时，耗时标准差、 图源尺寸大小，目标尺寸大小等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/jD6aeb_6TJSY4DqW62IHrg/zh-cn_image_0000002792862994.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=F90DF44E82199CC5B7BF08595341D43EF6C616E6D2DEF8D66CA65846DD1DA8F3 "单击放大")
3. 对于耗时超过阈值的序列化、反序列化操作，**Anomaly**泳道也会给出对应的耗时告警。其中可以通过泳道启动配置按钮配置检测阈值，默认配置阈值为8ms。
4. 详情区给出录制时段内序列化、反序列化耗时情况统计信息，包括类型、计数、总耗时、最小耗时、平均耗时、最大耗时、耗时标准差等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/0Zub-RTgSIWEsDaex5t6Nw/zh-cn_image_0000002792862974.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=C216D95AE129B57F48C34A13A06E1511C06B7C9CFD9F052FA730858AC69E6930 "单击放大")

   **说明** 

   由于隐私安全政策，已上架应用市场的应用不支持录制Anomaly泳道。

## 查看用户事件耗时

开发者在卡顿丢帧场景可通过User Events泳道查看用户事件，可查看用户事件开始时间、应用开始处理时间以及应用处理耗时等情况。

1. 选择**User Event****s**泳道，在时间轴上拖拽鼠标选定要查看的时间段。
2. 详情区列表给出录制时间段内用户事件详情，包括用户事件ID、事件开始时间Input Time、应用开始处理时间Processing Start、应用处理耗时Duration和事件类型User Event Type。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/OgcKq0HdSGqb76gk5Qpfow/zh-cn_image_0000002792862982.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=F894463C6637259E808D995985DBE441890F01421301C9C8F60DD5F6D899C630 "单击放大")
3. 点选User Events泳道中的条块，**Slice Detail**区域展示该事件的详情信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/W5WqziXIQPyD5XAB8ncegg/zh-cn_image_0000002821742923.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=C042264312AB9987059326CCB0EE4F3D596D16117DA1D2D27FF7010B0459EE20 "单击放大")
