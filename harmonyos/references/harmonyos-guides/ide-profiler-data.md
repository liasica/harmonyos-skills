---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-data
title: 数据区
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > DevEco Profiler调优工具简介 > 数据区
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:41+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:e60f035c124b48c806ab4503e4b877c828e826f9da3d4513a430881720b1e81d
---

## 简介

在数据区域，DevEco Profiler提供了对性能数据的可视化呈现结果。由于每个场景化模板所提供的可视化能力各不相同，本章节对所有模板的通用能力展开介绍。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/dQattFXTQ-uIs2lXC9ODKQ/zh-cn_image_0000002792863392.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=811A1974C494A4226F1B5A90CAC56F57095829133AD36283D2663E5B4BE43517 "单击放大")

整个数据区可以分为五个区域：

① 工具控制栏：提供标记、收藏、离线符号导入、泳道过滤、泳道启动配置项等功能的管理以及会话状态和时间轴的控制能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/Q16x8cZ-TjqITs6_1mTT0Q/zh-cn_image_0000002792863394.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFAD470D057019A3351BC32E2AA8255E1CBAF008CFC93AC6D0C9A1AC0934DB1B)：标记列表按钮，点击后可以看到当前已放置的所有标记。可以查看/跳转到标记描述、标记时间点，支持修改标记的颜色。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/6TnwaIDIQ7KBL16C_kFxcw/zh-cn_image_0000002821743313.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=615FF7314D3EDA469D168FF1BB83927556CC6E12D8123AEA1C4052960EEAA02A)：收藏泳道的隐藏/折叠按钮，激活后会隐藏/折叠收藏的泳道，置灰时展示收藏的泳道。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/qGoquKQgThWuG4JRHmGw7g/zh-cn_image_0000002821743301.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=04A047A5C196DC048119713C042538910C3E92292C380149814AEA9C583F3405)：离线符号导入按钮，点击后可以导入带有调试符号表的Native库，对应的Native函数栈符号将被还原。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/4ui6mGZDQgie180vMGrCLg/zh-cn_image_0000002821823315.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=480604F2B85A43D69A735F3F3C658780344D0D0485444842657A0E7BFE2C3BBD)：泳道筛选按钮，点击可选择泳道进行过滤。筛选无需录制的泳道，可以降低数据采集本身的开销，但同时会造成数据分析维度的减少。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/B-A_AeazQE6-CFmbdlx5RQ/zh-cn_image_0000002821743307.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AE5BD0A535C9B5A5D9A2C3D712270B1EF3F1DDD15D039CC7EC5C9646628B946)：泳道启动配置项，点击后展示不同泳道对应的插件启动配置信息。支持将配置信息保存到配置文件，后续使用该类型模板默认生效当前配置。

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/Iy08nISBSbGYARRGDMdAnw/zh-cn_image_0000002821823283.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=E99A23F0C8713E8DCFF13756AB4BFC5B3479D4B6996B74DA2424CC6FFAABDAFB)

### 时间轴控制

DevEco Profiler工具提供了各种丰富的时间轴操作功能：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/dErjr6q1RGujExlp0KuRgQ/zh-cn_image_0000002821823287.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=C23615A60D7090120394A3A270B75634189F447B5BB61CEFF98DD47F28CE4DA4 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/XHmG8WV2QoWHukKnJCR3Fw/zh-cn_image_0000002821823307.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A6495DC8F193494A93CC17073750828B2AB694F4C0D61D158C2C52CE1FBC755)：数据全量展示按钮，点击后时间轴尺度自动调整，将展示会话完整时间范围内的数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/7NXV_YNCRz-k4Dfsg3Hbvg/zh-cn_image_0000002793023354.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=21D7D0FEE9DD4725BCD036150FB640475F32EE427D684DF33975B49E275EA73C)：时间轴调整按钮（快捷键为W或使用Ctrl+鼠标滚轮），点击后时间轴所展示的时长将变小，更多数据细节会呈现。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/bsE6Xon6QhS0bKUvgPkXZg/zh-cn_image_0000002821823279.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDDB1AFBB2F0CF7A8EE0C61DA6ABE3F2174EDDC3B3D43ABD1BCECCDC7EAACAE6)：时间轴调整按钮（快捷键为S或使用Ctrl+鼠标滚轮），点击后时间轴所展示的时长将变大，更易于观测整体数据趋势。

拖动泳道区域下方的滑条（快捷键为A/D或使用Shift+鼠标滚轮），开发者可以调整时间轴所示的时间范围；拖动泳道右侧滑条（或者滑动鼠标滚轮），可以调整泳道上下滚动。具体快捷键使用方式请参见[快捷键](ide-shortcut-key.md)。

