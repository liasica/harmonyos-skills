---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-launch-case
title: 案例：应用冷启动首帧完成时延问题分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 冷启动：Launch分析 > 案例：应用冷启动首帧完成时延问题分析
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:25+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:937dfd8a75c96cd9127fb5adc3e656741171faaf1db2909be3fa1e845886a272
---

应用冷启动首帧完成时延是指从用户点击桌面应用图标离手开始，到应用进程首帧绘制结束的时间。本案例介绍如何找到应用冷启动首帧完成时延起止点，以及如何通过调用栈和trace信息分析应用运行逻辑，定位应用冷启动首帧完成时延超预期的原因。

应用冷启动分析基础功能请参考[Launch模板基本操作](ide-insight-session-launch.md)。

## 分析步骤

分析冷启动首帧完成时延类问题步骤如下：

1. 确认应用冷启动首帧完成时延起止点。
2. 框选应用冷启动首帧完成时延起止点位置，查看耗时是否超预期。
3. 若超过预期，根据调用栈和trace信息进一步确认问题点。

## 录制Launch模板数据

1. 连接设备后，点击应用选择框选择需要录制的应用，选择**Launch**模板，点击**Create Session**或双击Launch图标即可创建一个Launch录制模板。
2. 创建模板后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/rZztc7sZR1CeCl1Z8b-cXA/zh-cn_image_0000002793023370.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E0DC7DC7F16BC31B1B20CBB6881E31AFE9A1F6DE79725CE6BBF1AA17EC19EE5 "点击放大")切换启动模式为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/DkMECUlITLe7nVXkiFrhXA/zh-cn_image_0000002821823277.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A2449AD437F9E3F1D867F337B371E4431AF12813FFE49BCC41637998ACA995B "点击放大")手动启动。
3. 在工具控制栏中点击齿轮图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/2axze88HRQK6d_FJSQs83g/zh-cn_image_0000002792863374.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=A942B274D367D71DECDB8AD2DD6AF87B98E6C278DA28E79881EC691F17922D40 "点击放大")后勾选Hitrace > multimodalinput。用于采集多模子系统的trace信息，这部分信息会包含硬件传递过来的离屏信号，即多模子系统收到点击离手事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/09rtTo3NTySmkO3UYf-uBA/zh-cn_image_0000002793023334.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C93A552DCA4C5883DF7417C3A5C653FEB752F921CFDB08B2970EDA27969A633 "点击放大")
4. 点击三角按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/YswTPb04R_2CIxU9rOsWMQ/zh-cn_image_0000002821743295.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=76B66D7C66F5FAB961E01611ADB151F91D5F0586D49A330FE13F8AAB96806AF1 "点击放大")即开始录制。等待界面出现弹窗提示启动应用后，需要手动点击设备上的应用图标启动应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/t8ESpZggRVKCgGQl3ri55Q/zh-cn_image_0000002792863376.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=F38B6F2295791CFA48CECCAD31AAB6DDC1486E38272438B4D4309C28E010BEC0 "点击放大")
5. 待右侧泳道全部显示recording则表明正在录制中，等待应用冷启动结束后可以点击下图中方块按钮或者左侧停止按钮结束录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/BiJMZAeHRfO0vCdcdYyliQ/zh-cn_image_0000002793023362.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CED6FFC2252E932A442D1C5B7F1EBDE40010F61DE2FBABDBF58ED5FC952397B "点击放大")

## 分析Launch数据

### 确认首帧完成时延起止点

**冷启动首帧完成时延起点确认：**

首帧完成时延起点是用户点击桌面应用图标离手的时刻，即多模子系统收到硬件传递过来的离屏信号的时刻。

由于离屏信号对应的trace点耗时较短且不方便记忆。因此，需要优先找到桌面进程收到点击离手事件的trace点（H:DispatchTouchEvent）来辅助定位首帧完成时延的起点位置。具体步骤如下：

