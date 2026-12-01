---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-insight-session-time
title: 基础耗时分析：Time分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > 基础耗时分析：Time分析
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:40+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:3e3ba8d8566842184161a6f100ab7f1dcb6fa3e342ae9a3345f3300504ecd0fe
---

## 功能介绍

开发应用或元服务过程中，如果遇到卡顿、加载耗时等性能问题，开发者通常会关注相关函数执行的耗时情况。DevEco Profiler提供的Time场景分析任务，可在应用/元服务运行时，展示热点区域内基于CPU和进程耗时分析的调用栈情况。

Time模板支持的泳道包括：User Trace、Callstack。

## 函数耗时分析及优化

在设备连接完成后，可按照如下方法查看耗时分析结果：

1. 构建应用前请参考模块级[build-profile.json5文件](ide-hmos-hvigor-build-profile.md)，增加strip字段并赋值为false，不移除当前模块.so文件中的符号表、调试信息。采集函数栈解析符号需要附带符号表信息，无符号表信息可能采集不到函数名称，因此请按照下图进行配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/XtXjZ35sTYO799iroCND_w/zh-cn_image_0000002820681039.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFD99D66AA35EA299C0403A3F7F475ECE4C113F5EE5405E75DFE4AA05779ECB8)
2. 创建Time任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](ide-hmos-deep-recording.md)，或在会话区点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/yTeRQOgkSVKY4RDudmEdrw/zh-cn_image_0000002791841100.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=826786CB59571F8520B008DE0344F49AE4230EFC18D4C8EC68D9D1692D6FF512)图标，导入历史数据。在录制前单击录制按钮旁![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/NW2jLqinTxiAVJMpRa_u0A/zh-cn_image_0000002792001070.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C6DF9A5FCEE55217148DE1FF348363A94EFC75EC36DD66988D0473808D3DC9D)按钮，点击**录制设置**指定要录制的泳道。
   * **User Trace**：用户自定义打点泳道，基于时间轴展示当前时段内用户使用hiTraceMeter接口自定义的打点任务的具体运行情况。
   * **Callstack**：ArkTS和Native混合函数调用泳道。基于时间轴展示各线程的CPU使用率，以及在一段时间内的混合调用栈。调用栈类型会分为开发者或系统的ArkTS以及Native代码两类。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     Callstack基于采样模式采集数据，默认采样间隔是500微秒。耗时小于500微秒的函数，Details区域时间相关数据可能存在误差，可通过录制过程中多次触发该函数，根据其耗时百分比判断是否为热点函数。

   **说明** 

   * 将鼠标置于泳道任意位置，可查看到对应时间点的CPU使用率。
   * 单击任意泳道名称后方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/DmHsSIbISOWG19t0NiHVAw/zh-cn_image_0000002791841096.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F29FC6A6694FCBC97782791E70A9557F99557B4B0D2A46167AAFE2AF2468F1A "点击放大")可将其置顶。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/9sD5MXdJQJCQ9pPMfK-nzQ/zh-cn_image_0000002820721041.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=93556D403319CDD87E78AF332F43EBDA19A29C271A8560EC5DB8E5980EE7D8C7 "点击放大")
3. 在**Callstack**子泳道上长按鼠标左键并拖拽，框选要展示分析的时间段。**Details**区域会显示所选时间段内的函数栈耗时分布情况，**Heaviest Stack**区域会展示出**Details**区域选择节点所处的耗时最长的完整调用栈。函数栈耗时分布有两种展现方式：调用树（默认展示方式）、火焰图。
   * 在调用树中，“Weight”字段表示当前函数的总执行时间，“Self”字段表示函数自身的执行时间，两者之差为当前函数所调用的子函数执行时间之和，“Average Duration”字段表示函数自身的平均执行时间，“Category”字段表示函数调用类型。
   * 打开页面上方的**火焰图**开关，函数调用栈将以火焰图的形式展示。其中，横轴表示函数的执行时长，纵轴表示调用栈的深度。

     **说明** 

     + 火焰图条块支持搜索，搜索结果不匹配的条块会被置灰。
     + “Ctrl+鼠标滚轮”的操作，或单击该区域右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/gbC1vW_uSHWS-xgrLqkMUQ/zh-cn_image_0000002820721027.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=713CA7A72BADBA555FF0F2F0F44F4D9729C71E4CB2B5C57BC83BF908F2849F53 "点击放大")、![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/JqXLpdApSeeVgE9mwmtnCQ/zh-cn_image_0000002820721035.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=151E6407DE075CE50ACBDE2FDA4B4ADE2D738F5F44ACC0DB78765E719B297E7E "点击放大")可放大和缩小火焰图的时间轴比例，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/D45qSCxeSBK9ic60AjjjCw/zh-cn_image_0000002791841104.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=99EF17239DB1DC7D28DCA053DC2837182415C4BC410AB5B05D543F7103906BDA "点击放大")可恢复时间轴比例为初始状态。
     + “Shift+鼠标滚轮”的操作可左右横向调整可视区间，单独操作滚轮可上下纵向调整可视区间。
     + 选中节点，单击该区域右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/rHnlG0XaTA6QE8mEa0q8UQ/zh-cn_image_0000002792001064.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A1712409B18AB835C7AE655795AB7DCB45C01A7C13B140ACAC490118053D75F "点击放大")，点击添加面包屑。添加面包屑后，该节点成为根节点，耗时占比为100%，子节点的耗时占比相对于该节点重新计算。
     + 在火焰图中选中任一节点，使用“Alt+左键”可将该节点左置底并将其占比放大到100%，其上从属节点按同比例放大显示。该快捷操作同样适用于列表方式，用于将指定节点置顶并截取所属下级节点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/w60HF2SFR7uDdkFe9GS86g/zh-cn_image_0000002820681041.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=A04D68735E058E1FAF0AF7A2BEC51622ED0F0C9E904D7F52369CB2ED880F7C3D "点击放大")
