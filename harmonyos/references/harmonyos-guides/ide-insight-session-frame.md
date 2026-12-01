---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-frame
title: Frame分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 卡顿丢帧分析 > Frame分析
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:24+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:c5c3830c821cb36b695bffcccb002e42ae3dc3d1602e91ed6730d4a386cd8049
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/F9HY51VlQhCyaZtSz-pAIw/zh-cn_image_0000002821822911.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=23519ED5A86B09C01C3268F81F91FFDFE1BE6A59AA9807E2E1983C54B34FB645 "点击放大")

## 查看指定时间段内所有进程的Frame数据统计信息

1. 在时间轴上拖拽鼠标选定要查看的时间段。
2. 框选**Frame**主泳道。窗口下方的**Statistics**区域以进程维度展示了选定时间段内的Frame相关信息，包括卡顿率、卡顿次数、最大连续卡顿次数、最大卡顿耗时、平均卡顿耗时以及平均正常耗时等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/HvAcLCoMS1-dK2x23y7bfg/zh-cn_image_0000002821742915.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=E93F759275A4CA24F33262C2A4492C2BC5FD35310146FB7FEF9500C550933E21 "点击放大")
3. 点击**Statistics**列表中任一进程的跳转按钮会跳转至**Frame List**，该区域展现该进程各帧的起始时间、总耗时、GPU耗时以及卡顿丢帧类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/sf_6QknXSYK_yx171IUiZQ/zh-cn_image_0000002821822901.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=C63B3D5607AEBFF3D8A4B39B69A0715739ED1CE96DEE3E97D2A78B5901915784 "点击放大")
4. 点击Frame List中任意一帧，在右侧的**More**区域中会显示该帧更多关键信息。在获取该帧的预期起始时间、预期持续时间之外，您可以单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/tfmN85F9TReH7WKdurELcw/zh-cn_image_0000002793022960.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=D50BC102AB20D147EC9DEB7A602BF83A8F3628AD064EE1A074F8B98FA6473D86 "点击放大")跳转至关联的切片。

## 查看指定时间段内指定进程的Frame数据统计信息

1. 在时间轴上拖拽鼠标选定要查看的时间段。
2. 展开**Frame**主泳道，选择要观察的带**App Frame**或带**RS Frame**标签的子泳道。

   窗口下方的**Details**区域中会显示选定时间段内的RS帧统计信息列表，体现各帧的起始时间、总耗时、GPU耗时以及卡顿丢帧类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/d-y3yjrDTeOk_vP72EOJKg/zh-cn_image_0000002821742909.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=98A7A839E08180E6A338A88A63E0DB534710FE76E802103E35E0CB4117CA97C5 "点击放大")
3. 单击列表中任意一帧，右侧的**More**区域中会显示该帧更多关键信息。在获取该帧的预期起始时间、预期持续时间之外，您可以单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/EcbLzDtgQfa-2l_ocIKyMA/zh-cn_image_0000002792862976.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=1554B22777F08A47F50480250A033F385B6EF95AC9A29AA26940D213AF710CE9 "点击放大")跳转至关联的切片。

## 查看指定Frame信息

展开**Frame**主泳道，选择带**App Frame**或带**RS Fram****e**标签的子泳道，该[泳道图区域](ide-profiler-data.md)上方是耗时最长的非UI函数，下方是UI主线程泳道。将鼠标悬浮在任意帧上，会冒泡显示该帧的Jank信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/IsBde9J4QRuZU5CxGyUu5g/zh-cn_image_0000002792862986.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=C438ECA68F45585213417E01E71B547F55262FAA4685D2AD5D477EBA880A3FD8 "点击放大")

窗口下方的**Frame**区域中会显示选定帧的关键信息，如VSync编号、开始时间、App应用侧持续时间、App应用侧业务逻辑耗时、Render Service侧持续时间、GPU持续时间、总持续时间、卡顿丢帧类型以及可能出现卡顿的原因等。在带**App Frame**标签的子泳道中，**Non UI**区域中会显示非UI耗时最大的函数，如开始时间、结束时间、持续时间，函数名等。

**说明** 

