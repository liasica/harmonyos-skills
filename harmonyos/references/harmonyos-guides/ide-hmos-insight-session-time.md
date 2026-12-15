---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-insight-session-time
title: 基础耗时分析：Time分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > 基础耗时分析：Time分析
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:07+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:ba19c68f7711f7b11e290af0055207110eea4c72dacc548f69912a2e60bf645b
---

## 功能介绍

开发应用或元服务过程中，如果遇到卡顿、加载耗时等性能问题，开发者通常会关注相关函数执行的耗时情况。DevEco Profiler提供的Time场景分析任务，可在应用/元服务运行时，展示热点区域内基于CPU和进程耗时分析的调用栈情况。

Time模板支持的泳道包括：User Trace、Callstack。

## 函数耗时分析及优化

在设备连接完成后，可按照如下方法查看耗时分析结果：

1. 构建应用前请参考模块级[build-profile.json5文件](ide-hmos-hvigor-build-profile.md)，增加strip字段并赋值为false，不移除当前模块.so文件中的符号表、调试信息。采集函数栈解析符号需要附带符号表信息，无符号表信息可能采集不到函数名称，因此请按照下图进行配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/48ZaIBHYQAC_MjNadZbiWA/zh-cn_image_0000002798751066.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FF6D0EC803D53CAE4BD8194BA2CC9E5CAE9BB4156FD2D4A368A9092A7B9F7C3)
2. 创建Time任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](ide-hmos-deep-recording.md)，或在会话区点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/fo4_m8SSSRiQoX_DCtypeg/zh-cn_image_0000002827031033.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=D493502948B629CC76D455398E89757B1CEAE055B5D155440E50B3707F2EE36B)图标，导入历史数据。在录制前单击录制按钮旁![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/hOYiMXN4Q_uESizqo-pGlA/zh-cn_image_0000002798751070.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=E920492404B5C54725F9FD5A8695C5CA0286FDDC8D8BEA4F04EF5516EAD96809)按钮，点击**录制设置**指定要录制的泳道。
   * **User Trace**：用户自定义打点泳道，基于时间轴展示当前时段内用户使用hiTraceMeter接口自定义的打点任务的具体运行情况。
   * **Callstack**：ArkTS和Native混合函数调用泳道。基于时间轴展示各线程的CPU使用率，以及在一段时间内的混合调用栈。调用栈类型会分为开发者或系统的ArkTS以及Native代码两类。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     Callstack基于采样模式采集数据，默认采样间隔是500微秒。耗时小于500微秒的函数，Details区域时间相关数据可能存在误差，可通过录制过程中多次触发该函数，根据其耗时百分比判断是否为热点函数。

   **说明** 

   * 将鼠标置于泳道任意位置，可查看到对应时间点的CPU使用率。
   * 单击任意泳道名称后方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/kQGjgopSQduZ5v07JvLkfg/zh-cn_image_0000002827190993.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=77E87B34429F0FA33C52C035820915A7300C69FE42CE57E9813417DD64C4FBBD "单击放大")可将其置顶。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/Qc-4UgMnSeuVvqNwvrd2tQ/zh-cn_image_0000002798591146.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=340FF2E840A6520B8FC1A8B58F890340B49F45AF20D18F871C9BC3E5E7E4A99B "单击放大")
3. 在**Callstack**子泳道上长按鼠标左键并拖拽，框选要展示分析的时间段。**Details**区域会显示所选时间段内的函数栈耗时分布情况，**Heaviest Stack**区域会展示出**Details**区域选择节点所处的耗时最长的完整调用栈。函数栈耗时分布有两种展现方式：调用树（默认展示方式）、火焰图。
   * 在调用树中，“Weight”字段表示当前函数的总执行时间，“Self”字段表示函数自身的执行时间，两者之差为当前函数所调用的子函数执行时间之和，“Average Duration”字段表示函数自身的平均执行时间，“Category”字段表示函数调用类型。
   * 打开页面上方的**火焰图**开关，函数调用栈将以火焰图的形式展示。其中，横轴表示函数的执行时长，纵轴表示调用栈的深度。

     **说明** 

     + 火焰图条块支持搜索，搜索结果不匹配的条块会被置灰。
     + “Ctrl+鼠标滚轮”的操作，或单击该区域右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/6qFgdvdPQWSW0CdJ5GvhIQ/zh-cn_image_0000002798751058.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF085AF66880846B76BF11AAA2BC1022E4C229C44FE9E657D4492E2B792F4716 "单击放大")、![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/6SmqEfbLT_STxTMk_bn8cg/zh-cn_image_0000002798751062.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FB0E55D3B4C26EC7D2B94685E7465FE020A412975DC0F51CF25EC2C57BC7867 "单击放大")可放大和缩小火焰图的时间轴比例，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/JamuYGAtTOODHroVZsPLtQ/zh-cn_image_0000002798591140.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=805AB5AF1A7405EF3F7EEDC89AFB07CFD027C559C4EA7BB58F81792B427C827E "单击放大")可恢复时间轴比例为初始状态。
     + “Shift+鼠标滚轮”的操作可左右横向调整可视区间，单独操作滚轮可上下纵向调整可视区间。
     + 选中节点，单击该区域右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/mnro7-pCQZmkkSBLstOGZw/zh-cn_image_0000002798591142.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AFA20FD8FDB9133BCBB8A8C632971FBA995DDC4850229846F89F10654B3DC9C "单击放大")，点击添加面包屑。添加面包屑后，该节点成为根节点，耗时占比为100%，子节点的耗时占比相对于该节点重新计算。
     + 在火焰图中选中任一节点，使用“Alt+左键”可将该节点左置底并将其占比放大到100%，其上从属节点按同比例放大显示。该快捷操作同样适用于列表方式，用于将指定节点置顶并截取所属下级节点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/CP0lNHR9QtuZIXEppvyk-w/zh-cn_image_0000002798751060.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC3CDC1ADE6EE48B22F45A03F234169970A717B2F13979E5428A88557858F68F "单击放大")
