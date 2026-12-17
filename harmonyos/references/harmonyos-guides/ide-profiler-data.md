---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-data
title: 数据区
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > DevEco Profiler调优工具简介 > 数据区
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:38+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:c5aad4b0ef350cf1d770725a84a2c6d31c6e9e04f2e141111c98db896e3b9113
---

## 简介

在数据区域，DevEco Profiler提供了对性能数据的可视化呈现结果。由于每个场景化模板所提供的可视化能力各不相同，本章节对所有模板的通用能力展开介绍。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/rgp5iN6BQomcU6VB6ScS0A/zh-cn_image_0000002792863392.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=56E30E2887CB9073F73FBAAE7169CB573815CB1F1FCE36970A3AA332A251D621 "单击放大")

整个数据区可以分为五个区域：

① 工具控制栏：提供标记、收藏、离线符号导入、泳道过滤、泳道启动配置项等功能的管理以及会话状态和时间轴的控制能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/xv0bNPB9RTqaEPkEbTnf2w/zh-cn_image_0000002792863394.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF47A0ADF12E302BF41FDEC8E49B96D371C20420B5857AF3E837A459ADF336EF)：标记列表按钮，点击后可以看到当前已放置的所有标记。可以查看/跳转到标记描述、标记时间点，支持修改标记的颜色。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/6a0yVFaAT8O0rlyUpYVTeA/zh-cn_image_0000002821743313.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6264F41E55A8AE966C039D985D10A0D93A1BE9919935292EDF1B2C7ECFA01F5)：收藏泳道的隐藏/折叠按钮，激活后会隐藏/折叠收藏的泳道，置灰时展示收藏的泳道。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/w_3TjBZdTdKq8DDtev8XUQ/zh-cn_image_0000002821743301.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=927741524DB9D5CA55BB065B665294D1E7C428F7B4B65110A93576D1762CA4B0)：离线符号导入按钮，点击后可以导入带有调试符号表的Native库，对应的Native函数栈符号将被还原。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/fKW4xTP_RvCY9CudOIiajg/zh-cn_image_0000002821823315.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=33C4738EE7059651C832D7FBBF4ED0BD3076BC2E2D7C67349F52CB2704461233)：泳道筛选按钮，点击可选择泳道进行过滤。筛选无需录制的泳道，可以降低数据采集本身的开销，但同时会造成数据分析维度的减少。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/7ay8aliKQrW9n16g4nYH0A/zh-cn_image_0000002821743307.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4D8D630C577493B9FB4A22DA23824A2C1F6ACCA641EC8127353916791E5855A)：泳道启动配置项，点击后展示不同泳道对应的插件启动配置信息。支持将配置信息保存到配置文件，后续使用该类型模板默认生效当前配置。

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/zG1mfOsXTNayRxLlInuaRA/zh-cn_image_0000002821823283.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=C96E997D730C77DA92FD72AC0F064DD648B8726EB72AFAF8B7BC06CBE9306442)

### 时间轴控制

DevEco Profiler工具提供了各种丰富的时间轴操作功能：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/Hm0O4Q9oSGaX43GqOd6Fmg/zh-cn_image_0000002821823287.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A558EEFF8CB59E94E90EAD7E90A652CE1545C6FAFFF7E2E8471153BB52A4B31 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/xpf4g7dKTGe7Gz7EIpGLUQ/zh-cn_image_0000002821823307.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8B5FD69409CE2CB30D82EBA591A536002DB4305A5EBAF0519915B787C0939C4)：数据全量展示按钮，点击后时间轴尺度自动调整，将展示会话完整时间范围内的数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/lNk069GESSqS70N1oCpLFg/zh-cn_image_0000002793023354.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=378EE65E94EC1C999B466E5AB813530802AD1989189192267F7BB5237FC0CC11)：时间轴调整按钮（快捷键为W或使用Ctrl+鼠标滚轮），点击后时间轴所展示的时长将变小，更多数据细节会呈现。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/HJQ7Uj9gTsyfFkXEVv12CA/zh-cn_image_0000002821823279.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=403A20C81BEA3D51792ACA10B9A0268753A0F21FDEC4903013BC109B121C2B18)：时间轴调整按钮（快捷键为S或使用Ctrl+鼠标滚轮），点击后时间轴所展示的时长将变大，更易于观测整体数据趋势。

拖动泳道区域下方的滑条（快捷键为A/D或使用Shift+鼠标滚轮），开发者可以调整时间轴所示的时间范围；拖动泳道右侧滑条（或者滑动鼠标滚轮），可以调整泳道上下滚动。具体快捷键使用方式请参见[快捷键](ide-shortcut-key.md)。