1. 找到桌面进程收到点击离手事件的trace点（H:DispatchTouchEvent）。在Profiler面板点击搜索框选项区选择**Search Unit Data**搜索泳道数据，在搜索框中输入H:DispatchTouchEvent后回车，通过点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/T-mhZuiEQVaNPMvS0-3D7g/zh-cn_image_0000002792863388.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E017B39AC964793AFC290425C9E0CF5F3E3C6C7E26AD03DD7EF88067CD9749E "点击放大")或者![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/IyTXTHZ3SIKHtL-smdKurA/zh-cn_image_0000002821743299.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=308CA81A888E4AF8E77A7291F11C5D122A41A97489C00AB2CDAB4F625B58A70E "点击放大")按钮切换搜索结果，找到桌面进程泳道（ohos.sceneboard）中type=1（0：手指按下；1：手指抬起；2：滑动）的H:DispatchTouchEvent点并添加标记，为方便后续查找，可以通过双击标记，在弹出的标记属性框中修改标记描述为点击离手事件。该trace点就代表桌面进程收到点击离手事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/EUtuNkp1Q-i64tnz4QhLAw/zh-cn_image_0000002792863384.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A8A1003F28DB25D526895743A16158FDC43489573B57492A55249E80764063D "点击放大")
2. 搜索多模子系统泳道（mmi\_service）。点击搜索框选项区选择**Search Units搜索泳道**，在输入框中输入mmi\_service后回车，该泳道可能有多条，需要通过点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/lzq2rlPhTnOzJ635u6ma3w/zh-cn_image_0000002821823301.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=0476AE8FF0B9EA8119A3682CA81CFECBFC70434BB417AFC90EDE791F735109F8 "点击放大")或者![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/o_DuhP83R0KSiomsJzXJMA/zh-cn_image_0000002821743297.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D72122C51D7D9F5E68DDAF7F0D07C12ED51E598636CFD820267CBFFBEF9EADF "点击放大")按钮切换搜索结果，找到包含trace片段的mmi\_service泳道。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/HvnQSQjaTvqrtVxlkA6Q4Q/zh-cn_image_0000002792863368.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=0ACB30AEB9C1849BA53EEC21CB72F7F5914F5AABAB01025981D9A9691056B33D "点击放大")
3. 借助桌面进程收到点击离手事件trace点，继续定位多模子系统收到点击离手事件的trace点。

   在mmi\_service泳道中找到位于点击离手事件标记位置前方的CPU Running条块（此段时间表示多模子系统正在运行），在该条块下方找到H:service report touchId:{id}, type: up（或H:service report pointerId:{id}, type: button-up）的trace点并添加标记，然后修改标记描述为首帧完成时延起点。该trace点代表的是多模子系统收到点击离手事件，即冷启动首帧完成时延的起点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/2OHG8U3mT6SXzPP4lAvjVg/zh-cn_image_0000002821743287.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E1794F707451C32D5CA8CE5BB7E4BE663BEEA2B178D4EC3E560F7373EC51AE5 "点击放大")

**冷启动****首帧完成****时延止点确认：**

首帧完成时延止点是应用进程启动后收到的首个硬件垂直同步信号的时间点，即Render Service（统一渲染服务进程）将应用首帧渲染结果呈现到屏幕上的结束点。定位首帧完成时延止点具体步骤如下：

1. 找到应用进程启动后的首个垂直同步信号trace点H:ReceiveVsync，这个trace点代表应用的首帧开始绘制。选择应用进程子泳道，点击搜索框选项区选择**Search Unit Data**搜索泳道数据，在输入框中输入H:ReceiveVsync后回车，找到第一个H:ReceiveVsync点。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/5D1bjwMYQ22ncE4G1QQqfQ/zh-cn_image_0000002793023364.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=D15536CDFC683788C13A840EEC9E075F8D55F691FD72523F0DBA4EEA22CE0E31 "点击放大")
2. 应用进程启动后收到首个垂直同步信号时，会通知Render Service进程进行图形渲染，因此需要优先找到应用进程通知Render Service进程进行图形渲染的三个trace（H:FlushMessages > H:SendCommands > H:MarshRSTransactionData）。由于这三个trace耗时较短，不便查看，因此需要使用搜索功能来确定。框选H:ReceiveVsync trace点，点击搜索框选项区选择**Search Units Data**搜索泳道数据，在输入框中输入FlushMessages后回车。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/jk481rYqQR-NSMbAZWnJRQ/zh-cn_image_0000002821823291.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CC1FA40C0412D1ACED7C36E0DFEC90B58B5210CF7AE523E86953D10C8FD1C48 "点击放大")
3. 找到trace点H:FlushMessages（代表绘制消息） 后，继续在该trace点下方逐层分析，先找到trace点H:SendCommands（代表发送绘制指令给Render Service进程进行图形渲染），在下方再找到trace点H:MarshRSTransactionData（代表发送了绘制指令），这3个trace点就代表应用进程通知Render Service进程进行图形渲染的流程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/_ULd8kYgTdCkX8ndnuFKWA/zh-cn_image_0000002821743315.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=F90DF67AD1D7D752C8380C81B7D7C88AD0EA3581A822B2AEB718D384E3F4EFE8 "点击放大")
4. 接着需要找Render Service进程收到应用进程首帧渲染通知的trace点，点击H:MarshRSTransactionData条块，“Slice Detail”区域可以查看该trace详情，包括trace名称、所属进程等。点击“Slice Detail”区域中Name后方跳转按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/ffwVbOd5TXaZWDFo0g8fnw/zh-cn_image_0000002821743289.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F7162C0CA5A7FCAE45B06A04E32DC8FD443F76696262EA0F20A033A02E6888D)跳转到render\_service泳道的H:RSMainThread::ProcessCommandUni trace点并添加标记，然后修改标记描述为收到渲染通知。该trace点就代表Render Service进程收到应用进程首帧渲染通知。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/C7LNMKCZTxOWS2AeCPHxfQ/zh-cn_image_0000002792863378.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=A452D2B996B79AFE95CEB0B0343BE06732F4188DD82C450F56E6750D0CC121B8 "点击放大")
5. 接着找到Render Service将应用首帧提交硬件上屏的trace点，该操作在Render Service送显线程（CompThread）中完成。点击搜索框选项区选择**Search Units**搜索泳道，在输入框中输入CompThread后回车，查找位于收到渲染通知标记位置后方的第一个H:CommitLayers并添加标记，然后修改标记描述为提交硬件上屏。该trace点代表Render Service将应用首帧提交硬件上屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/cwtByzzRRjSl1e6jItJ5TQ/zh-cn_image_0000002793023360.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=45B057ECBF62431B9CF02B68C54097941E2EEB82EEBF2043B4287828DA7967C0 "点击放大")
6. 最后找到Render Service将应用首帧渲染结果呈现到屏幕上的trace点，该操作在PresentFence中完成。点击搜索框选项区选择**Search Units**搜索泳道，在输入框中输入PresentFence后回车，查找位于提交硬件上屏标记位置后方的第一个H:Waiting for PresentFence，该trace点代表Render Service将应用首帧渲染结果呈现到屏幕上，trace点的结束位置就是冷启动首帧完成时延的止点，在此处添加标记并修改标记描述为首帧完成时延止点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/qK_t7esgQD6Rp3psn_jLLg/zh-cn_image_0000002821823293.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E37F2DE31CAD527120664D1942C7886393663D23F41B8F0CC3F5D9255B02C73 "点击放大")