**说明** 

仅在已激活的泳道区域可以使用快捷键操作（泳道区域中存在亮蓝色的选中边框即为激活状态）。

### 查看详情面板

当开发者在泳道区域观察到可疑数据后，便可以通过框选或者点选的方式，将相关详细数据展示到详情面板中。泳道中条块状的数据支持点选查看，在泳道区域鼠标点击拖动再释放完成框选。可以在框选的同时按住Alt键，完成框选后时间轴尺度将会自动适应，整个框选时段会充满整个泳道区域，方便聚焦观察被选择的时段。

由于不同的泳道会展示不同维度的数据，因此详情面板展示的数据是来自于泳道区域中被选择的泳道单元。被选中的泳道单元会呈现蓝色，与其他泳道单元有明显差异。此外，当开发者直接选中泳道单元，而未进行框选或点选时，详情面板中会展示整个泳道单元的完整详细数据（效果等同于完整框选该泳道单元）。

### 添加/编辑时间标记

为了便于开发者记录分析出的关键时间点，DevEco Profiler工具提供了两种时间标记功能供开发者使用。

* 方式一：单点时间标记。单击需要关注的时间点，添加的时间标记显示为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/AlvQgdAFTD-Hx8MFUObDxQ/zh-cn_image_0000002821823313.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=8935AFB8452B72D53EB6BC2A6AC64489472CD062986E03BF3EE50C304D87DA81)（快捷键为M，颜色可自定义）。
* 方式二：时间段时间标记。鼠标框选要关注的时间段，单击该时间段右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/GMpVzEaqT5qplFSVz1HptA/zh-cn_image_0000002821823285.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9D596B7D1BCEBBA762CB4C4BCB1D0FF078F69B5138F29E427689C47D369D887)添加时间段起始标记（快捷键为Shift+M，颜色可自定义），如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/oqQADp67SwyCUtStU13TRQ/zh-cn_image_0000002793023346.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=780C909849BEEC6A19ACBE7283C7F118CC3A02C87DEA83EB158586BAF9189EE7 "单击放大")

标记放置完成后，支持通过快捷键“Ctrl+, ”向前选中单个标记，“Ctrl+. ”向后选中单个标记；“Ctrl+[ ”向前选中时间段的标记，“Ctrl+]”向后选中时间段时间标记。同时，支持通过单击鼠标右键标记按钮，在弹出的标记属性框中修改标记的描述和颜色信息，或者删除标记。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/2y_ULMV7R-6gFmsOf3S-VQ/zh-cn_image_0000002821743303.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD679D5C69F684D2E4F97AF545B6FB191AE79147173093130840EC06E9A34952)

此外，工具还提供了查看不同标记之间时间差的能力，只需要先选中一个标记，再将鼠标悬浮在其他标记点上，便可在面板右下角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/6NjSziFiSfe2MlpkPIFmzw/zh-cn_image_0000002792863382.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8C1D63E8D7EDCE65197F00EB3B34B5261FA1CAB62228EDB3EE215B083893C75)后看到被悬浮的标记点和被选择的标记点的时间差。借助这个能力，开发者能够快速获知一些特定时刻的时间差，这对于分析时间敏感的性能问题尤其有用。

### 收藏泳道

在使用工具分析，可能会遇到泳道过多，导致想分析的泳道单元间隔过远、分析低效的情况，使用收藏功能，可以帮助开发者将关注的泳道单元提拉到泳道区域的顶端。将鼠标悬停在想要收藏的泳道单元之上，出现收藏图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/8nhNt9OgRWmziRQgtWcY5g/zh-cn_image_0000002821743291.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=C50E9070D12C23D48362F3892B7CFB5099C58D3E9502AD73D3829F3CE5BAA129)，点击该按钮即可完成收藏，再次点击该按钮则取消收藏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/XGlnIMrKSjmp3jSiOugnzA/zh-cn_image_0000002793023352.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6BC2529C7E9510DEE8DE108773A68C26A301E150A931AA2437B6B3D7C8CB0A2)

此外，由于顶部区域空间有限，工具还提供了压缩泳道的能力，点击泳道中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/d7bH9IWWRUiltn_ixwiz4g/zh-cn_image_0000002793023340.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D0A815C6BE98DAC72FF6D16530AFAF619A7C9842AB95A9D891BB97549C01F39)图标，可以将收藏的泳道进行折叠。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/VKxKPytRRxi8LAa8bRS2kg/zh-cn_image_0000002793023342.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=64331A0F8B07EBD62543C9D299FCC5EB1E2630BEE29D1889DA1373978C035E3B "单击放大")

