---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-launch-case
title: 案例：应用冷启动首帧完成时延问题分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 冷启动：Launch分析 > 案例：应用冷启动首帧完成时延问题分析
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:38+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:5a023ecf00a3d09adf3f36df3232f98bab94c6ce613ba019b218772e074475ac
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
2. 创建模板后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/QrLBNCiHSMmFqQ4UXW07rA/zh-cn_image_0000002793023370.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C241E856AD5FD8B73F1D2A290F56A759FCDED6443FC75A6F6799E17A1310F0F "单击放大")切换启动模式为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/_Kt3lZ6VTgmNWLEOWKlY9Q/zh-cn_image_0000002821823277.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7701BFFED380C3E87A21915DDB4D6EB5322FFD92665154470268F936EE11CA6 "单击放大")手动启动。
3. 在工具控制栏中点击齿轮图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/9KI0l9wjTpC8yixTKvls9Q/zh-cn_image_0000002792863374.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=86A5ABD1000A6ABBD37B3824F3A2E6929F0B4C541CBB72DDD0D54728F8B70FDD "单击放大")后勾选Hitrace > multimodalinput。用于采集多模子系统的trace信息，这部分信息会包含硬件传递过来的离屏信号，即多模子系统收到点击离手事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/WlHGi2UwQ7KIdFWgbtf0Xw/zh-cn_image_0000002793023334.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=6409A2DD78C56DB549C6AB37C02D735E7D62D925007EDFE4EC434FD5EDD924C3 "单击放大")
4. 点击三角按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/Jrwx86mkQEaL2xDCahpTiQ/zh-cn_image_0000002821743295.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=54581BF722B46226C82646DB08250CFE3DC519F435D68DCCA3F89EE74838EFCF "单击放大")即开始录制。等待界面出现弹窗提示启动应用后，需要手动点击设备上的应用图标启动应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/aWeRXMIbR_Gp1hPHpbHrZg/zh-cn_image_0000002792863376.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6E97148386C057475A1CA8530E905363804E35DA778E1506CCE6274EFB51B8C "单击放大")
5. 待右侧泳道全部显示recording则表明正在录制中，等待应用冷启动结束后可以点击下图中方块按钮或者左侧停止按钮结束录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/MTqG0sYVSMuP_W9jyYk6uQ/zh-cn_image_0000002793023362.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=11F59764AC37D2767BA1742BCC65D32183D9EF83DC46B3219446D40C7DF25334 "单击放大")

## 分析Launch数据

### 确认首帧完成时延起止点

**冷启动首帧完成时延起点确认：**

首帧完成时延起点是用户点击桌面应用图标离手的时刻，即多模子系统收到硬件传递过来的离屏信号的时刻。

由于离屏信号对应的trace点耗时较短且不方便记忆。因此，需要优先找到桌面进程收到点击离手事件的trace点（H:DispatchTouchEvent）来辅助定位首帧完成时延的起点位置。具体步骤如下：

1. 找到桌面进程收到点击离手事件的trace点（H:DispatchTouchEvent）。在Profiler面板点击搜索框选项区选择**Search Unit Data**搜索泳道数据，在搜索框中输入H:DispatchTouchEvent后回车，通过点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/F8aORZt7QNCdgRgmzf0UaQ/zh-cn_image_0000002792863388.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FF8838DC1CBA074444B4A526BF2709E7587BE72A900A8EA1899D4CA4AFE720F "单击放大")或者![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/zT_rhNdRSB6AqPIF2jKJDA/zh-cn_image_0000002821743299.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B1FE6801DB3066CF1D4A0FD28D6BFE31D67A31E0D9381360C583A8447C1A21C "单击放大")按钮切换搜索结果，找到桌面进程泳道（ohos.sceneboard）中type=1（0：手指按下；1：手指抬起；2：滑动）的H:DispatchTouchEvent点并添加标记，为方便后续查找，可以通过双击标记，在弹出的标记属性框中修改标记描述为点击离手事件。该trace点就代表桌面进程收到点击离手事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/SLo-3vT0QHOuveSg07Plcg/zh-cn_image_0000002792863384.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=85A47BD76FC28256661AF686E2C90990769DE8BB31A2ADB3548C1970375D1C64 "单击放大")
2. 搜索多模子系统泳道（mmi\_service）。点击搜索框选项区选择**Search Units搜索泳道**，在输入框中输入mmi\_service后回车，该泳道可能有多条，需要通过点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/0UUl3xj2SQacQNRk4ptceA/zh-cn_image_0000002821823301.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=98D546E60F9D362C538664D10C1D2E825D78312D50D4C20F815F970F2502341C "单击放大")或者![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/8WnEdr3yT1W3jdScJ6x3Bg/zh-cn_image_0000002821743297.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B464026E084EAB73F17B8C8F16AC0767F5EDD35E54AEB143EB6F6D87DDE9057 "单击放大")按钮切换搜索结果，找到包含trace片段的mmi\_service泳道。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/D2zsxKciR0OGGKJ9AjE2iw/zh-cn_image_0000002792863368.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACCB5562BC51DEE8EC65D075FA2AA7621161010411CA281AF2BB806C99DF4373 "单击放大")
3. 借助桌面进程收到点击离手事件trace点，继续定位多模子系统收到点击离手事件的trace点。

   在mmi\_service泳道中找到位于点击离手事件标记位置前方的CPU Running条块（此段时间表示多模子系统正在运行），在该条块下方找到H:service report touchId:{id}, type: up（或H:service report pointerId:{id}, type: button-up）的trace点并添加标记，然后修改标记描述为首帧完成时延起点。该trace点代表的是多模子系统收到点击离手事件，即冷启动首帧完成时延的起点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/mmD3aONbSuCELOlhbYkqDQ/zh-cn_image_0000002821743287.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=D956AD03E881DC32B52736EB1A6ABE09174FC38F74A2F25D52BFCA52FEDBED7F "单击放大")