4. 在**Callstack**泳道上长按鼠标左键并拖拽，框选要展示分析的时间段。
   * **Summary**列表展示框选时段内，所有Native线程的CPU占用率的峰值、谷值、平均值。
   * **Callstack**列表展示框选时段内，所有Native线程的函数热点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/V3ws0nXLSryswmvWTo6CFA/zh-cn_image_0000002791841092.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B3F3F198AEB12FCB3D54DF3A8D0C25D2E02A6506B53B7FEE74E42D3528BF570 "点击放大")
   * 悬浮到节点，显示以此节点为根按钮，点击添加面包屑。添加面包屑后，该节点成为根节点，耗时占比为100%，子节点的耗时占比相对于该节点重新计算。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/sFd98juFQkq2OcWzuk2OBw/zh-cn_image_0000002820681023.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FCFBD6AD9B6F17FDA87788A38703C8E6426E5E045293A991CD529112B4A28CB "点击放大")

## 离线符号分析

DevEco Profiler提供离线符号解析能力，基于携带符号表信息的so库进行分析，可把符号地址解析为具体函数名称，便于定位函数位置。

对于有so库路径和偏移地址的采样数据，如图所示，通过导入对应的携带符号表信息的so库进行解析，补充release so库中缺失的符号表信息（包括系统so库，用户自编译的so库，三方库）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/7FU27xK0R_eWTYjHZuq6Hw/zh-cn_image_0000002791841098.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBB9124BD3B8406813FDF44452120B869D475EDFCC43B11C2EDC84576200A418 "点击放大")

您可以通过点击工具栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/zZTeuwtnTIScWVjlzD7Y9A/zh-cn_image_0000002792001062.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=93A6D2B11E6D883B402F011FDE228734F0BBF3A58F3056718E25438225D06FD6 "点击放大")按钮，导入包含debug信息的so库。

**说明** 

* 离线导入携带符号表信息的so库，需要严格保证与release版本的so库保持同一优化等级（如-O1, -O2, -O3等）。可以在CMakeLists.txt文件中查看或配置编译优化等级。
* 离线导入携带符号表信息的so库，需要尽可能与release版本的so库编译选项保持一致，防止so库起始地址不一致，影响解析正确性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/4O-3ibCrRB6Nt5om6d2ZTw/zh-cn_image_0000002820681027.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E2F1D75EEE29C16DA366574935342083A6E7EEA93EE0B4E400C6C37A12E7BC7 "点击放大")

## 查询自定义打点信息

相较于异步调度，DevEco Profiler当前基于采样分析的Time任务更善于分析同步性能问题。如开发者需要分析异步调度延时等问题，可先在ArkTS代码中进行自定义打点，当元服务/应用在Time分析过程中触发打点后，DevEco Profiler会将这些打点的Trace数据解析后，以任务方块形式呈现在“User Trace”泳道中。

单击**User Trace**泳道的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/tGbxcbZuTWCwaH9fpvLcwA/zh-cn_image_0000002820681035.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DE8CCEE7C670369B673AB30458786398D9738DB3CBFAD097D49E802EBD271CA "点击放大")图标下拉列表，可以设置子泳道是按照Task Name维度还是Thread ID维度显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/WrldK_40TnuEvsEGQjR3-A/zh-cn_image_0000002791841090.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=B92A164E7C0615E35384F0ED5EE8771588342A4D870924FA3B0BBDA08672EEEB "点击放大")

在**User Trace**子泳道上长按鼠标左键并拖拽，框选要展示分析的时间段，获取该时间段内的用户打点信息。

* **Statistics**页签：显示当前任务泳道在所选时间段内的打点任务统计信息，包括任务的名称、同一任务执行的次数、平均持续时长、最长持续时间和最短持续时间。通过这些统计信息，开发者可直观地了解打点任务的执行频率、持续时间偏差等，方便定位。
* **User Trace**页签：将所选时间段内的所有任务都一一列举出来，包括任务的名称、ID、起始/结束时间、持续时长等。

单击**User Trace**子泳道中的任意一个任务块，**Details**区域将展示该任务块的详细信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/ETpuUxwqQkGDXrehF_Vu_A/zh-cn_image_0000002820681031.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=C876684B51C7E91BACA8E514DCF958DD0B1A71E5AF338A89BA537627C3EBD4C3 "点击放大")
