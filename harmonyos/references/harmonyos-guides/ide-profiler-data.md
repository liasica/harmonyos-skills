---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-data
title: 数据区
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > DevEco Profiler调优工具简介 > 数据区
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:24+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:9b766535995a8f8ac74857c7a28c14379506882d5d7ec86058351a1de17cca52
---

## 简介

在数据区域，DevEco Profiler提供了对性能数据的可视化呈现结果。由于每个场景化模板所提供的可视化能力各不相同，本章节对所有模板的通用能力展开介绍。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/fsSNeVXBSyerPlyNRcVyrg/zh-cn_image_0000002792863392.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF83E674A13AF28764B02C16E11774B6B6A7CD243F344404C582FE6B714C59D7 "单击放大")

整个数据区可以分为五个区域：

① 工具控制栏：提供标记、收藏、离线符号导入、泳道过滤、泳道启动配置项等功能的管理以及会话状态和时间轴的控制能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/0hp0yylDSyaIeifMdciU2g/zh-cn_image_0000002792863394.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=039A02A13A926208D069411624DFE9F49BD1861647E3A12F6B9BA9574F5336E4)：标记列表按钮，点击后可以看到当前已放置的所有标记。可以查看/跳转到标记描述、标记时间点，支持修改标记的颜色。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/UANlcjSgRUebRnoW7eS9hg/zh-cn_image_0000002821743313.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FD5BB1BB835E9D6D2C1EB713103702477A20A284FA5C49D73FAD844927D64C1)：收藏泳道的隐藏/折叠按钮，激活后会隐藏/折叠收藏的泳道，置灰时展示收藏的泳道。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/tXJbNBhsR-SZWWgf1opJFg/zh-cn_image_0000002821743301.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E59FEE1B5F8BC5C403EE3774D9D88A4F5A49059F6E5FB3C32CC7FC1E1C009B1)：离线符号导入按钮，点击后可以导入带有调试符号表的Native库，对应的Native函数栈符号将被还原。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/5s7irNzTQHWLDTnPmX39-A/zh-cn_image_0000002821823315.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B0E523A828FDB49251DAE1458407DB9BDACA6025491DBD2F1936ED4E668DE24)：泳道筛选按钮，点击可选择泳道进行过滤。筛选无需录制的泳道，可以降低数据采集本身的开销，但同时会造成数据分析维度的减少。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/KPthubifTj2BkkoSz1EzBg/zh-cn_image_0000002821743307.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD9285BC671868356A0B7B8546826BCF56DDF567BEC233BEF24A7C53130630CC)：泳道启动配置项，点击后展示不同泳道对应的插件启动配置信息。支持将配置信息保存到配置文件，后续使用该类型模板默认生效当前配置。

② 时间轴：提供横向时间轴，用于显示数据时间戳。

③ 标记栏：用于放置标记，能够帮助开发者标记时间点或时间段。

④ 泳道区：泳道图区域。每个场景化模板都会预置一系列泳道（例如上图的“Frame”便是一个泳道）。泳道是整个DevEco Profiler工具内，数据组织的最小独立单元，用于剖析应用某一特定维度的运行数据，每个场景化模板均是由一系列泳道组成，每个泳道都会呈现某一维度的性能数据。开发者可以查看数据随时间变化的特征，发现数据异常的时间段，支持框选时间段后在详情面板查看对应的细节。

**说明** 

* 每个场景化模板的泳道，遵循Top-Down分析原则，越底部的泳道单元观测的性能越接近于系统底层，建议按照自顶而下的顺序分析。
* 同一个泳道中，泳道区中主要展示时间维度的性能变化，帮助开发者首先定位出有问题的时间段；进而通过详情区查看该时段各维度的详细数据，分析具体影响性能的参数或属性。

⑤ 详情区：展示详细的数据细节。开发者在泳道区域选择数据之后，以各类表格的形式呈现该时间段内各项详细数据。**More**面板将对左侧详情区中选中数据进行补充描述。