**说明** 

仅在已激活的泳道区域可以使用快捷键操作（泳道区域中存在亮蓝色的选中边框即为激活状态）。

### 查看详情面板

当开发者在泳道区域观察到可疑数据后，便可以通过框选或者点选的方式，将相关详细数据展示到详情面板中。泳道中条块状的数据支持点选查看，在泳道区域鼠标点击拖动再释放完成框选。可以在框选的同时按住Alt键，完成框选后时间轴尺度将会自动适应，整个框选时段会充满整个泳道区域，方便聚焦观察被选择的时段。

由于不同的泳道会展示不同维度的数据，因此详情面板展示的数据是来自于泳道区域中被选择的泳道单元。被选中的泳道单元会呈现蓝色，与其他泳道单元有明显差异。此外，当开发者直接选中泳道单元，而未进行框选或点选时，详情面板中会展示整个泳道单元的完整详细数据（效果等同于完整框选该泳道单元）。

### 添加/编辑时间标记

为了便于开发者记录分析出的关键时间点，DevEco Profiler工具提供了两种时间标记功能供开发者使用。

* 方式一：单点时间标记。单击需要关注的时间点，添加的时间标记显示为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/3nm-J9PJQM6tZM9yBvHWWA/zh-cn_image_0000002821823313.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=B67BBCF467C545E32FDD56DE612FAEF5E0F053C9F5FDFB0EBBB090184BAB566D)（快捷键为M，颜色可自定义）。
* 方式二：时间段时间标记。鼠标框选要关注的时间段，单击该时间段右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/eUeALvMrQD2zU6W3qoT3wA/zh-cn_image_0000002821823285.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B4D47EFDA0AB302F3B83C67A7808905F3CFF222177EF4B15360D0D4A1EAC6BC)添加时间段起始标记（快捷键为Shift+M，颜色可自定义），如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/BL5_DbhiScmzhgqN5pT8lw/zh-cn_image_0000002793023346.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=22803136C13816345534DA2D67F82AF26E3E25B50526CF590D2D01D3A99B8C0B "单击放大")

标记放置完成后，支持通过快捷键“Ctrl+, ”向前选中单个标记，“Ctrl+. ”向后选中单个标记；“Ctrl+[ ”向前选中时间段的标记，“Ctrl+]”向后选中时间段时间标记。同时，支持通过单击鼠标右键标记按钮，在弹出的标记属性框中修改标记的描述和颜色信息，或者删除标记。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/e95uvrl8TwahE9fF8GCW8Q/zh-cn_image_0000002821743303.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=E85ACE7063D058B708CC5F25DF7847E501E5DA3C9C36A1B33E3B93BEC7BE7CC0)

此外，工具还提供了查看不同标记之间时间差的能力，只需要先选中一个标记，再将鼠标悬浮在其他标记点上，便可在面板右下角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/CjvCc-ZYQj-EMO4woo9IMA/zh-cn_image_0000002792863382.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DD29BF2BD53074F95026E92B618D55135A3653631C261D3D0B844C3F9F9CA79)后看到被悬浮的标记点和被选择的标记点的时间差。借助这个能力，开发者能够快速获知一些特定时刻的时间差，这对于分析时间敏感的性能问题尤其有用。

### 收藏泳道

在使用工具分析，可能会遇到泳道过多，导致想分析的泳道单元间隔过远、分析低效的情况，使用收藏功能，可以帮助开发者将关注的泳道单元提拉到泳道区域的顶端。将鼠标悬停在想要收藏的泳道单元之上，出现收藏图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/9Gik5oV8R-iky60aEb9jbQ/zh-cn_image_0000002821743291.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=F30D7E6C4A711CB3C928EB5EC0B87B712007473C9F3FD7C9736E9E2D62C64A2C)，点击该按钮即可完成收藏，再次点击该按钮则取消收藏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/r7OkME3uR3S_yZpfFB5kDQ/zh-cn_image_0000002793023352.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0ECB88FDB5704570347786724B2A13D43948B09999567F046FE4782425F5D5E)

此外，由于顶部区域空间有限，工具还提供了压缩泳道的能力，点击泳道中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/pwLs9rv5RNWhN6GZZIedRg/zh-cn_image_0000002793023340.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C7EAE7B37F48CE90C6BF98738DBB4889AB09EB2DD8A8B130D475F28F9393EB5)图标，可以将收藏的泳道进行折叠。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/zo9rROMLTxaTjFH9kUX4Tw/zh-cn_image_0000002793023342.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=66E128F8909062DEDEE7E9714E87866EC5A9CC1AC70E83F47BC720FD81749EBC "单击放大")