* 在选定观察对象后，DevEco Profiler会自动关联与其相关的切片，用箭头连接。
* 如果该帧是由于超出期望结束时间引起的，则显示两条线，对应期望开始时间（Expected Start）和期望结束时间（Expected End），用于关联分析同一时刻Trace或者函数采样信息。
* 卡顿丢帧类型（Jank Type）：No Jank（不卡顿）、AppDeadlineMissed（App侧的卡顿）、RenderDeadlineMissed（Render Service侧的卡顿）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/83LDYVSzSBOzKQWdF7dtgg/zh-cn_image_0000002793022952.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1DAB6BDBA87EA9A50E1F4E4D3B632CE705F06887E5A4223ED7BA6C52EF3FB68 "点击放大")

## 查看指定Frame页面布局信息

从DevEco Studio 5.1.0 Release版本开始，支持查看最新录制的Session中指定的Frame页面布局信息。

从DevEco Studio 6.1.0 Beta1版本开始，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/cQ6OHgblSnKFNNgCCcY-9Q/zh-cn_image_0000002821742879.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=47E724CB5DEE7DB41996F0D8332FF036E9D692A667A15C95C973C67E03DA5313 "点击放大")按钮中新增Frame Layout开关，开发者可自行设置开关状态。开关关闭时，不支持查看最新录制的Session中指定的Frame页面布局信息，默认关闭。

暂不支持在Wearable设备上查看指定Frame页面布局信息。

1. 展开**Frame**主泳道，单击带**App Frame**或带**RS Frame**标签的子泳道中任意一帧，**Details**区域会展示该帧具体信息。点击**Open Layout**按钮，将在ArkUI Inspector中直接打开相应arkli文件；点击**Download Layout**将arkli文件下载到指定目录，之后可手动导入[ArkUI Inspector](ide-arkui-inspector.md)查看页面布局信息。

   **说明** 

   单击Download Layout或 Open Layout前，应用进程需置于前台，才能正确回放全量渲染数据，获取arkli文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/FKyx8tU3T7Ozw449iYaZ4w/zh-cn_image_0000002821822925.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=510217E1BF5B3BC84B5C15AC4E143FC5B4666B9355E1A7F6CCE5E09770FB44A5 "点击放大")
2. 在ArkUI Inspector中可查看组件树和组件属性信息，当前支持BackgroundFilter、nodeGroup、nodeGroupReuseCache组件。
   * BackgroundFilter：背景滤波器。
   * nodeGroup：节点组类型，0表示非节点组节点，1表示被动画标记的节点组，2表示被UI标记的节点组，4表示被用户标记的节点组，8表示被前景滤波器标记的节点组。
   * nodeGroupReuseCache： 0表示在生成缓存或无需缓存，1表示在重用缓存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/ZUqd7jGsQ8qumiQLphKfCw/zh-cn_image_0000002821742891.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=A91AC599EFA7595B80915D1433B29432253E0C27B51260B4C2EAC06ECE2E4B6A "点击放大")

## 查看帧率统计信息

1. 展开**Frame**泳道，框选一段数据。
2. 带**App Frame**和**RS Frame**标签的子泳道会出现FPS标记，展示当前框选范围内的帧率统计信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/V4EmhTQRQXqJHwu3fUnMnA/zh-cn_image_0000002793022946.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5283C2A06821127406A05F82F6D88E48EBDB97D33F304141AE7581727BC47CC "点击放大")
3. 在带**RS Frame**标签的子泳道中打开Only ArkWeb data开关，筛选过滤出包含ArkWeb帧的数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/ne08EOPxSTOrfGksn45hKQ/zh-cn_image_0000002821822903.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5196147A63FE5BEC358254109BC4B8CBB2B870463F00761AF7F36C8410B415D "点击放大")

## 查看动效详细信息

开发者在开发应用时，会使用到动效，动效的卡顿影响到用户的使用体验。DevEco Profiler提供动效场景的调优，能帮助开发者优化动效场景。

展开**Frame**主泳道，查看**Animation**子泳道，将鼠标放置在某个动效上，泳道会显示该动效的详细信息，包括响应时延、动效持续时间、完成时延、期望帧率、FPS。

* 响应时延：<=85ms 绿色，85ms~150ms 浅绿色，150ms ~250ms 浅红色，>250ms深红色。
* 动效持续时间：根据帧率展示颜色，FPS大于达标帧率即为绿色，小于则为深红色。智能刷新率模式下，帧率可变，颜色为灰色。达标帧率与期望帧率的大小有关，一般情况下期望帧率为60HZ，则达标帧率= 60HZ \* 91.7%。
* 完成时延：响应时延和动效持续时间只要有一个为深红色，完成时延为深红色。
* 期望帧率：当前系统运行满帧帧率，如60HZ、90HZ、120HZ。智能刷新率模式下，不展示期望帧率。

