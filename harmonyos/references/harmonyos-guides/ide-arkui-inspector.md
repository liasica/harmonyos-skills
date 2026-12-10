---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-inspector
title: 布局分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 布局分析
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:48+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:b2137b7c9794c7cf7515cc2b2dcfd48e6719f36096214ed04e883aee7cec21b7
---

开发者可以使用ArkUI Inspector，在DevEco Studio上查看应用在真机上的UI显示效果，并通过查看多次操作后的界面状态，快速分析定位UI界面存在的问题。

ArkUI Inspector支持的功能包括：

* [查看设备上应用的UI显示效果](ide-arkui-inspector.md#section1645813371383)。
* [导出及导入应用UI界面快照](ide-arkui-inspector.md#section0442629153111)，脱离设备查看UI显示效果。
* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* [UI组件源码跳转](ide-arkui-inspector.md#section1226015494335)，选中UI组件后点击源码跳转按钮即可跳转至源码位置。
* [查看当前页面上所有组件显示区域](ide-arkui-inspector.md#section1137025915336)。
* 在组件树上选择自定义组件，属性列表显示当前组件配置的[状态变量信息以及影响组件](ide-arkui-inspector.md#section19923158103412)。
* [查看窗口交互事件](ide-arkui-inspector.md#section516993011576)，包括触屏、鼠标、按键、滚轮、窗口焦点变化事件。
* 按照组件粒度[3D展开应用](ide-arkui-inspector.md#section138812162416)，方便查看组件之间的嵌套、遮挡关系。

## 使用场景

针对界面较复杂的应用：

* 通过组件树查看组件的父子关系，检查是否存在冗余组件。
* 针对应用在真机或模拟器上运行出现UI界面显示异常，尤其经过多次界面复杂操作后产生的界面错误以及后台逻辑错误，进行问题分析定位。

## 使用约束

* 已通过USB或WLAN连接设备。
* 仅支持Stage工程。
* 仅支持全屏应用。
* 不支持应用市场上架的发布签名应用。

## 操作步骤

1. 在菜单栏点击**View > Tool Windows > ArkUI Inspector**，或者在DevEco Studio下方点击**ArkUI Inspector**，打开ArkUI Inspector。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/tTcP5SFrSNi-eG7E2yqTzw/zh-cn_image_0000002821822491.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F682B40B0556421DE1ECC76D95EF08DEFDF29930925A850831295C5E5857443)
2. 点击RUN![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/O5HRvKGMSpOqcqPp0BrTlw/zh-cn_image_0000002821822525.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=A326CB103E7C26E83F72D455A1C3F6C88F182F5729A2A0AD0D5216F33AAA2E9A)或者DEBUG![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/itjvZsRWR0SjfbNwqNCUnw/zh-cn_image_0000002793022600.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=B815BBD43A2EE371CED0BC58A6A7A41651265BF3564C08B2DC153E392C59829B)按钮，将应用推送安装到设备上，在设备的应用列表中选择当前显示在前台的UI进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/6Fva4s7NSc21vzRPQKCYVA/zh-cn_image_0000002821822477.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C56BFEE50B4D3FA6408150DC6CA10703C81FD818AAC04B175860A3834730F9A)
3. ArkUI Inspector左侧为当前的组件树结构，中间栏显示当前设备的UI界面，右侧在选中组件的情况下为当前组件的属性信息。可以在左侧组件树上或在中间UI界面点击选择组件。当设备上UI发生变化时，可点击中间栏右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/eo9sti2MSYaOBhBtu2oBqw/zh-cn_image_0000002792862626.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F564A291BE6B3343E88F31AD517F48D91C8809DA7AC1381019DFDF2932521CF)按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/xT5bAGJOR22oks26Kydeaw/zh-cn_image_0000002821742501.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=C67E8D4E12337536B4B4BFA8A210659EF48EE1EF7AA52038DD1D34294086F577)
4. 在设备框，点击设备列表的最后一项**Stop inspector**，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/aKcQ0bY5Q1W7KezANROPMg/zh-cn_image_0000002821742513.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=D77810866735FE30B888953A86233FDEEB82750588931232D92389591F023077)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/_asuPF2BTQmxWm7TmRappQ/zh-cn_image_0000002793022562.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC3522ED207D8D946160AA0ECD827D8EEF00527BACE1EABC5F89567D93500F3F "单击放大")，勾选**Show Tree Statistics**，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/XB1tOzMJQuCz1r7M59R40Q/zh-cn_image_0000002821822521.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=586456636B1BFEE62E993D661D472A41C25061D9BEC343A0E30DFF87F70EEE6F)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/Rva4pb9fRimpsq-43Agt7w/zh-cn_image_0000002821822517.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC5A6885FE89F838F89BECA8FE75922916A6F174580614EFEB74A3C7A2828F1C "单击放大")，勾选**Show Hidden Components**，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/UgWZtczFQvmpVX7JnNYNzg/zh-cn_image_0000002821822481.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEBC62E031A77E0813FBDB1D3CFD0A3BA73A7FF65D901DF1E0DF4757BCAA7CC7)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/FCO7r2Y5QF26H11iwnxp2w/zh-cn_image_0000002792862566.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=00945FBD705A9C56E04A8F13E553B2CB7FEEB76D5647218972D1D0407AC8A8CD "单击放大")，勾选**Show Custom Components**，可过滤自定义组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/WLUd9vIaTZeeDLOejG1aKA/zh-cn_image_0000002793022560.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=DABD762E05F32227BBF7FEDD1599FDB97EFAE1C31A8676754A87E82FD6469196)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/wUGlHf7yRTCjvtIhF3aWHg/zh-cn_image_0000002821742525.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=989BFB31CB1237A77AD88CA57BA1F66FF20D2BD107BA50C47C57420F3566621F "单击放大")，勾选**Show System Components**，可过滤系统组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/qmdNs4wCQbqrhcQOoHNy1A/zh-cn_image_0000002821822497.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A93C39AD59640E53236798BC343DAFE628E619CC5FCA1D40EECC98F250F9ACF)