**冷启动****首帧完成****时延止点确认：**

首帧完成时延止点是应用进程启动后收到的首个硬件垂直同步信号的时间点，即Render Service（统一渲染服务进程）将应用首帧渲染结果呈现到屏幕上的结束点。定位首帧完成时延止点具体步骤如下：

1. 找到应用进程启动后的首个垂直同步信号trace点H:ReceiveVsync，这个trace点代表应用的首帧开始绘制。选择应用进程子泳道，点击搜索框选项区选择**Search Unit Data**搜索泳道数据，在输入框中输入H:ReceiveVsync后回车，找到第一个H:ReceiveVsync点。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/kMz665K_RaCyMEnCsbgBCA/zh-cn_image_0000002793023364.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=6820D32090BC5A13163715E2072CBC3237000F481353E742641D261032F3DE2F "单击放大")
2. 应用进程启动后收到首个垂直同步信号时，会通知Render Service进程进行图形渲染，因此需要优先找到应用进程通知Render Service进程进行图形渲染的三个trace（H:FlushMessages > H:SendCommands > H:MarshRSTransactionData）。由于这三个trace耗时较短，不便查看，因此需要使用搜索功能来确定。框选H:ReceiveVsync trace点，点击搜索框选项区选择**Search Units Data**搜索泳道数据，在输入框中输入FlushMessages后回车。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/UTB3IqSeQ5K0N4UMEIEtKg/zh-cn_image_0000002821823291.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA0E01D13D6E6B54468DE8EFD8BB37EBBC3C2EB34157F0360F9339D64A2DC669 "单击放大")
3. 找到trace点H:FlushMessages（代表绘制消息） 后，继续在该trace点下方逐层分析，先找到trace点H:SendCommands（代表发送绘制指令给Render Service进程进行图形渲染），在下方再找到trace点H:MarshRSTransactionData（代表发送了绘制指令），这3个trace点就代表应用进程通知Render Service进程进行图形渲染的流程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/8sXfRTRKSOOXoPAV5f8hBw/zh-cn_image_0000002821743315.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED68571EF02D21CF0F7AA21B478671E3CEC670E091F96680C5DEB0D2F270C446 "单击放大")
4. 接着需要找Render Service进程收到应用进程首帧渲染通知的trace点，点击H:MarshRSTransactionData条块，“Slice Detail”区域可以查看该trace详情，包括trace名称、所属进程等。点击“Slice Detail”区域中Name后方跳转按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/iiQphrl9RImqD_0oWtddhg/zh-cn_image_0000002821743289.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=4843CCF5FD0F0EE555432922D9706A21F8D18A19230CD352BA06063064C83FB8)跳转到render\_service泳道的H:RSMainThread::ProcessCommandUni trace点并添加标记，然后修改标记描述为收到渲染通知。该trace点就代表Render Service进程收到应用进程首帧渲染通知。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/O3B_qJ1QRsaAJBKxG37jew/zh-cn_image_0000002792863378.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3FEE5B610A8A1965FCB65B8DB9A2991950D6FCF6CF416B1F6CBB7DFB1AC2D11 "单击放大")
5. 接着找到Render Service将应用首帧提交硬件上屏的trace点，该操作在Render Service送显线程（CompThread）中完成。点击搜索框选项区选择**Search Units**搜索泳道，在输入框中输入CompThread后回车，查找位于收到渲染通知标记位置后方的第一个H:CommitLayers并添加标记，然后修改标记描述为提交硬件上屏。该trace点代表Render Service将应用首帧提交硬件上屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/tSE-6-voQn2HHoBigxTOmw/zh-cn_image_0000002793023360.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=45BFA109467B76B2ECEFB6244B216279F4A53866C339183CB5FC64F639C9B487 "单击放大")
6. 最后找到Render Service将应用首帧渲染结果呈现到屏幕上的trace点，该操作在PresentFence中完成。点击搜索框选项区选择**Search Units**搜索泳道，在输入框中输入PresentFence后回车，查找位于提交硬件上屏标记位置后方的第一个H:Waiting for PresentFence，该trace点代表Render Service将应用首帧渲染结果呈现到屏幕上，trace点的结束位置就是冷启动首帧完成时延的止点，在此处添加标记并修改标记描述为首帧完成时延止点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/QQzZcz9xSAOndfcphXKOXg/zh-cn_image_0000002821823293.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A0843BC6C3F1FCB2A88BCD6BA40ED0E7D89FC248632769F9A83F76EAC477604 "单击放大")