**说明** 

在[Launch模板](ide-insight-session-launch.md)中，点击Frame泳道，**Details**区展示启动动效的详情信息，**More**区域展示动效帧的Animation Data List信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/TidkYNfjStelJiNqVnhWPw/zh-cn_image_0000002821742881.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EEBB8759A9EE7E622DF6E880F76790D6931FEE35F36700630CA88FAC363D7EB "点击放大")

## 查看组件动画信息

从DevEco Studio 6.0.0.828版本开始，Frame泳道下新增Component Animation子泳道，用于从组件的角度展示应用中包含的各种动画类型，包括属性动画 (animation)、显式动画 (animateTo)、关键帧动画 (keyframeAnimateTo)以及页面间转场 (pageTransition)。

在**Details**区域，可以查看每个动画的详细信息，包括起止时间、帧率、动画曲线类型以及影响的组件属性等。单击列表中任意一动画，右侧的**More**区域中会显示该动画所影响的组件属性的具体变化过程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/L55TbO9NRB6fPTTlyMWtPQ/zh-cn_image_0000002792863002.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=523DA7F36DFC2DA6035F81307B7B66236CB1413BDD9A95A38150CB398AF0E578 "点击放大")

## 查看屏幕帧率动态变化场景下丢帧和卡顿信息

Frame泳道下新增Lost Frames和Hitch Time子泳道，用于识别和优化卡顿和丢帧问题。

* Lost Frames子泳道：展示当前时间段内丢帧数。Lost Frames计算出的结果，六舍七入统计取整。
* Hitch Time子泳道：展示当前时间段内卡顿时长。计算方式为渲染前后两帧的间隔减去单帧耗时，若计算结果大于单帧耗时\*70%，则视为出现卡顿现象。

1. 创建Frame模板并录制会话，如存在卡顿和丢帧现象，会在**Lost Frames**和**Hitch Time**子泳道对应时间显示矩形图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/D-vjjGnZRy-frZci7qIPfw/zh-cn_image_0000002821742899.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=09710AD5109F2D2E8C99515D82619B9438A0AA9C08D1EDFC58A1AC1A21713059 "点击放大")
2. 鼠标悬浮到泳道图区域某一时间点，提示信息会显示该点所属时间段内的丢帧数以及卡顿时间。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/gwYpEz0lRcGOHZxx-GVAIw/zh-cn_image_0000002821742877.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACED04671FEED153E7839635AA08521CFA551DB50B533516940A4E717016CC16 "点击放大")

## 查看组件帧率信息

Frame泳道下新增两个子泳道，分别为Display Vsync与DisplaySync\_cb(tid)，用于对可变帧率的检测调优。

* Display Vsync子泳道：该泳道显示对应时间段的屏幕刷新率，支持对框选的时间段内的vsync进行分布统计。区分“<=30HZ”、“30~60HZ”、“60~90HZ”、“>90HZ”。统计值包括框选时间段内各区间的分布比率、最小/最大/平均时长以及平均HZ。如果某场景满足了帧率改变的要求，当底层系统根据机制进行变帧，相应的情况会展现在对应的泳道，帮助开发者了解vsync的变化情况是否符合预期。该泳道仅支持在配备硬件屏幕的设备上进行数据采集。
* DisplaySync\_cb(tid)子泳道：该泳道显示对应组件的帧率，如DisplaySync、XComponent两类接口组件动画对应的帧率。调测时，不同场景下由于帧率可变，系统实际表现是否符合预期，需要有实际的检测手段。尤其是由于DisplaySync的渲染均在UI主线程执行，当存在多个需要渲染的组件需要同时执行时，只能在UI主线程排队，此时任何一个组件的延迟都会对其他组件的渲染产生影响，导致UI卡顿。

  如下图所示，vsync2和vsync4中，vsync周期内的组件由于渲染耗时长，导致以下两个vsync周期挤掉下一个vsync周期的渲染时间，导致掉帧的情况产生。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/BXm_Qd7iQDGYq9XYN5ALww/zh-cn_image_0000002792862978.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=436867893DDC4977888DFD657EF495ED1C34A107648E7C3EB9149E5D7BCC9B72 "点击放大")

