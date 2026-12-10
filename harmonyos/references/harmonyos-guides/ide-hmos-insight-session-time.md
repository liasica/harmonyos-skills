---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-insight-session-time
title: 基础耗时分析：Time分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > 基础耗时分析：Time分析
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:07+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:b9acdacd54c9b5baf4ba904ce2fb2ab29a64894d5b6a21dba896849344b9491d
---

## 功能介绍

开发应用或元服务过程中，如果遇到卡顿、加载耗时等性能问题，开发者通常会关注相关函数执行的耗时情况。DevEco Profiler提供的Time场景分析任务，可在应用/元服务运行时，展示热点区域内基于CPU和进程耗时分析的调用栈情况。

Time模板支持的泳道包括：User Trace、Callstack。

## 函数耗时分析及优化

在设备连接完成后，可按照如下方法查看耗时分析结果：

1. 构建应用前请参考模块级[build-profile.json5文件](ide-hmos-hvigor-build-profile.md)，增加strip字段并赋值为false，不移除当前模块.so文件中的符号表、调试信息。采集函数栈解析符号需要附带符号表信息，无符号表信息可能采集不到函数名称，因此请按照下图进行配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/lfaNtSguTsStTXtqABoQ7A/zh-cn_image_0000002798751066.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6C37A0BDEC890C733A035B11A23462C752E6F00BEA82EB5C095D232598539BF)
2. 创建Time任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](ide-hmos-deep-recording.md)，或在会话区点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/5we_LPsfRVOYO22kGkb5UQ/zh-cn_image_0000002827031033.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A2316F45D6422853C25B518771FA967D276CAFC5D64B83111E16EA3C4D5E265)图标，导入历史数据。在录制前单击录制按钮旁![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/wN9vBWjvQRqiqcCRFjcb4w/zh-cn_image_0000002798751070.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEFAA4E2A02603CE657538F82455FE29320235EAF9D8C6E2D7F0A2C0B0B084B7)按钮，点击**录制设置**指定要录制的泳道。
   * **User Trace**：用户自定义打点泳道，基于时间轴展示当前时段内用户使用hiTraceMeter接口自定义的打点任务的具体运行情况。
   * **Callstack**：ArkTS和Native混合函数调用泳道。基于时间轴展示各线程的CPU使用率，以及在一段时间内的混合调用栈。调用栈类型会分为开发者或系统的ArkTS以及Native代码两类。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     Callstack基于采样模式采集数据，默认采样间隔是500微秒。耗时小于500微秒的函数，Details区域时间相关数据可能存在误差，可通过录制过程中多次触发该函数，根据其耗时百分比判断是否为热点函数。

   **说明** 

   * 将鼠标置于泳道任意位置，可查看到对应时间点的CPU使用率。
   * 单击任意泳道名称后方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/reXZRQa_RduvvTNym6xaVQ/zh-cn_image_0000002827190993.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=F623ED202A24583CB87FAE9423ABD3002F0ED56288255A5071351B4FBFD578EC "单击放大")可将其置顶。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/76rfLjPsS8Wgh8Zgv7F4qw/zh-cn_image_0000002798591146.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=B63F0A38C570F0C1C4CC77850B1332ADC9A7B17AA3C50AFDB5D25BBC7BFC0B91 "单击放大")
3. 在**Callstack**子泳道上长按鼠标左键并拖拽，框选要展示分析的时间段。**Details**区域会显示所选时间段内的函数栈耗时分布情况，**Heaviest Stack**区域会展示出**Details**区域选择节点所处的耗时最长的完整调用栈。函数栈耗时分布有两种展现方式：调用树（默认展示方式）、火焰图。
   * 在调用树中，“Weight”字段表示当前函数的总执行时间，“Self”字段表示函数自身的执行时间，两者之差为当前函数所调用的子函数执行时间之和，“Average Duration”字段表示函数自身的平均执行时间，“Category”字段表示函数调用类型。
   * 打开页面上方的**火焰图**开关，函数调用栈将以火焰图的形式展示。其中，横轴表示函数的执行时长，纵轴表示调用栈的深度。

     **说明** 

     + 火焰图条块支持搜索，搜索结果不匹配的条块会被置灰。
     + “Ctrl+鼠标滚轮”的操作，或单击该区域右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/6TafnwExSxOm3L_ewNBb2g/zh-cn_image_0000002798751058.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CEC9F66E27BB94CA1394D4D0D96D124B0BAF5FBEC0FB3956F269216DC9A1E5E "单击放大")、![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/mDSQq8pfQ8CPV0Rb_R3NIA/zh-cn_image_0000002798751062.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3EE451E44AD29E72B102B0F2F53C8201183A0691E126FCFCD3506CC8874A049 "单击放大")可放大和缩小火焰图的时间轴比例，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/3h5nCRo0R3Sg1j-mFw6e2g/zh-cn_image_0000002798591140.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCB192CFEFF6F0AC3364ED99571189E81F4BB3C8F91F29131AEB3C080EDB2F50 "单击放大")可恢复时间轴比例为初始状态。
     + “Shift+鼠标滚轮”的操作可左右横向调整可视区间，单独操作滚轮可上下纵向调整可视区间。
     + 选中节点，单击该区域右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/ORW0FTAMQT2ljtYkqS7qlQ/zh-cn_image_0000002798591142.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=23C5B6428D4C21EC4909C75BE1129EE5EA1B29C6DA75643CA06D23779A14CE5E "单击放大")，点击添加面包屑。添加面包屑后，该节点成为根节点，耗时占比为100%，子节点的耗时占比相对于该节点重新计算。
     + 在火焰图中选中任一节点，使用“Alt+左键”可将该节点左置底并将其占比放大到100%，其上从属节点按同比例放大显示。该快捷操作同样适用于列表方式，用于将指定节点置顶并截取所属下级节点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/eB3wJrmnQQWtVNAz_ZKqVg/zh-cn_image_0000002798751060.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=27E2ACAD3EA03C4A9F3FDA2C4EF5318D13C816FA6B62362495F2998007E9E024 "单击放大")