### 案例：应用首页加载耗时较长导致应用冷启动首帧完成时延不达标

**说明** 

* 本案例基于应用进程启动过程中，在Ability的生命周期回调函数中做了耗时操作。
* 预期冷启动首帧完成时延不超过600ms。

框选应用冷启动首帧完成时延起止点位置，通过框选区间的时间长度看出，冷启动首帧完成时延超过800ms，比预期的600ms长。

切换到应用进程Process泳道，查看主线程（线程号与进程号一致）的trace。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/L5jU0LMJTLiOK8z0LK1gUQ/zh-cn_image_0000002793023350.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=078A58B0363A8B9D070035D639A23B9D11E7720CEA986BE74B486018DE136B3A "单击放大")

下方详情区展示Details信息，包括trace名称、起始时间、持续时长。将持续时间（Duration）降序排序，可以看到主要耗时在H:void OHOS::AbilityRuntime::UIAbilityThread::HandleAbilityTransaction，该阶段主要是AbilityStage/Ability的启动生命周期在执行相应的回调。从这里可以看出，是因为AbilityStage/Ability启动生命周期的回调执行时间较长。接下来需要分析调用栈，通过调用栈分析回调执行时间长的原因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/sOiYLxcoTvip51xrx00cdw/zh-cn_image_0000002793023366.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=54BBA0A12C4387C9831528694498150FA1F607903F92F2668C9532B532CEB3D8 "单击放大")

接着切换到ArkTS Callstack泳道分析ArkTS侧耗时函数。优先查看线程号与进程号一致的ArkVM子泳道（该泳道为主线程调用栈），可以看到ArkTS侧一些方法的耗时。从下图中可以看到ArkTS侧无函数执行，需要切换到Callstack泳道看ArkTS和Native混合函数调用栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/wT3g8q25R1ywYX8Xqkr_wg/zh-cn_image_0000002821743279.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=B93A6D8A192CB9804F2CDA0912CD7A0FAF5261D5B9C6F9DB05DE6448AC69148E "单击放大")

最后切换到Callstack泳道，查看Callstack泳道的主线程（线程号与进程号一致）子泳道，查看下方Heaviest Stack区域，滑动观察权重占比最大的函数调用栈，定位到耗时主要是EntryAbility.ets文件下第79行代码引起，双击该栈帧可以直接跳转到源码文件的对应位置上。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/hhrylyKSRqW3BTqkBipv1w/zh-cn_image_0000002821743281.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=475E0198208417BCCFC534F30097DB93C83763404F711CBC4E4C516BFCBB6C9A "单击放大")

结合业务代码查看，可以看到是因为在EntryAbility.ets文件下onCreate()中做了耗时操作。耗时操作建议通过异步任务延迟处理或者放到其他线程执行，以降低主线程负载，缩短应用冷启动首帧完成时延。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/D8Rtk0uIQCWexAC7q1VSnw/zh-cn_image_0000002793023336.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5CA6BDEA12C00957B48A66A92DA8BDDFAB7A3DB393F5F1E073032FB1975872D)

更多应用冷启动优化方案，请参考[应用冷启动时延优化](../best-practices/bpta-application-cold-start-optimization.md)。