1. 选择**Display Vsync**子泳道，在时间轴上拖拽鼠标选定要查看的时间段。
2. 详情区显示当前时间段的屏幕刷新率，当前帧最大持续时间、最小持续时间、平均持续时间以及该时间段内平均帧数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/Ibv0f9WZSBajX5x02Ltb4w/zh-cn_image_0000002793022974.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=83B9C36E159716CBCEDA9A16D49A9AA31D2981EE072951135FAE86DB0D7F749F "点击放大")
3. 选择**Display Vsync**子泳道，可以查看当前帧的耗时和帧率。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/Ra93_ReeQwGASu2LdR8bww/zh-cn_image_0000002792863014.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=82F56BF6B1543D9BC3DABB81EDB5171BDE2CC9E50F4BC85A55B19CB354F43849 "点击放大")
4. 框选**DisplaySync\_cb****(tid)**子泳道，可以查看应用侧对应组件的帧率，渲染时间等信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/jp5KpH1YTGuQHrvk3r-Dmw/zh-cn_image_0000002821742913.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A8B27F56CC0AEB0FEA3427CE60A4EA68B1AE0F1303285CF4CA3A6D697F03AB6 "点击放大")
5. 同时如果组件有可能的掉帧情况，**DisplaySync\_cb**子泳道显示对应的掉帧情况并标红展示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/9m-rUt62R7OAYQu3RHkByw/zh-cn_image_0000002821742885.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=A456040E9440B11AB55C60D84D475B58B444A7A36C9F682D6B4E12F640810E89 "点击放大")

## 查看解码过度耗时和超过阈值的序列化、反序列化操作

如果工程中存在图片资源，并感知到解码绘制/渲染过程存在卡顿，可以通过Anomaly泳道查看主线程解码过程中是否存在解码过度耗时告警，并确认发生告警的时段。

如果应用中使用了worker、Taskpool工作线程等场景，通常会触发跨线程对象传递，并触发序列化和反序列化的操作。对于耗时超过阈值的序列化、反序列化操作，Anomaly泳道也会给出对应的耗时告警，并给出发送这个操作的开始时间和耗时时间。

1. 在时间轴上拖拽鼠标选定出现告警的时间段。当耗时超过VSync周期的50%时，将在**Anomaly**泳道中出现红色告警，提示“Image decoding has exceeded 50% of the VSync time”。
2. 详情区给出录制时段内解码过度耗时的统计情况，包括类型，图片名，计数，总耗时，最小耗时、平均耗时、最大耗时，耗时标准差、 图源尺寸大小，目标尺寸大小等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/dmC685HRS8uQQpTg27xeDw/zh-cn_image_0000002792862994.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=2930CD4C8222D7CF2FF77478A272F27FFA0339B1D6F3F291041839C777AC973A "点击放大")
3. 对于耗时超过阈值的序列化、反序列化操作，**Anomaly**泳道也会给出对应的耗时告警。其中可以通过泳道启动配置按钮配置检测阈值，默认配置阈值为8ms。
4. 详情区给出录制时段内序列化、反序列化耗时情况统计信息，包括类型、计数、总耗时、最小耗时、平均耗时、最大耗时、耗时标准差等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/XY6iSXcVTd2ZQuragr4Rbg/zh-cn_image_0000002792862974.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2D5792C7EA02D1F634B4E478EA84DC98AB1640DE2169BBC9BBEBD37BD76A32C "点击放大")

   **说明** 

   由于隐私安全政策，已上架应用市场的应用不支持录制Anomaly泳道。

## 查看用户事件耗时

开发者在卡顿丢帧场景可通过User Events泳道查看用户事件，可查看用户事件开始时间、应用开始处理时间以及应用处理耗时等情况。

1. 选择**User Event****s**泳道，在时间轴上拖拽鼠标选定要查看的时间段。
2. 详情区列表给出录制时间段内用户事件详情，包括用户事件ID、事件开始时间Input Time、应用开始处理时间Processing Start、应用处理耗时Duration和事件类型User Event Type。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/95mw5mNASvKX7RheNpYnMw/zh-cn_image_0000002792862982.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE8902DAA03E14FBBA1B6A21450C95B0D3CF917F548E0F4F4C53A87609C82FD7 "点击放大")
3. 点选User Events泳道中的条块，**Slice Detail**区域展示该事件的详情信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/vNEUpbr9SJGKFz7BYUpB7Q/zh-cn_image_0000002821742923.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF79F542E8CFA6E4192536348EB859AA7D36AF13BE3080C0E7FFB5FD7DEDDFD9 "点击放大")
