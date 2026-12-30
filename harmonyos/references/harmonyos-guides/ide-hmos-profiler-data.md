---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-profiler-data
title: 数据区
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > DevEco Profiler调优工具简介 > 数据区
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:54+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:e9d140ede9c241691a26043ab8fbbe63f686f0d88ff1cac2ff0e5bd454dce65e
---

在数据区域，DevEco Profiler提供了对性能数据的可视化呈现结果。由于每个场景化模板所提供的可视化能力各不相同，本章节对所有模板的通用能力展开介绍。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/77Lf7jzVRFijpDw_IAdvKA/zh-cn_image_0000002810167284.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=04873F19C67E0EF43500EE9DED241697404AFB690BEC24FF3952CF8D5406F224 "单击放大")

整个数据区可以分为五个区域：

① 工具控制栏：提供收藏、离线符号导入、泳道过滤和数据全量展示等辅助功能的管理能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/crUjpe5ZTkWtbEuH5OYHsQ/zh-cn_image_0000002838367209.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DB5DECBEBAB8B1C91572BF81D49C3BED4FD7219484B00CE934C5D89EFA750F5)：离线符号导入按钮。点击后可以导入带有调试符号表的Native库，对应的Native函数栈符号将被还原。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/NEqCnbgZTFuZoxVy289-UQ/zh-cn_image_0000002838447215.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDCA44E5051F8C310D1459FDAEC2F37FF00DC308EFB19D115446B088ECAFBBC5)：收藏泳道的隐藏/折叠按钮。激活后会隐藏/折叠收藏的泳道，高亮时展示收藏的泳道。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/E9aMmFbDSu2vmsDb4BG__A/zh-cn_image_0000002810327274.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=C640C93B5CA6F7BEF95F545DFC198B12DF73B83F3159752DF145909CE8C96B54)：泳道筛选按钮。点击可选择泳道进行过滤。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/vzr6xWS0Qxi23PsLQyVVFA/zh-cn_image_0000002810167290.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1ED4712D05860723DCCFD4CBD20B08623091ACBEE6C17F444A247AFE5EFFFCC)：数据全量展示按钮。点击后时间轴尺度自动调整，将展示会话完整时间范围内的数据。

② 时间轴：提供横向时间轴，用于显示数据时间戳。

③ 标记栏：用于放置标记，能够帮助开发者标记时间点或时间段。

④ 泳道区：泳道图区域。每个场景化模板都会预置一系列泳道单元（例如上图的**Memory**便是一个泳道单元）。泳道单元是整个DevEco Profiler工具内，数据组织的最小独立单元，用于剖析应用某一特定维度的运行数据，每个场景化模板均是由一系列泳道单元组成，每个泳道单元都会呈现某一维度的性能数据。开发者可以查看数据随时间变化的特征，发现数据异常的时间段，支持框选时间段后在详情面板查看对应的细节。

**说明** 

* 每个场景化模板的泳道单元，遵循Top-Down分析原则，越接近顶部的泳道单元，所观测的性能维度越抽象，越顶层；越底部的泳道单元观测的性能维度则越接近于系统底层，建议按照自顶而下的顺序去分析泳道单元呈现的数据内容。
* 同一个泳道单元中，泳道区中主要展示时间维度的性能变化，帮助开发者首先定位出有问题的时间段；进而通过详情区查看该时段各维度的详细数据，分析具体影响性能的参数或属性。

⑤ 详情区：展示详细的数据细节。开发者在泳道区域选择数据之后，以各类表格的形式呈现该时间段内各项详细数据。More面板将对左侧详情区中选中数据进行补充描述。

## 基本操作

### 开启/关闭会话控制

可以开启和结束会话的录制，点击工具栏的首个按钮即可，如下图所示分别对应开启录制、结束录制功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/NwpZrbk0T5SS6yuLqJDfrQ/zh-cn_image_0000002838367205.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0EDA00532577875260D5AFB5A5C831CC92FEFB8D2CA8F497340A09E88B9D236 "单击放大")

### 时间轴控制

DevEco Profiler工具提供了各种丰富的时间轴操作功能：

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/-n5OKxEbRQ6KApJ8sBxQjg/zh-cn_image_0000002810327268.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8B23EAD97891CD95E8BE255D3724F51691EBE04BA43F2A29DC2A09181A2AB06)按钮展示全量数据，时间轴尺度会自动调整，展示会话完整时间范围内的数据。
* 鼠标单击右侧泳道数据区后，使用快捷键A/D或使用Shift+鼠标滚轮，可以调整时间轴所示的时间范围；通过快捷键W/S或使用Ctrl+鼠标滚轮，可以调整时间轴所示的时间范围的大小。
* 拖动泳道右侧滑条或者滑动鼠标滚轮，可以控制泳道上下滚动。

更多快捷键使用方式请参见[快捷键](ide-hmos-shortcut-key.md)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/Az2XwavwQRapKdH6OPVnDw/zh-cn_image_0000002810167286.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5C18C724B1777408570935596F4897B7211E02057888D1FEAF05BF6E0964368 "单击放大")