如果收藏的是父泳道，且泳道标题展示不完整，当鼠标悬浮到泳道标题区，会提示该泳道的泳道标题信息。

如果收藏的是子泳道，当鼠标悬浮到收藏的子泳道标题区，会提示该泳道的父泳道和子泳道标题信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/nX_jbWNASiC_y5EasIITlw/zh-cn_image_0000002792863396.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CCCC43D01A233A954AAFFFFB6E1738368940779B19642441D1EB322BEF9C03C "单击放大")

### 展开/折叠子泳道

工具提供了两种方式展开/折叠子泳道：

1、点击父泳道左边小三角符号![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/W4kBg0OyTv-DRf8nDFudHg/zh-cn_image_0000002821823311.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6581CC562EA038A1BDFC12399F3F802A60980B078C6DAF0EDBAF24886A2B22B)。

2、双击父泳道表头区展开泳道。

### 全局搜索

为了帮助开发者迅速查找关心的性能数据，DevEco Profiler工具提供了全局搜索功能。

1. 在搜索框选项区可选择搜索类型，支持搜索泳道和搜索泳道数据，默认搜索泳道数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/gx16TvPjSSyffQGuFDt7EA/zh-cn_image_0000002793023338.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5DFCDD50C26A558381C2CC01A2956CF9A228364B8C14322DB57EAEA0AC35C9E "单击放大")
2. 搜索泳道数据，在输入内容前或搜索到结果后希望进一步确认搜索范围，可以选择在全时段内搜索或者在框选的时间范围内搜索；也可以选择在所有泳道内搜索或者在选择的泳道范围内搜索。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/-k-LZC70QoyhxikI0U8xRg/zh-cn_image_0000002821823295.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=67404852DB430F7B84B4C9A9783071C5DCD41DBBBB74E3E05D6E7051A79FC772 "单击放大")
3. 可以点击**Cc**按钮，设置输入的关键字是否忽略大小写，默认为忽略大小写，点击时可自动重新触发搜索，搜索结果数量会显示在搜索栏右侧。有搜索结果的关键字会自动被记录到历史记录中，开发者可以通过点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/hprlj81fRdWF_xkoiOh5ZA/zh-cn_image_0000002793023358.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=20D82EB75065AA759312BD2ACB42EF975AFAB82E829A80B15A3DC9E91D496296)或者![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/yna9S36EROOYhdlXwqKvKg/zh-cn_image_0000002792863406.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC1AA098A4630079B151D5B45A73D2828DBCADB7918AB64E7BDCE433FCE961EB)按钮，向前向后查看搜索结果，泳道区域会自动跳转到对应的结果位置并为开发者选中该结果，详情面板中会自动刷新出相应详细数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/Ta9O0E0dRCuWfXyQSDhBYg/zh-cn_image_0000002792863380.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9EABE55D777B0956FA24907D7E3784748999513CF7303CBAFAA5BF3BB3AF78B "单击放大")

### 离线符号解析

为便于开发者分析Native的函数热点，工具提供了符号导入的能力，开发者可以点击工具控制栏的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/kmPiVvUVQN-rW_4XfY-S5Q/zh-cn_image_0000002793023348.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=E60E9BAC738D755681E3FF6DB1D827020B11056A5ECEB259A28874B29E7F010E)按钮，选择带有调试信息的so库导入，之后工具会利用此信息，将采集到的函数偏移信息转换为对应的源码符号（包括系统so库、用户自编译的so库、三方库）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/SxOy88yOSISQfao7ANp7Jw/zh-cn_image_0000002821823281.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFFD9C13AFC6FD5C8AAE336D84729EA6549938F8E8F1377711EB9C60D072E81A "单击放大")

**说明** 

* 离线导入携带符号表信息的so库，需要严格保证与release版本的so库保持同一优化等级（如-O1, -O2, -O3等），可以在CMakeLists.txt文件中查看或配置编译优化等级。
* 离线导入携带符号表信息的so库，需要尽可能与release版本的so库编译选项保持一致，防止so库起始地址不一致，影响解析正确性。

### 源码跳转

找到问题源码是调优过程中最为关键的一环。针对详情面板中所展示的函数栈帧信息（如下图所示），双击栈帧节点，工具便会在编辑器中打开相关源码文件，并定位到对应行号。此功能正常使用的前提是用于抓取性能数据的应用，是在DevEco Studio的当前工程开发编译，且相关源文件位置并未改变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/FHj4m5o1SGGnJpvCytjzww/zh-cn_image_0000002821823299.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=73DA3CEF32D0E0E4B0B6EAD95A614A628ADA9D30D85F9F86555FDF7C11F23CE5)