## 基本操作

### 开启/关闭会话控制

在数据区，首先可以开启和结束会话的录制，点击工具栏的首个按钮即可，如下图所示分别对应开启录制、结束录制功能，第三个状态则代表录制完成。与在会话区域录制的功能效果一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/M0IS8hlGTE2Kz6-8p7TGyg/zh-cn_image_0000002821823283.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C5FE32357AA6C5F6717E1E51A4B43231DF4866904732F6F2B0788C24BCC1C76)

### 时间轴控制

DevEco Profiler工具提供了各种丰富的时间轴操作功能：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/aaT0SD24QMCAdoP72oyGdw/zh-cn_image_0000002821823287.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=77F379BE0613A8EDDAE0D40C6DBD39FB56808C74A3C4FB67D60B85CD7700C80D "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/TSWy_5sWR1eyeHGXhv7E3Q/zh-cn_image_0000002821823307.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2E5951308A54EA30C7F952C26FF330B2F6C52ABDA481DB049817D1A91DE3D8C)：数据全量展示按钮，点击后时间轴尺度自动调整，将展示会话完整时间范围内的数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/KUtyTBNuSPiT0qxvEAEUhQ/zh-cn_image_0000002793023354.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=4338BAF15A5F56113F814EE475FA0FDF3F1B5FD6554179E223D98B25363ECE53)：时间轴调整按钮（快捷键为W或使用Ctrl+鼠标滚轮），点击后时间轴所展示的时长将变小，更多数据细节会呈现。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/bkufxmoRTaWJ6a-IYy_tyQ/zh-cn_image_0000002821823279.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=66502A2920B0B630C84ABDFC97C5A07C65EA8513F80D2B2FD1889C1E2CBA4E50)：时间轴调整按钮（快捷键为S或使用Ctrl+鼠标滚轮），点击后时间轴所展示的时长将变大，更易于观测整体数据趋势。

拖动泳道区域下方的滑条（快捷键为A/D或使用Shift+鼠标滚轮），开发者可以调整时间轴所示的时间范围；拖动泳道右侧滑条（或者滑动鼠标滚轮），可以调整泳道上下滚动。具体快捷键使用方式请参见[快捷键](ide-shortcut-key.md)。

**说明** 

仅在已激活的泳道区域可以使用快捷键操作（泳道区域中存在亮蓝色的选中边框即为激活状态）。

### 查看详情面板

当开发者在泳道区域观察到可疑数据后，便可以通过框选或者点选的方式，将相关详细数据展示到详情面板中。泳道中条块状的数据支持点选查看，在泳道区域鼠标点击拖动再释放完成框选。可以在框选的同时按住Alt键，完成框选后时间轴尺度将会自动适应，整个框选时段会充满整个泳道区域，方便聚焦观察被选择的时段。

由于不同的泳道会展示不同维度的数据，因此详情面板展示的数据是来自于泳道区域中被选择的泳道单元。被选中的泳道单元会呈现蓝色，与其他泳道单元有明显差异。此外，当开发者直接选中泳道单元，而未进行框选或点选时，详情面板中会展示整个泳道单元的完整详细数据（效果等同于完整框选该泳道单元）。

### 添加/编辑时间标记

为了便于开发者记录分析出的关键时间点，DevEco Profiler工具提供了两种时间标记功能供开发者使用。

* 方式一：单点时间标记。单击需要关注的时间点，添加的时间标记显示为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/n_bS6OH2RimxfHioxIDyVQ/zh-cn_image_0000002821823313.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=03C91F86A68EC047E6CFEC2942B32F908A91696E210E4FF1C23D4328C452F88B)（快捷键为M，颜色可自定义）。
* 方式二：时间段时间标记。鼠标框选要关注的时间段，单击该时间段右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/t2gcHtauQOSFYrpYD4RXyw/zh-cn_image_0000002821823285.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=678FB0E2266644E7ED171DBB9B0E86277404D8A96CE0C6C9C2117B6D3BE83B74)添加时间段起始标记（快捷键为Shift+M，颜色可自定义），如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/qYd2zFF2QlGSPBUowrku3w/zh-cn_image_0000002793023346.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=046A4B4B930D83E17A8981A31A0E728845391C41A6141D1005DCEA1AC289C8C0 "单击放大")