如果收藏的是父泳道，且泳道标题展示不完整，当鼠标悬浮到泳道标题区，会提示该泳道的泳道标题信息。

如果收藏的是子泳道，当鼠标悬浮到收藏的子泳道标题区，会提示该泳道的父泳道和子泳道标题信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/y6SkrLb5S6uYbAHv5fE9zg/zh-cn_image_0000002792863396.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=942D5CECD1DA094858521DFB0C2C0F32FFAAA8AB9F704B599C18BF34727DA06A "单击放大")

### 展开/折叠子泳道

工具提供了两种方式展开/折叠子泳道：

1、点击父泳道左边小三角符号![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/rAGu43DLRZO93WkpBnLJsQ/zh-cn_image_0000002821823311.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=36C5EE0B1DF5A94B00FB0EF1E0184DA4E3AE11379B273A370E7756D58A4DFDA5)。

2、双击父泳道表头区展开泳道。

### 全局搜索

为了帮助开发者迅速查找关心的性能数据，DevEco Profiler工具提供了全局搜索功能。

1. 在搜索框选项区可选择搜索类型，支持搜索泳道和搜索泳道数据，默认搜索泳道数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/zasTKOadQNqDXGn2Kfz-Pg/zh-cn_image_0000002793023338.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D0383970336ACE288DBB3D88BFE4B315E4CB77A4DE7606BB6A8401F42542CA5 "单击放大")
2. 搜索泳道数据，在输入内容前或搜索到结果后希望进一步确认搜索范围，可以选择在全时段内搜索或者在框选的时间范围内搜索；也可以选择在所有泳道内搜索或者在选择的泳道范围内搜索。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/crMwriFLQa2lwb0dVZ0YYA/zh-cn_image_0000002821823295.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EADF1AF9FC712C068D00A584628899DD8AAD1F2710DE1DFB4D5EA9BF6F14002 "单击放大")
3. 可以点击**Cc**按钮，设置输入的关键字是否忽略大小写，默认为忽略大小写，点击时可自动重新触发搜索，搜索结果数量会显示在搜索栏右侧。有搜索结果的关键字会自动被记录到历史记录中，开发者可以通过点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/oDQTxlCxSSOBmEJjVLC1nA/zh-cn_image_0000002793023358.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=9151DC18B31809CE06F8AE2A71E6DF1A50E23C0A77D6FE2770900F2899599642)或者![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/WiuXqGoPRr-3qXhN5yDRQA/zh-cn_image_0000002792863406.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE976D125DBB0399BBD7FF098D4683311B0807C65FAC1A45CF75A83416A702C7)按钮，向前向后查看搜索结果，泳道区域会自动跳转到对应的结果位置并为开发者选中该结果，详情面板中会自动刷新出相应详细数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/E1mBbJS1QuWs0PGa_LqGcw/zh-cn_image_0000002792863380.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFEFA849E62434073AB58F1DB2B1F77AD1E4471E21084F9998A000E0748D2D69 "单击放大")

### 离线符号解析

为便于开发者分析Native的函数热点，工具提供了符号导入的能力，开发者可以点击工具控制栏的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/05F-guqIRkyZf-mioUfahw/zh-cn_image_0000002793023348.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=4376A99D9E5E19E7CCAC6265DA586F8505F632FAB728A253C868FD3849B19A21)按钮，选择带有调试信息的so库导入，之后工具会利用此信息，将采集到的函数偏移信息转换为对应的源码符号（包括系统so库、用户自编译的so库、三方库）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/x71DUxXMTZiOZouorq-LXA/zh-cn_image_0000002821823281.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=82C3A4F407B7022BD03DB52FB68FA26B84D768F469EF455ECD99018D87FA2E0A "单击放大")

**说明** 

* 离线导入携带符号表信息的so库，需要严格保证与release版本的so库保持同一优化等级（如-O1, -O2, -O3等），可以在CMakeLists.txt文件中查看或配置编译优化等级。
* 离线导入携带符号表信息的so库，需要尽可能与release版本的so库编译选项保持一致，防止so库起始地址不一致，影响解析正确性。

### 源码跳转

找到问题源码是调优过程中最为关键的一环。针对详情面板中所展示的函数栈帧信息（如下图所示），双击栈帧节点，工具便会在编辑器中打开相关源码文件，并定位到对应行号。此功能正常使用的前提是用于抓取性能数据的应用，是在DevEco Studio的当前工程开发编译，且相关源文件位置并未改变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/t9f2lgRkQZWzqFsjyzaWhA/zh-cn_image_0000002821823299.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F348CBDC8BCBFA6E0FA88B36177434639868EAA7AE64DDAF9AA9DCA710C0AB8)