4. 在**Callstack**泳道上长按鼠标左键并拖拽，框选要展示分析的时间段。
   * **Summary**列表展示框选时段内，所有Native线程的CPU占用率的峰值、谷值、平均值。
   * **Callstack**列表展示框选时段内，所有Native线程的函数热点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/9HtFnA-ZTuCliQnPJgG8zA/zh-cn_image_0000002827190987.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=15B62B78C7168C334C2B4B199FF499E5466ED578AD9AA7ED63F425094304EF8F "单击放大")
   * 悬浮到节点，显示以此节点为根按钮，点击添加面包屑。添加面包屑后，该节点成为根节点，耗时占比为100%，子节点的耗时占比相对于该节点重新计算。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/eruJMr_eRaiZKzcN0CFydg/zh-cn_image_0000002827031041.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=622E0176B898493BCDD7DF1A8AF8B84193F05AA3D0FC5E4FECDF3975F60F8970 "单击放大")

## 离线符号分析

DevEco Profiler提供离线符号解析能力，基于携带符号表信息的so库进行分析，可把符号地址解析为具体函数名称，便于定位函数位置。

对于有so库路径和偏移地址的采样数据，如图所示，通过导入对应的携带符号表信息的so库进行解析，补充release so库中缺失的符号表信息（包括系统so库，用户自编译的so库，三方库）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/vny9WCBVT5SYvztkzTBjUw/zh-cn_image_0000002827031031.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0D44D8E4DBBA2CB70C28FCC435810A439533A06DA41C100456E16210436A89D "单击放大")

您可以通过点击工具栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/MhazkYh8Rqm4L9ySpyRSHQ/zh-cn_image_0000002827031039.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=15AB0CAD963E6FAA3E80B28644FEFC031EC79D8D3B7272665E6BD5A7E42733C3 "单击放大")按钮，导入包含debug信息的so库。

**说明** 

* 离线导入携带符号表信息的so库，需要严格保证与release版本的so库保持同一优化等级（如-O1, -O2, -O3等）。可以在CMakeLists.txt文件中查看或配置编译优化等级。
* 离线导入携带符号表信息的so库，需要尽可能与release版本的so库编译选项保持一致，防止so库起始地址不一致，影响解析正确性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/47qpy17mTG2w4R-ZNw4l-w/zh-cn_image_0000002827190983.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=642EE5713734E3FCA039A3E12223D2C1AA1A144FF62835B0121DE64323639C25 "单击放大")

## 查询自定义打点信息

相较于异步调度，DevEco Profiler当前基于采样分析的Time任务更善于分析同步性能问题。如开发者需要分析异步调度延时等问题，可先在ArkTS代码中进行自定义打点，当元服务/应用在Time分析过程中触发打点后，DevEco Profiler会将这些打点的Trace数据解析后，以任务方块形式呈现在“User Trace”泳道中。

单击**User Trace**泳道的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/sgJLl0MMRyabqGxryJq7rw/zh-cn_image_0000002827190989.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=04F33D2D26186CB54604709B8EE1A3C87E324DA41DCAA2A8A03AF531B7AD76B8 "单击放大")图标下拉列表，可以设置子泳道是按照Task Name维度还是Thread ID维度显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/3VMoHnSKQ4q5t_j6OJuecQ/zh-cn_image_0000002798751064.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A1F71000D8C5255A30943999D37D776C0A3F5392F8B88DD55411EBE1476955D "单击放大")

在**User Trace**子泳道上长按鼠标左键并拖拽，框选要展示分析的时间段，获取该时间段内的用户打点信息。

* **Statistics**页签：显示当前任务泳道在所选时间段内的打点任务统计信息，包括任务的名称、同一任务执行的次数、平均持续时长、最长持续时间和最短持续时间。通过这些统计信息，开发者可直观地了解打点任务的执行频率、持续时间偏差等，方便定位。
* **User Trace**页签：将所选时间段内的所有任务都一一列举出来，包括任务的名称、ID、起始/结束时间、持续时长等。

单击**User Trace**子泳道中的任意一个任务块，**Details**区域将展示该任务块的详细信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/lC3hQe25QN6Z9iF3vXTIIg/zh-cn_image_0000002798591152.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FF2D8685D38C2EA1A689F2F0B562EBD28754DF1334689E4D4CDAF1BC0B0F447 "单击放大")
