---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-profiler-data
title: 数据区
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > DevEco Profiler调优工具简介 > 数据区
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:06+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:209af01c17b43f3aa53adef65f910937112ac1a04ae0e4a40036f3dc2bafb733
---

在数据区域，DevEco Profiler提供了对性能数据的可视化呈现结果。由于每个场景化模板所提供的可视化能力各不相同，本章节对所有模板的通用能力展开介绍。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/ZNVzKvCdS9WvDt-h-JyB0Q/zh-cn_image_0000002798591386.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB50248ADA1B76D419F4BEB580E4DB6D757FA6B15286593B90216E59E496342A "单击放大")

整个数据区可以分为五个区域：

① 工具控制栏：提供收藏、离线符号导入、泳道过滤和数据全量展示等辅助功能的管理能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/hOahg9CMRgiEP7LhDKU0iA/zh-cn_image_0000002798591380.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=232F32CBDBE31C124A656B6518037DE94CE55F04C7496C0DB857395F55FDE4FD)：离线符号导入按钮。点击后可以导入带有调试符号表的Native库，对应的Native函数栈符号将被还原。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/gLivYuqiQ8yST52bV880wA/zh-cn_image_0000002798751306.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=14BD8A86770926FCF6C49E27C37052B558814357E56D037C8E79E51F5C052A6E)：收藏泳道的隐藏/折叠按钮。激活后会隐藏/折叠收藏的泳道，高亮时展示收藏的泳道。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/97U6KuWHRqGCuk2Z9ajEfQ/zh-cn_image_0000002798751296.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0E741E3277A2C24BC54C3482CBEBDA37E95DF4E29F82D60AD8E7BF10C0F2AD0)：泳道筛选按钮。点击可选择泳道进行过滤。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/-EcduL-DSmKgy8O9Rn_wsw/zh-cn_image_0000002798591394.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DF79FFF33910CB95AA0FF758D0E57982D682D0F63A45A8F46D807F0A4E95262)：数据全量展示按钮。点击后时间轴尺度自动调整，将展示会话完整时间范围内的数据。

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/OBv-Awq9Sge5j4Cm2SWRmg/zh-cn_image_0000002798591392.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FA6C3111610FC63E4E5E000424921A565CEDB1349B73806004C91D6A5D970FA "单击放大")

### 时间轴控制

DevEco Profiler工具提供了各种丰富的时间轴操作功能：

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/YBRRvEcjSIuYJZBuF4225g/zh-cn_image_0000002827031287.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1779492187FDFEB98D3AF4FE55EF1F686B63F6DE0CF7B8A386144DC45D302AC)按钮展示全量数据，时间轴尺度会自动调整，展示会话完整时间范围内的数据。
* 鼠标单击右侧泳道数据区后，使用快捷键A/D或使用Shift+鼠标滚轮，可以调整时间轴所示的时间范围；通过快捷键W/S或使用Ctrl+鼠标滚轮，可以调整时间轴所示的时间范围的大小。
* 拖动泳道右侧滑条或者滑动鼠标滚轮，可以控制泳道上下滚动。

更多快捷键使用方式请参见[快捷键](ide-hmos-shortcut-key.md)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/eEqAfZv2RZ6ZHMEhSRPI6w/zh-cn_image_0000002798751300.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D7077F8DF094F5A70E20EB89DC45DA1CC6D4DD9FA8860BCF35A7FF70C898000 "单击放大")

**说明** 

使用W/A/S/D等纯键盘的快捷键操作，仅在已激活的泳道区域生效。泳道区域中存在亮蓝色的选中边框即为激活状态。

### 添加/编辑时间标记

为了便于开发者记录分析出的关键时间点，DevEco Profiler工具提供了两种时间标记功能供开发者使用。