## 导入/导出UI界面快照

ArkUI Inspector支持导出及导入应用UI界面快照，脱离设备查看应用UI界面显示效果。

* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/zwItDqEgTzWpqyfl5AtafQ/zh-cn_image_0000002793022534.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=F69EEFB67A54D281F3AFD70DB6751EAE07FE9C9B6B254430AB99C0E9EBC4BA5D)可以导入本地的应用UI界面快照。导入成功后将在DevEco Studio中打开该快照。
* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/DY2yzxfsQkWx8BcqwFPVew/zh-cn_image_0000002792862630.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE9878BC509DC70A3EBDE9300753CC57AD61345EE458CDF4CFEB770B07CB2EEA)可以将应用UI界面快照导出到本地。导出成功后将默认在DevEco Studio中打开该快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/XCXCT5QURhexwBW-5u3PIg/zh-cn_image_0000002793022594.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD82B33B2F045D3586A7FDB0598239F512E7F85BED71911A66FDD9CB1A0124F5)

## UI组件源码跳转

1. 单击**Run > Edit Configurations**，勾选“**Enable DebugLine**”，点击**OK**保存后，重新运行工程，表示开启源码跳转功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/KQJRh6ydS66YkjOAa6frTw/zh-cn_image_0000002821822531.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A2E803B44A2C3804B52524236F5BC5CE6DA965B5580C816B6547C0E757434FB)
2. 在ArkUI Inspector中，选中要进行源码跳转的UI组件，点击右侧的源码跳转，即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/qM2q9gsRQqCz5TrVVnkLQg/zh-cn_image_0000002792862606.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=147C30E9AF3A9E1D46D257FF0DBB41B8893D12C9CCE863AE0628BF139BCB22A7)

## 显示布局边框

在UI显示设置上，勾选“**Show Component Border**”，可显示当前页面所有组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/ozP1t7FpRrC0Ch_nTHHm5g/zh-cn_image_0000002821742507.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E212DF5EA5B2F64F8C0C05FDF7FACDEF57AD5891C0D722DCEBD879C0558459E)

## 查看UI组件的状态变量

点击自定义组件，可以查看自定义组件的状态变量，以及状态变量影响的下一层组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/3Z0pxEu8SIyMXNL8tMa0sg/zh-cn_image_0000002792862590.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C87DEEF74F5BE2CD278DB6F29B0877F924D5D1CD6688FB3306CE58E446E9741)

## 查看窗口交互事件

从DevEco Studio 6.1.0 Beta1版本开始，支持查看[窗口交互事件](arkts-interaction-capability-overview.md)，包括触屏、鼠标、按键、滚轮、窗口焦点变化事件，帮助开发者定位窗口发生失焦、获焦、重绘等问题。