标记放置完成后，支持通过快捷键“Ctrl+, ”向前选中单个标记，“Ctrl+. ”向后选中单个标记；“Ctrl+[ ”向前选中时间段的标记，“Ctrl+]”向后选中时间段时间标记。同时，支持通过单击鼠标右键标记按钮，在弹出的标记属性框中修改标记的描述和颜色信息，或者删除标记。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/Vv5fzdQsQAKVF2d8bL2_jQ/zh-cn_image_0000002821743303.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9F22EB9B0DEF3FC1506162725C3F1C9FA685BCBC0C76CC8FB4F6CFFCF5DA358)

此外，工具还提供了查看不同标记之间时间差的能力，只需要先选中一个标记，再将鼠标悬浮在其他标记点上，便可在面板右下角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/RAIdCzezSJ6g1x6RngRdbw/zh-cn_image_0000002792863382.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5AE35A1AF7E01062958AD41ACF48710192F0A68B67D32ABF3D32C993059D146)后看到被悬浮的标记点和被选择的标记点的时间差。借助这个能力，开发者能够快速获知一些特定时刻的时间差，这对于分析时间敏感的性能问题尤其有用。

### 收藏泳道

在使用工具分析，可能会遇到泳道过多，导致想分析的泳道单元间隔过远、分析低效的情况，使用收藏功能，可以帮助开发者将关注的泳道单元提拉到泳道区域的顶端。将鼠标悬停在想要收藏的泳道单元之上，出现收藏图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/5iKeEPbTSL2BWO5J4Qcmtg/zh-cn_image_0000002821743291.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD1D2065AB5B5043A5F870DB2D34D21EBF8DA5402CAD8667362F97C732D67010)，点击该按钮即可完成收藏，再次点击该按钮则取消收藏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/Y5OeLJYHTvW8__3xg2kWoQ/zh-cn_image_0000002793023352.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=15BAD486815EFDF7B0AA40E1DF740C08FF4CCA25C733A11237502FCBDE8DFCF1)

此外，由于顶部区域空间有限，工具还提供了压缩泳道的能力，点击泳道中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/EBLG2ZSjRCW4eE9xEwaCHA/zh-cn_image_0000002793023340.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=22EA361C00CE68CF6E399030F76BC7045C60AF2E1948FF93156B6AAC395B0989)图标，可以将收藏的泳道进行折叠。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/8jgMI0wrTVe3zHoFjlND7A/zh-cn_image_0000002793023342.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=E65C8124389E8AC231646950E419916D863D472464C101F8A72C22AC345AC5EC "单击放大")

如果收藏的是父泳道，且泳道标题展示不完整，当鼠标悬浮到泳道标题区，会提示该泳道的泳道标题信息。

如果收藏的是子泳道，当鼠标悬浮到收藏的子泳道标题区，会提示该泳道的父泳道和子泳道标题信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/7eVPQtuZRQmcuzBn1wB9lw/zh-cn_image_0000002792863396.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=A323EEB7FCCF14CCC728B9E0A4D7A5D7CBE2648521FD4740532E6919BCCD7C62 "单击放大")

### 展开/折叠子泳道

工具提供了两种方式展开/折叠子泳道：

1、点击父泳道左边小三角符号![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/P--AEJKfRpiJurdanhfa2g/zh-cn_image_0000002821823311.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=93E3DD228D72BF8EA9DB135CF1409BEFC8A2AF967758187C523A5A409CC50869)。