* 方式一：单点时间标记。单击需要关注的时间点，添加的时间标记显示为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/tn7frN89S5mHbRm04ro3hA/zh-cn_image_0000002827191231.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=D75342CA1A348D5580D9EB9B576BEBF0EF8640F837A5EC8DB77745CAC94F0E56)（快捷键为M，颜色可自定义）。
* 方式二：时间段时间标记。鼠标框选要关注的时间段，单击该时间段右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/QfEXqsc2SiKzt6Scr4UYwg/zh-cn_image_0000002827031273.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=F61A451743987B3F729D2295C3AD07C2D399DDF152AE6250B28A28FD3052EF26)添加时间段起始标记（快捷键为Shift+M，颜色可自定义），如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/077dZ92XTGKdQEHplaqNVg/zh-cn_image_0000002827191223.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=E07AC081EEBECCB8D61C842C46753056C5768E25FA1A0FAC22272E864511678B "单击放大")

标记放置完成后，支持使用**C****trl+**，向前选中单个标记，**C****trl+.** 向后选中单个标记；**Ctrl+[**向前选中时间段的标记，**Ctrl+]**向后选中时间段时间标记。同时，支持通过单击鼠标右键点击**编辑****标记**，在弹出的标记属性框中修改标记的描述和颜色信息，或者**删除标记**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/4AwXErAZQXSFONWgHyw7dw/zh-cn_image_0000002827031275.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=98C7577A3E466B0165DA7F06A07214E26603D4A3D15A27478DC8003C52540C00 "单击放大")

### 收藏泳道单元

在使用工具分析，可能会遇到泳道单元过多，导致想分析的泳道单元间隔过远、分析低效的情况，使用收藏功能，可以帮助开发者将关注的泳道单元提拉到泳道区域的顶端。将鼠标悬停在想要收藏的泳道单元之上，出现收藏图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/DePmEyb4TOuyDxncQ246ow/zh-cn_image_0000002827191229.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=329A32939E414363EB5F970889506461F3231FB077BF8B0E052F72AA6740F8D2)，点击该按钮即可完成收藏，再次点击该按钮则取消收藏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/mJGg9OEgROC7EuOkMcif4w/zh-cn_image_0000002827031285.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=512065EF9D37594A91BD826E69EE56AEBE3343A6E51F18121E677B2937638245 "单击放大")

此外，由于顶部区域空间有限，工具还提供了压缩泳道的能力，点击泳道中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/Hwpz8TgoTxuBBzLikKbSgA/zh-cn_image_0000002827191227.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=377EEE7E2C11D821534E78F3A88C5B0E54E30652FD9D7F6A833640E54ACEB01D)图标，可以将收藏的泳道单元进行折叠。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/x0FaiGFdQhijWF4YSn5n8Q/zh-cn_image_0000002798751298.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A297755B309D9937F19898455A9047A62467A8660DF0A9E0F552B1982C0D7AF "单击放大")

如果收藏的是父泳道，且泳道标题展示不完整，当鼠标悬浮到泳道标题区，会提示该泳道的泳道标题信息。

如果收藏的是子泳道，当鼠标悬浮到收藏的子泳道标题区，会提示该泳道的父泳道和子泳道标题信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/MAhrGmx3QVya4t6vHxXDMA/zh-cn_image_0000002827191225.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CF06FF26D44B9FC35357A34345C026AF72C939411BD2AAB90281CE11A806B48 "单击放大")

### 离线符号解析

为便于开发者分析Native的函数热点，工具提供了符号导入的能力，开发者可以点击工具控制栏的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/5rFk0Xl9Qk-voEUfvSKgsw/zh-cn_image_0000002798751304.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FE5DA8A444A1C25A3FAA65A767BF09C34B96CC799D0A2FFF64618A75BD33E65)按钮，选择带有调试信息的so库导入，之后工具会利用此信息，将采集到的函数偏移信息转换为对应的源码符号（包括系统so库、用户自编译的so库、三方库）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/TUSAr4trQMqUh825JMga8Q/zh-cn_image_0000002798751302.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E25B86A505BD634BC3B902237288364942E904BA0C7007506A19E3E2E60406C "单击放大")

**说明** 

* 离线导入携带符号表信息的so库，需要严格保证与release版本的so库保持同一优化等级（如-O1, -O2, -O3等），可以在CMakeLists.txt文件中查看或配置编译优化等级。
* 离线导入携带符号表信息的so库，需要尽可能与release版本的so库编译选项保持一致，防止so库起始地址不一致，影响解析正确性。