选择**WindowEvents**页签，点击Start按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/nrsdPobJRM6nWNcf7dfJMQ/zh-cn_image_0000002793022550.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=939305D67007879263EF7FEFFC6490981FBC7A08403EA6335988E9DE0F5BA039)，开始上报事件消息，包括事件时间戳、窗口ID、事件类型、坐标等，支持按事件类型过滤。点击Stop按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/CesPd-xWTnmwrCJ7IhuqJg/zh-cn_image_0000002821742521.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5FD2631812E92568AF134C94370CC7F55FF6696E50BFFE9FB043DA5F411EB42)，即可停止上报事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/KefC5oA7TkGTmnwBkjK3MQ/zh-cn_image_0000002821742511.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=09E60EA482F4F676D5C5A7C53149412CFFD8457BD0FC784172DAACDE762DF01F)

## 3D展开应用

ArkUI Inspector支持将应用按照组件粒度进行3D展开，即UI界面能够在Z轴展开，方便查看组件之间的嵌套、遮挡关系。

该功能从DevEco Studio 6.0.0 Beta1版本开始支持，同时设备系统版本需要升级到API 20。

### 使用场景

* 点击图层可以精准选中和查看被遮挡的组件，可用于定位组件是否被遮挡等问题。
* 3D视图展示的图层均是组件树上参与渲染的组件，可帮助开发者判断组件是否需要进行渲染，例如过长的列表、不可见区域是否需要渲染，帮助开发者优化渲染性能。
* 对于页面复杂、小组件较多的场景，在组件树或者2D视图中难以选中，通过3D视图增加图层之间的距离，能够有效地突出小组件，使其更易于选中。

### 进入3D视图

点击3D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/SZzgs1VUQw2wB7h20FjAAA/zh-cn_image_0000002792862612.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3F3CB85519DDEBA4D7425A19513678AE1F8CDE9ACDCF1BE916EC43C328C2539)，进入3D视图。首次进入3D视图会加载3D数据，请等待数据加载完成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/XwgWH1s_SuKp3ll7bUT0Qw/zh-cn_image_0000002793022546.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=99F3EDF286EDE8744EF0958E8E278FECB9EBED69157EFF7AFAC1E9EB4B8D3B63)

### 基础操作

* 旋转视图：按住鼠标左键移动。
* 平移视图：按住鼠标右键移动。
* 放大/缩小视图：滚动鼠标滚轮。

### 隐藏前方图层

选中图层后，图层会显示蓝色边框，点击Hide Views in Front按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/_CTh0ShxSFi-DZLj22rKTA/zh-cn_image_0000002793022538.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A15611E493D38478670E6FFE8A3F0E14AFFEE141B877AC93DCD973EB6D7D6F6)，能够隐藏当前选中图层前方（朝向用户）的所有图层，避免不必要图层的干扰。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/gjEFptwoRBu1xnAIZGO97w/zh-cn_image_0000002792862598.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=844E8445927AD52454766A9AE15D1AA998D382A5657BF4457623B624274B55CD)

### 隐藏后方图层

和隐藏前方图层类似，选中图层后，点击Hide Views Behind按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/_SAnKxpuQNGgO6jf_ie3IQ/zh-cn_image_0000002792862614.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=822CD159FCBF8C73B61F3690BE7A7EFA4DC4DF6498519DD986907E4C3FFB8073)，能够隐藏当前选中图层后方的所有图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/S4O3d4EXQ2yxGjBtRrDALA/zh-cn_image_0000002821822499.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7DA285879ECD426523E009D22B1511F4D3C49E3769B47C7C36431F102D5E754)

### 恢复隐藏图层

点击Restore Hidden Views按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/JMonA3zWRDOPjQV5O8Di4w/zh-cn_image_0000002821742543.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=72256249BB2F86BD1931F519541868CA79148B8776ED8F9951E177BA6263FF14)，能够恢复所有隐藏的前方图层和后方图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/XeULvSvnSxaN9waEF-NKuw/zh-cn_image_0000002821822485.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=B42817E1DCB44CC4015533DF09AF02A5BBB0AB4308EB6DF4D79C144C01CA802F)

### 切换图层排列顺序

图层有两种排列顺序，id顺序和层级顺序。

* id顺序：默认顺序，即渲染的顺序，也是组件真实显示的顺序，图层的遮挡关系和实际应用一致，每个图层显示在一个Z轴平面上，但如果图层数量较多，会导致Z轴过长，操作不方便。
* 层级顺序：组件树上同一层级的组件，在3D视图中会显示在相同Z轴平面上，能够有效减少3D视图下Z轴长度。