4. 在**Callstack**泳道上长按鼠标左键并拖拽，框选要展示分析的时间段。
   * **Summary**列表展示框选时段内，所有Native线程的CPU占用率的峰值、谷值、平均值。
   * **Callstack**列表展示框选时段内，所有Native线程的函数热点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/DujHBZbCQDu2sDljxuAm1Q/zh-cn_image_0000002827190987.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=209417B21929C8F00838811A1D5265C8CD048E5E755B51F48A015B8FAE485508 "单击放大")
   * 悬浮到节点，显示以此节点为根按钮，点击添加面包屑。添加面包屑后，该节点成为根节点，耗时占比为100%，子节点的耗时占比相对于该节点重新计算。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/IfrwxRoKRi2rBmSd6fHang/zh-cn_image_0000002827031041.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=E40164AB9E6A125B60E6063663219C1C0F09C435D9CC4D1348C0D4B22CE4B27D "单击放大")

## 离线符号分析

DevEco Profiler提供离线符号解析能力，基于携带符号表信息的so库进行分析，可把符号地址解析为具体函数名称，便于定位函数位置。

对于有so库路径和偏移地址的采样数据，如图所示，通过导入对应的携带符号表信息的so库进行解析，补充release so库中缺失的符号表信息（包括系统so库，用户自编译的so库，三方库）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/hAWqoipNS1Kp26Gb064fQA/zh-cn_image_0000002827031031.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F6E386232626BDEBC531ED6986F353048579C5628EE9A30BA085976DD5A5C82 "单击放大")

您可以通过点击工具栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/wgwcdJZqT-my2JcgsioSyQ/zh-cn_image_0000002827031039.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=F50AE31D6B2776FC19E1B1B0B5B71429CE76289AA6F50C6DF5A3C8435D1736A6 "单击放大")按钮，导入包含debug信息的so库。

**说明** 

* 离线导入携带符号表信息的so库，需要严格保证与release版本的so库保持同一优化等级（如-O1, -O2, -O3等）。可以在CMakeLists.txt文件中查看或配置编译优化等级。
* 离线导入携带符号表信息的so库，需要尽可能与release版本的so库编译选项保持一致，防止so库起始地址不一致，影响解析正确性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/GIHoU8h0QzqR4hzQ1ugcWA/zh-cn_image_0000002827190983.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4D738CBD55F5F950DF81A6DC651A320EFD8CBCD6630932CD4178CF2ABECB86B "单击放大")

## 查询自定义打点信息

相较于异步调度，DevEco Profiler当前基于采样分析的Time任务更善于分析同步性能问题。如开发者需要分析异步调度延时等问题，可先在ArkTS代码中进行自定义打点，当元服务/应用在Time分析过程中触发打点后，DevEco Profiler会将这些打点的Trace数据解析后，以任务方块形式呈现在“User Trace”泳道中。

单击**User Trace**泳道的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/DSb8pDXnSYWsgQhzdZACYw/zh-cn_image_0000002827190989.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DBFB6E26386E274007002D990462404F33F1888E882D4576E9E78E565EBD872 "单击放大")图标下拉列表，可以设置子泳道是按照Task Name维度还是Thread ID维度显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/v73o0WU8SSeIIuvoselw7Q/zh-cn_image_0000002798751064.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5681D72B4893B8D5A36EB8D8505C2F6EDAEBEEE9F9CFD0E7861ADA36E017910 "单击放大")

在**User Trace**子泳道上长按鼠标左键并拖拽，框选要展示分析的时间段，获取该时间段内的用户打点信息。

* **Statistics**页签：显示当前任务泳道在所选时间段内的打点任务统计信息，包括任务的名称、同一任务执行的次数、平均持续时长、最长持续时间和最短持续时间。通过这些统计信息，开发者可直观地了解打点任务的执行频率、持续时间偏差等，方便定位。
* **User Trace**页签：将所选时间段内的所有任务都一一列举出来，包括任务的名称、ID、起始/结束时间、持续时长等。

单击**User Trace**子泳道中的任意一个任务块，**Details**区域将展示该任务块的详细信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/1hI0e2jHRMG_Soh3BPllgw/zh-cn_image_0000002798591152.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=36DDC96D375DFC602C4A09E29D82175AECE75E49C2E9C7808F0DCBFB038F0146 "单击放大")