2、双击父泳道表头区展开泳道。

### 全局搜索

为了帮助开发者迅速查找关心的性能数据，DevEco Profiler工具提供了全局搜索功能。

1. 在搜索框选项区可选择搜索类型，支持搜索泳道和搜索泳道数据，默认搜索泳道数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/PAyoQ_sNSsuGS8MW8l9ZKg/zh-cn_image_0000002793023338.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD15EEA8F1F6269CF7CA2BDAE60F9D0488388906A974551D8BEA68BC9E578EAA "单击放大")
2. 搜索泳道数据，在输入内容前或搜索到结果后希望进一步确认搜索范围，可以选择在全时段内搜索或者在框选的时间范围内搜索；也可以选择在所有泳道内搜索或者在选择的泳道范围内搜索。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/_2MwH2r1TkGVSfysGcVSeg/zh-cn_image_0000002821823295.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=72BA6A404FC8EF6C431C6D2A7882BBF12402F0197B660E81959268F5DED86989 "单击放大")
3. 可以点击**Cc**按钮，设置输入的关键字是否忽略大小写，默认为忽略大小写，点击时可自动重新触发搜索，搜索结果数量会显示在搜索栏右侧。有搜索结果的关键字会自动被记录到历史记录中，开发者可以通过点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/AhR25duRSyapd-j20kPIWA/zh-cn_image_0000002793023358.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C6CFDFA3C55BA1E16976D4D99A3DAD7ACF1FEFEB37D744A27AD840F78419931)或者![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/pwkYdZXzRNSnUZ3Bf-4YHg/zh-cn_image_0000002792863406.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=77841DBAF05F98889F3522012251F42882272E4107318EDACDFB1C0950E3C53E)按钮，向前向后查看搜索结果，泳道区域会自动跳转到对应的结果位置并为开发者选中该结果，详情面板中会自动刷新出相应详细数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/JHevPJJoT86w7GpuUmQ0JA/zh-cn_image_0000002792863380.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E9DEBAE0AA0C18DFEE2A8D7D9F624E5675E8E8CAFFAD59CBAA8AEED361F70FB "单击放大")

### 离线符号解析

为便于开发者分析Native的函数热点，工具提供了符号导入的能力，开发者可以点击工具控制栏的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/6aLNs-SmRr2740sC4WBTPw/zh-cn_image_0000002793023348.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E075F7E12417553A080456774D2A9D4DA9A4BFC9085C4C907BFAE7C3C6AD7BA)按钮，选择带有调试信息的so库导入，之后工具会利用此信息，将采集到的函数偏移信息转换为对应的源码符号（包括系统so库、用户自编译的so库、三方库）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/75Pbo3OJT7O-VxP2wl8FGw/zh-cn_image_0000002821823281.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=858C5EEBDE6349AD702EB08F0FD3549BCB63C6EB29C776CE1688410BFC31B8F4 "单击放大")

**说明** 

* 离线导入携带符号表信息的so库，需要严格保证与release版本的so库保持同一优化等级（如-O1, -O2, -O3等），可以在CMakeLists.txt文件中查看或配置编译优化等级。
* 离线导入携带符号表信息的so库，需要尽可能与release版本的so库编译选项保持一致，防止so库起始地址不一致，影响解析正确性。

### 源码跳转

找到问题源码是调优过程中最为关键的一环。针对详情面板中所展示的函数栈帧信息（如下图所示），双击栈帧节点，工具便会在编辑器中打开相关源码文件，并定位到对应行号。此功能正常使用的前提是用于抓取性能数据的应用，是在DevEco Studio的当前工程开发编译，且相关源文件位置并未改变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/gHQnM1LjSqKYGLocUQRtKg/zh-cn_image_0000002821823299.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD2DC7D72F31FF6CE2B92454E52DB64EC0484F5F6C7727808ECC35FEC131D091)