**说明** 

使用W/A/S/D等纯键盘的快捷键操作，仅在已激活的泳道区域生效。泳道区域中存在亮蓝色的选中边框即为激活状态。

### 添加/编辑时间标记

为了便于开发者记录分析出的关键时间点，DevEco Profiler工具提供了两种时间标记功能供开发者使用。

* 方式一：单点时间标记。单击需要关注的时间点，添加的时间标记显示为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/pCqYVQg1TM610JpIz-XCUg/zh-cn_image_0000002810327272.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA174AABFEB342495C6DD10158E97BE4634D8C679DF41EBE3590B2FC8B1005AB)（快捷键为M，颜色可自定义）。
* 方式二：时间段时间标记。鼠标框选要关注的时间段，单击该时间段右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/SCzBqaCjT7Kl0RIQUzishg/zh-cn_image_0000002838367203.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=11839F9F8301DBA81CF26290D7586A850B86CB43B48E3B9D7121E1A01B041EAE)添加时间段起始标记（快捷键为Shift+M，颜色可自定义），如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/eL7O-UyMQh-sljRnxA-hug/zh-cn_image_0000002810167282.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=2392F52EF469320C242409F535ACEE40ACF73CA886FDF368FAADB1CD95EA29F0 "单击放大")

标记放置完成后，支持使用**C****trl+**，向前选中单个标记，**C****trl+.** 向后选中单个标记；**Ctrl+[**向前选中时间段的标记，**Ctrl+]**向后选中时间段时间标记。同时，支持通过单击鼠标右键点击**编辑****标记**，在弹出的标记属性框中修改标记的描述和颜色信息，或者**删除标记**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/Dlm4z7SoTdi50Uec-vAMDA/zh-cn_image_0000002838447211.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=D78A3D50054A090D813582DD8CCC3C9622C41D905B937D21C6E79AF6DFF22273 "单击放大")

### 收藏泳道单元

在使用工具分析，可能会遇到泳道单元过多，导致想分析的泳道单元间隔过远、分析低效的情况，使用收藏功能，可以帮助开发者将关注的泳道单元提拉到泳道区域的顶端。将鼠标悬停在想要收藏的泳道单元之上，出现收藏图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/EEWgKG-GQMO3_8aewGhzDg/zh-cn_image_0000002810327276.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7DEF231A82F90BB5CD609C91ECF7C0BF1C5B9140AC92E1D8C6B5C825F3F0C76)，点击该按钮即可完成收藏，再次点击该按钮则取消收藏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/9PTJ7aR6RzeA7B3ZJYPRhA/zh-cn_image_0000002838447217.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D6C1397733BEF7B1336A00B7FF7AFB6B8D6AEA3438B8AD02AA52ABE58CF07E7 "单击放大")

此外，由于顶部区域空间有限，工具还提供了压缩泳道的能力，点击泳道中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/CEWTGlAuQ6KsmjLIOBTO6w/zh-cn_image_0000002810327278.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=828E6700997983D63C99250262F9FB75CC670E0B6C410D39C15D5B87669BC0E0)图标，可以将收藏的泳道单元进行折叠。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/H623CGFvTyWYutJqvQIXgA/zh-cn_image_0000002810327270.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB19BA4947DCE061D2BE695738AC625662010A87095B1E1471DBD65651A83FA3 "单击放大")

如果收藏的是父泳道，且泳道标题展示不完整，当鼠标悬浮到泳道标题区，会提示该泳道的泳道标题信息。

如果收藏的是子泳道，当鼠标悬浮到收藏的子泳道标题区，会提示该泳道的父泳道和子泳道标题信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/9GcjedjOTb-mfmfEehqcKA/zh-cn_image_0000002838367207.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=E915ED5DF1051CF07C47DB2FB21286E6AABE626930F18AD3604405D515020FB1 "单击放大")

### 离线符号解析

为便于开发者分析Native的函数热点，工具提供了符号导入的能力，开发者可以点击工具控制栏的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/J6owM7vgSC2OVjS1yVFVrg/zh-cn_image_0000002810167288.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D7278F77657E3E5C360AF3C083146984CD69C0F779525690DDF9EDC805F5058)按钮，选择带有调试信息的so库导入，之后工具会利用此信息，将采集到的函数偏移信息转换为对应的源码符号（包括系统so库、用户自编译的so库、三方库）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/JjS2Qv3kTLSOCyyKQ9lCJw/zh-cn_image_0000002838447213.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2C64CE4768A645425DC6C469E109CF2B7A0E632B63FB03EA1AD4EA17D41B92C "单击放大")

**说明** 

* 离线导入携带符号表信息的so库，需要严格保证与release版本的so库保持同一优化等级（如-O1, -O2, -O3等），可以在CMakeLists.txt文件中查看或配置编译优化等级。
* 离线导入携带符号表信息的so库，需要尽可能与release版本的so库编译选项保持一致，防止so库起始地址不一致，影响解析正确性。