### 案例：应用首页加载耗时较长导致应用冷启动首帧完成时延不达标

**说明** 

* 本案例基于应用进程启动过程中，在Ability的生命周期回调函数中做了耗时操作。
* 预期冷启动首帧完成时延不超过600ms。

框选应用冷启动首帧完成时延起止点位置，通过框选区间的时间长度看出，冷启动首帧完成时延超过800ms，比预期的600ms长。

切换到应用进程Process泳道，查看主线程（线程号与进程号一致）的trace。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/Cs6kAhYySweGgG-Da1k9GQ/zh-cn_image_0000002793023350.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA886F53922C69B21B0C064D7E1889BE76D60D24BC53B915563163864F587507 "点击放大")

下方详情区展示Details信息，包括trace名称、起始时间、持续时长。将持续时间（Duration）降序排序，可以看到主要耗时在H:void OHOS::AbilityRuntime::UIAbilityThread::HandleAbilityTransaction，该阶段主要是AbilityStage/Ability的启动生命周期在执行相应的回调。从这里可以看出，是因为AbilityStage/Ability启动生命周期的回调执行时间较长。接下来需要分析调用栈，通过调用栈分析回调执行时间长的原因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/sAv-mtTGSoG-vxx_ytTDDg/zh-cn_image_0000002793023366.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=284E9EA52DC731E13B93657540E1E6334A8F6514CEC7ED11852644CE59DEF32B "点击放大")

接着切换到ArkTS Callstack泳道分析ArkTS侧耗时函数。优先查看线程号与进程号一致的ArkVM子泳道（该泳道为主线程调用栈），可以看到ArkTS侧一些方法的耗时。从下图中可以看到ArkTS侧无函数执行，需要切换到Callstack泳道看ArkTS和Native混合函数调用栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/CGqwnuSVQA2o9yTGE_KBIQ/zh-cn_image_0000002821743279.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=28AD64314643CB21D4BA8F35F53AAB1F9AB35A963425D33F353B7DD6264CB639 "点击放大")

最后切换到Callstack泳道，查看Callstack泳道的主线程（线程号与进程号一致）子泳道，查看下方Heaviest Stack区域，滑动观察权重占比最大的函数调用栈，定位到耗时主要是EntryAbility.ets文件下第79行代码引起，双击该栈帧可以直接跳转到源码文件的对应位置上。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/U9YkjD7IROapHoiDnM6eRA/zh-cn_image_0000002821743281.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E94570E9EF5858A2AC0EF50143703096FB6B252A7A56F0BC18FC25B7D8DE4DA "点击放大")

结合业务代码查看，可以看到是因为在EntryAbility.ets文件下onCreate()中做了耗时操作。耗时操作建议通过异步任务延迟处理或者放到其他线程执行，以降低主线程负载，缩短应用冷启动首帧完成时延。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/EX2QDWVeRKyesHJUAa4isA/zh-cn_image_0000002793023336.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=29A75CA5B7A699FB3D1FD9D5CA2BB1BBBB316E27AFFBE0D7052BDEE4D6051610)

更多应用冷启动优化方案，请参考[应用冷启动时延优化](../best-practices/bpta-application-cold-start-optimization.md)。