切换方式：点击Switch to Layer Order/Switch to Id Order按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/PGCaj8Z9QqOVhMfXKRd9Xw/zh-cn_image_0000002821742539.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A0FDAD89993767C181A7F46310A30734B74F8C4E1A9E27F3D987849B8903E71)，可以将图层的排列顺序分别切换至层级顺序/id顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/hN7S1AcxTz6sBUpw9vOShA/zh-cn_image_0000002792862584.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=346D267864364D813ED22AB29F7B55E458CCF816862EBFFDF33007BA36D81464)

### 调节图层间距

鼠标悬浮在Adjust the Gap of Layers按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/PVkZocoTSgSVYaYQzaOf1A/zh-cn_image_0000002793022576.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A86D98D761380EDAFF7027F8EB7C87475A255D8FDB73E6876B4D1503207B544)上，出现一个拖动条，拖动后可调节图层间的距离，范围是0~100px。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/Id7Ix-eTT825VFfeIpQOVg/zh-cn_image_0000002793022544.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C54A3BAF9A2A2CF77C793035C448DEE4BD3A07F75BCA591B33C523A87CBF3E8)

### 显示/隐藏图层边框

DevEco Studio默认给图层加了边框，此边框并非应用自身边框，便于查看透明图层。点击Hide Border按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/hE8XoSKST8-ighXVWZv9-g/zh-cn_image_0000002792862628.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C6ADF1A514AD983E8C8626A6D90EA9933111973EDD3B4DC02343FD4F88C9C47)或Show Border![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/7KVA2hLaS1mewJh5amUpzg/zh-cn_image_0000002821822509.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=83441F156D5CC00EC170C40B3BED9B4C3EE5117CDDFF597C9B29D8048266A050)可以隐藏或显示图层边框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/xKkW0fSrQf2iRExSR64i5A/zh-cn_image_0000002793022582.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBA9C369020A2E378C82DC244A6FC206D8202983F740334E09BBBA3CFBCB1DC6)

### 放大/缩小视图

点击Zoom In按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/xG58bdMzTJifNQ3GUo1P2w/zh-cn_image_0000002821742531.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F19BE7FCB8C22F03BB0C32FE2C757DAAC430CFE6BA71D89F63A318061A1B4D5)或Zoom Out按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/ypnptgbMSziAHy20BOR1pQ/zh-cn_image_0000002821822501.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=787EB3386A89BC90902F9F5880A49945951FEF437CAC31A635B9D1A311EC1A0D)，能够放大或缩小3D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/gnlODlz1QrOrB_Dpw7zFMw/zh-cn_image_0000002821742537.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=9905416DA37FC93B22AF92CC0F80EDA640CD0B35DC8D8A2A729BF3C3A1B9D729)

### 自适应窗口

点击Zoom to Fit Screen按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/vqeCAmKTT0Cogpu9_sym8g/zh-cn_image_0000002821742493.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=32DE21880004D17F2651D8F1A2EA550F70F6525925944A834B532D4B66CA5815)，能够自动根据窗口大小，调整3D图层的缩放比例，并使3D视图回到区域中间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/g9aS_K8CR_anoHrtWOLyvg/zh-cn_image_0000002792862618.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=981AB3057368799E32A4605C620C9D44878211B8E5F8FD47430C7E8ABCED77B8)

### 切换正面/侧面视图

DevEco Studio默认展示侧面视图，经过复杂的旋转后，可点击Switch to Front View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/fgVp_UdbQhmnrfkoGPU2Pw/zh-cn_image_0000002792862622.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA01C47EA2CC0348DE4048ACB42C6E8D68B0556D4B4B8742E57C1FAF71C21D07)或Switch to Side View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/kbu4QalKSaWdJkKgpMywGw/zh-cn_image_0000002793022598.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=799AE7B12ACC4E65BEF62D87947AAC151ED9F7308536D2CFEB116F363013EF66)，将3D视图自动调整到预设的正面或侧面视角。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/VkjAtJTzTQaqt-jHbbMxLg/zh-cn_image_0000002821822483.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8441D64B619B72DFB67CA85BA018A0B0D17182C98030401B24C3B428720512F)

### 返回2D视图

点击2D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/wCot6Zu8TVe8AoWd1g8b1w/zh-cn_image_0000002793022556.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D04FDA84FED37570E0EF04C9D034C9582CA9C6899B83CE8BD49E6EE6FA2B425)，可切换至2D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/tfQQj8ETTWqzoir6ISePIg/zh-cn_image_0000002821742527.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E4638DB02054CE3DBA753752A31262BBA3772EDF450012D0BDDA97ED5ADD5FD)
