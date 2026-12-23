---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-frame-case
title: 案例：使用Frame模板分析应用卡顿问题
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 卡顿丢帧分析 > 案例：使用Frame模板分析应用卡顿问题
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:48+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:3eb4059036d6906feaee0be3786e88b2658f96a3372bad857b40c00fd9dd66af
---

本案例介绍如何判断应用存在卡顿帧，再通过调用栈和Trace信息分析应用运行逻辑，找出应用卡顿的原因。

应用卡顿分析基础功能请参考[Frame分析](ide-insight-session-frame.md)。

## 分析步骤

分析应用卡顿类问题步骤如下：

1. 确认是否存在卡顿帧。
2. 若存在卡顿帧，根据调用栈和Trace等信息进一步确定问题点。

## 分析Frame数据

### 分析应用是否存在卡顿

1. 框选Frame泳道，窗口下方的**Statistics**区域中会以进程维度对选定时间段内的Frame信息进行统计，当Jank Count大于0时，说明存在卡顿帧。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/bjYA83OtQQi1VuJrOTwiIA/zh-cn_image_0000002810590880.png?HW-CC-KV=V1&HW-CC-Date=20261223T001548Z&HW-CC-Expire=31536000000&HW-CC-Sign=E35A4746F83EADD8F9154CCF58BB6B1FBBC5051C763FE0B81581E6EA8CCF242A "单击放大")
2. 找到**Statistics**区域中存在卡顿帧的进程，点击进程名称后方跳转按钮，跳转到**Frame List**区域。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/GpSpvSjXTQCyXfsdB6iHEg/zh-cn_image_0000002838710801.png?HW-CC-KV=V1&HW-CC-Date=20261223T001548Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC25866B29038EDD82A29EBE016C111064F683D54ED800702E21344AAA5D82D6 "单击放大")
3. Frame List区域会展现该进程对应的Frame列表。在Frame List区域中对卡顿丢帧类型（Jank Type）进行升序排序，单击Frame List页签中任意一卡顿帧，直接跳转到该帧且泳道上该帧被反选。

   **说明** 

   * 在带**RS Frame**和**App Frame**标签的子泳道中，正常完成渲染的帧显示为绿色，出现卡顿的帧显示为红色。
   * AppDeadlineMissed：App侧的卡顿。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/QtUjD-LkTgGHPm6LM3C2Rw/zh-cn_image_0000002810430880.png?HW-CC-KV=V1&HW-CC-Date=20261223T001548Z&HW-CC-Expire=31536000000&HW-CC-Sign=71D9D6D39A89AB3CA3558B9FB92DD82A825C3851CA0ECB7507D1AD575284BC95 "单击放大")
4. 点选该卡顿帧，窗口下方的**Details**区域中显示卡顿帧的关键信息。右侧应用进程前方跳转按钮可以跳转到应用进程Trace。
   * Expected Duration：一帧绘制的期望耗时。与fps的大小有关，如fps为120，对应的Vsync周期为8.3ms，即App侧/Render Service侧的帧耗时，一般需要在8.3ms以内。
   * Actual Duration：一帧绘制的实际耗时。

   如下图，可以看到该帧的期望耗时为8ms 330μs，实际耗时为44ms54μs，远远超过了期望耗时，因此被识别为卡顿帧。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/3owYP6lyR1m4ol3CN5J31w/zh-cn_image_0000002810590876.png?HW-CC-KV=V1&HW-CC-Date=20261223T001548Z&HW-CC-Expire=31536000000&HW-CC-Sign=69E7B3FE1E0EE1E4BCED910B0324D4EBFC21C394798BB6F4437D066916DD2CFB "单击放大")
5. 框选该异常帧时间范围，结合**ArkTS Callstack**泳道、**Callstack**泳道和**Trace**等信息进一步分析异常点。

### 案例：分析应用卡顿原因

1. 找到并框选要分析的异常帧，查看**ArkTS Callstack**泳道分析ArkTS侧耗时函数。优先查看主线程调用栈，即线程号与进程号一致的ArkVM子泳道。可以看到ArkTS侧一些方法的耗时。
2. 查看下图调用栈，除(program)外，其他调用栈耗时小于一帧绘制的期望耗时8.3ms（被调优的设备fps为120），因此该卡顿帧主要分析调用栈(program)的耗时。

   (program)代表程序执行进入纯Native代码阶段，该阶段无ArkTS代码执行，也无ArkTS调用Native或者Native调用ArkTS情况，一般很难通过这里分析出有效的信息，需要切换到Callstack泳道看具体的调用栈信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/1S8sEEq7REm2gUaM44FW4w/zh-cn_image_0000002838590789.png?HW-CC-KV=V1&HW-CC-Date=20261223T001548Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DCDEC287FE9961919CBEAF12F5E05C5ED4FC9EC31E1077B7877A38697FE0B69 "单击放大")
3. 切换到**Callstack**泳道，查看Callstack泳道的主线程（线程号与进程号一致）子泳道，滑动观察下方Heaviest Stack区域“%”列中占比最大的函数调用栈，Category中亮色代表开发者调用栈，灰色代表系统调用栈，可以看出下图中耗时主要在系统侧的so，无法识别具体异常原因，接下来进一步分析应用进程Trace。

   **说明** 

   也可通过底部的“Call Trees”选择框来隐藏系统调用栈，减少干扰信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/uusSnMy-ToehgifOQfCEEg/zh-cn_image_0000002838590793.png?HW-CC-KV=V1&HW-CC-Date=20261223T001548Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCF48D60385AB57F9930A37B5BC16F70B2B17E1DAAC46E04DD0565DED533ED9A "单击放大")
4. 切换到应用进程Process泳道，查看主线程（线程号与进程号一致）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/AM7_e5uqTfGODkBk2Fw5KA/zh-cn_image_0000002810430884.png?HW-CC-KV=V1&HW-CC-Date=20261223T001548Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2144AB765F3A569D10E4AB3B9AFDC8581A23266833ABC256181DE77A156EACD "单击放大")
5. 窗口下方详情区可查看到Trace统计信息列表，逐层展开耗时最长的Trace，定位到主要耗时是在3次H:CreateImagePixelMap。接下来进一步分析这3次H:CreateImagePixelMap耗时的原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/Y7-I6RALTQeCHEofKZQJkQ/zh-cn_image_0000002838710809.png?HW-CC-KV=V1&HW-CC-Date=20261223T001548Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F833B836F49DC759BAC48FD7C3DA359AA2CF4CF23B27618C2EF8B89FC00F071 "单击放大")
6. H:CreateImagePixelMap和图片加载相关，再结合业务代码查看，可以看到是因为同步加载网络图片，建议修改为异步加载。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/prsN2ZFDRkSVj79R6jVFdQ/zh-cn_image_0000002838710805.png?HW-CC-KV=V1&HW-CC-Date=20261223T001548Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF58A37227FD1173B0B74A5BD318469832B8BFEB3A635C6FFFDF35FD4CF62E42 "单击放大")

   **说明** 

   一般情况下，图片加载流程会异步进行，以避免阻塞主线程，影响UI交互。不建议图片加载较长时间时使用同步加载。
