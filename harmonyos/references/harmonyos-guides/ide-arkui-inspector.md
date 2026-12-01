---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-inspector
title: 布局分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 布局分析
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:18+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:bfbf8763bbe79faf9876bc1731a25b528cc5501a11fce6a64694f9810dae8fb4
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/zJDBU4-0S7GfQK3tdZxZFg/zh-cn_image_0000002821822491.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=30EFCFCD89A82E94BEA59E9159C57D95BC9DCE9BE0684B09FD738423CDE7E930)
2. 点击RUN![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/8N4UZx5eRpaGDBKX2J0NKg/zh-cn_image_0000002821822525.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD349EFF7746CA51510F887C3A9BEFCAB283F2D22566C1BC8C7BD5DDF04E3AED)或者DEBUG![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/yXeJLo5tQ3K0LsBuW49fSg/zh-cn_image_0000002793022600.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=23C236AB891D34482207AEFAF979795463F0C65ABF6E0DE0CA05341AF8DF9D21)按钮，将应用推送安装到设备上，在设备的应用列表中选择当前显示在前台的UI进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/SZJjfaGDTUiuyNu6E4k3Ew/zh-cn_image_0000002821822477.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=112D96A9B93AA821E3F96FFE5B8871B51E03C4C0586CC3F0BEAD0A26FAFE7E10)
3. ArkUI Inspector左侧为当前的组件树结构，中间栏显示当前设备的UI界面，右侧在选中组件的情况下为当前组件的属性信息。可以在左侧组件树上或在中间UI界面点击选择组件。当设备上UI发生变化时，可点击中间栏右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/ccj3gJbLR9eWWAiWyPJ9iw/zh-cn_image_0000002792862626.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2A917302D0FFB0EE1125B684D6847E77427C39A8845A1180E6B8A2917D99D5C)按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/vn75fMpXTqCKlupXdcQMxQ/zh-cn_image_0000002821742501.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F63416D192654C0A6CBE6C6F63DC7A47C4B04831110CA9563DEDF246E8F4586)
4. 在设备框，点击设备列表的最后一项**Stop inspector**，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/A9oXgx71Q1-hq_YWHsU08Q/zh-cn_image_0000002821742513.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=A317DCBE1C802BC6E17206E2A5886BF6A7F519F9918911DCAEDC64496DDB98D0)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/OVI5yX28R_uVF927Kl1UhA/zh-cn_image_0000002793022562.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=47D106BC3FC3DE19EF2ABC8E7F15B8271FD117EFFEAE5A5E947530C43A9C21F8 "点击放大")，勾选**Show Tree Statistics**，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/kuG40KH0TJ-QKJ8Cc5JsaA/zh-cn_image_0000002821822521.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=27ED780C559CD0DD8943E2B89448C395DBA59F6B031D041F76F4BDC22C1CE6E0)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/A7XeCFbxT0uunBF_6wjKCw/zh-cn_image_0000002821822517.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8D45491B4EC615D86E2A39D746B81DCE5AB04171656E41AB825081FD49E99BB "点击放大")，勾选**Show Hidden Components**，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/q8lzQ2bETi2XbQIAHuqAgg/zh-cn_image_0000002821822481.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=B68994B01D2D768DEC9291EE026DCBFE2F5A9F41CB48494974643AEAA0113C25)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/Ryg5TfABTC-jF9zv5ySAFg/zh-cn_image_0000002792862566.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=56E8A47562D3FD916DED53AADBB24B39D5C1B42A1293A8CDC1FAA415DA15BE9D "点击放大")，勾选**Show Custom Components**，可过滤自定义组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/iK8AXERrTWWI8lcjLJSuuQ/zh-cn_image_0000002793022560.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD7C090461437366447E115F436C599B9D3890ED9B2645FC526D08B068AECF7E)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/Q35UJaV8TPGV6XhCHRDC3w/zh-cn_image_0000002821742525.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=68B25FE7F916D6EDDE25B5CC4F1B1E87A1AB6BCD4FEBC4A075F310A835DF415D "点击放大")，勾选**Show System Components**，可过滤系统组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/suq5XvtgRzSjpcQf6yLlCw/zh-cn_image_0000002821822497.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=584EC8BA884B38CC897E03160D77782DDF89086F1B2687D9F6345F09151143DD)

## 导入/导出UI界面快照

ArkUI Inspector支持导出及导入应用UI界面快照，脱离设备查看应用UI界面显示效果。

* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/ssM9IFgTSBWHR0jJIkrjhQ/zh-cn_image_0000002793022534.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7AF0DFEED5A37D26984E66DA0CE746D58D599492014C8CC8A2DCBBC851DE1BE)可以导入本地的应用UI界面快照。导入成功后将在DevEco Studio中打开该快照。
* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/m2tM-KNsTEKQ0OwG3dLj4g/zh-cn_image_0000002792862630.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC6803FCE45B31BE56715A57C5351C7CE7DE9AAFCDF7AF6E1E434A04A47FB6D4)可以将应用UI界面快照导出到本地。导出成功后将默认在DevEco Studio中打开该快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/C8cPNO_7RHe58sLsSjD7JQ/zh-cn_image_0000002793022594.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B9CFA4009487C5D36243B4423E1492DAC2FFEF7EDA68A5827B666DA9336BCC7)

## UI组件源码跳转

1. 单击**Run > Edit Configurations**，勾选“**Enable DebugLine**”，点击**OK**保存后，重新运行工程，表示开启源码跳转功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/2Hvh2qrgTvaf-6E4a5i_mg/zh-cn_image_0000002821822531.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=8841EFD1C659DA3E8FFCF773B2B6A9ED0BACA063B3A79EC0CF49911C835AE4C8)
2. 在ArkUI Inspector中，选中要进行源码跳转的UI组件，点击右侧的源码跳转，即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/FXwSXvfhRsCCJazS6qdKjQ/zh-cn_image_0000002792862606.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B23C97444BA0997AE3F540A6C33F5D82346CFD71BCF1E58489D7A6191E7292F)

## 显示布局边框

在UI显示设置上，勾选“**Show Component Border**”，可显示当前页面所有组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/_M5RZ92yQ02S6h1VV4W1DA/zh-cn_image_0000002821742507.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7FB92E7B8C336C87CADFF761DAEEB9C455C69FBFFDC066891F3BA55685F0BF3)

## 查看UI组件的状态变量

点击自定义组件，可以查看自定义组件的状态变量，以及状态变量影响的下一层组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/RT7LA_wOTbK6mA2N3nQVgQ/zh-cn_image_0000002792862590.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F59F333783712252F80D8E22914361888CA30C430A37E8B3E821CFF6902733C)

## 查看窗口交互事件

从DevEco Studio 6.1.0 Beta1版本开始，支持查看[窗口交互事件](arkts-interaction-capability-overview.md)，包括触屏、鼠标、按键、滚轮、窗口焦点变化事件，帮助开发者定位窗口发生失焦、获焦、重绘等问题。

选择**WindowEvents**页签，点击Start按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/uP_0ooWiSWKgpTsOY4Y0KA/zh-cn_image_0000002793022550.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8B09E2A3F45C368F7BA68E62BA94427B5CB3C285730E45D20891A0A036FC341)，开始上报事件消息，包括事件时间戳、窗口ID、事件类型、坐标等，支持按事件类型过滤。点击Stop按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/CbEESEwVQdCIgI46h4nJDQ/zh-cn_image_0000002821742521.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB3EA7BA6B5CF2F920C5A85AF70FCEAF71F9E20B15A7A3F1B1813A8064D9D542)，即可停止上报事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/sOQ7PXwoSWGVpee5aVsiag/zh-cn_image_0000002821742511.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EACF0CF449FAB0E213DEDD0CBCBE5EFAC2CA1B933A291DA74F13D136DC9BB0A)

## 3D展开应用

ArkUI Inspector支持将应用按照组件粒度进行3D展开，即UI界面能够在Z轴展开，方便查看组件之间的嵌套、遮挡关系。

该功能从DevEco Studio 6.0.0 Beta1版本开始支持，同时设备系统版本需要升级到API 20。

### 使用场景

* 点击图层可以精准选中和查看被遮挡的组件，可用于定位组件是否被遮挡等问题。
* 3D视图展示的图层均是组件树上参与渲染的组件，可帮助开发者判断组件是否需要进行渲染，例如过长的列表、不可见区域是否需要渲染，帮助开发者优化渲染性能。
* 对于页面复杂、小组件较多的场景，在组件树或者2D视图中难以选中，通过3D视图增加图层之间的距离，能够有效地突出小组件，使其更易于选中。

### 进入3D视图

点击3D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/2IVe8LujTb-6AwpSKtbzOw/zh-cn_image_0000002792862612.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=265C234E2012D2D70D021C64753020B5A56F1C56491BDA39F89DB386C9D59E62)，进入3D视图。首次进入3D视图会加载3D数据，请等待数据加载完成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/ifmoHF2eTG-jKwWe1XMyiA/zh-cn_image_0000002793022546.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=33E3D6E5E8BD54DB78620DACEA7D86B076ABE29AAF6444EB31BDFFFFE37851D9)

### 基础操作

* 旋转视图：按住鼠标左键移动。
* 平移视图：按住鼠标右键移动。
* 放大/缩小视图：滚动鼠标滚轮。

### 隐藏前方图层

选中图层后，图层会显示蓝色边框，点击Hide Views in Front按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/xx0yV5YEQqmUb_6th8bIRw/zh-cn_image_0000002793022538.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6C03AECE2D140F018BFD7659BB8E91DEA8DFD2A325A9D952E054FD73B2A403A)，能够隐藏当前选中图层前方（朝向用户）的所有图层，避免不必要图层的干扰。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/mt-yMAj-TiOYbOkdzcyi4w/zh-cn_image_0000002792862598.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=2445D15AB08A92A0334E68C920498A800530ADF1BADCDDC92DCAC46D2636A377)

### 隐藏后方图层

和隐藏前方图层类似，选中图层后，点击Hide Views Behind按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/T28CjX7KRpWZ9PAUn1rvLg/zh-cn_image_0000002792862614.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D7DF36332DA7A9D4B0948D2EAF135F98CA20ACCF938F945A48419A566FB6C97)，能够隐藏当前选中图层后方的所有图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/Ys_0m7fyRJaryQydSCk2Ew/zh-cn_image_0000002821822499.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FE3F1520B2B0D640A4FF1B1922CD4D969719F8CA2F5B5C5C820A8667224CE57)

### 恢复隐藏图层

点击Restore Hidden Views按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/AgyL4Qr8T76hHXl2byL5mA/zh-cn_image_0000002821742543.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=83C41CA351A4267B5087F01EDA0F2E17AFEFFC69FF962F577C84A5B5BD4A73C1)，能够恢复所有隐藏的前方图层和后方图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/KsYvbU7pRmGltEzh2gyGrg/zh-cn_image_0000002821822485.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAF0FEC0D7D87C34996E8E82D7E3E475D58F2A5BAA85A0575BB7DC8948C999B3)

### 切换图层排列顺序

图层有两种排列顺序，id顺序和层级顺序。

* id顺序：默认顺序，即渲染的顺序，也是组件真实显示的顺序，图层的遮挡关系和实际应用一致，每个图层显示在一个Z轴平面上，但如果图层数量较多，会导致Z轴过长，操作不方便。
* 层级顺序：组件树上同一层级的组件，在3D视图中会显示在相同Z轴平面上，能够有效减少3D视图下Z轴长度。

切换方式：点击Switch to Layer Order/Switch to Id Order按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/2uAlVHe1TXGCsJ8mL2lTwA/zh-cn_image_0000002821742539.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=6128682CBB29AB2CFE43D5D95E7493378243D022F60F8B92ACB675310B046688)，可以将图层的排列顺序分别切换至层级顺序/id顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/xMkLN4i4R8CweRJ6ZJD5UQ/zh-cn_image_0000002792862584.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA89B242973DDA6B5D7D62D8B94B5556D7397ECA3D738683B67CA659443483ED)

### 调节图层间距

鼠标悬浮在Adjust the Gap of Layers按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/sx3aK0owT-iUn7mnlypPAw/zh-cn_image_0000002793022576.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F02DAECDC2604855EB9367E6B99D24A08125EDF11922AEEE73093F2FEDBBD50)上，出现一个拖动条，拖动后可调节图层间的距离，范围是0~100px。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/0i5msSHLQpS5UN96pCkl2g/zh-cn_image_0000002793022544.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=F27F7305D3DA316B8AB944875520A80F5B2F2E4A9A34334CE2FADD11C1073223)

### 显示/隐藏图层边框

DevEco Studio默认给图层加了边框，此边框并非应用自身边框，便于查看透明图层。点击Hide Border按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/tvpaHekeRvC5loY221hp8Q/zh-cn_image_0000002792862628.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=741672D711B83F4E7BB8F0FEAD2F1D0E883F8F340F29AB7170CD15C26C40779A)或Show Border![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/woMWuoZSS22NQglyltbFlA/zh-cn_image_0000002821822509.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=107E8E794D3D30882DCFEEB01ED9B1D1679D57EFDE6D1ED4515EBE11C094F893)可以隐藏或显示图层边框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/OvyfxVpjQ_WHp7AkoaR7PQ/zh-cn_image_0000002793022582.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1BE4E53A9E82D8F9A3645B3BFABF305DFA46A6F1501A11634FFFF92CABC5C60)

### 放大/缩小视图

点击Zoom In按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/c18SWVL0S66rguf2hEWcMg/zh-cn_image_0000002821742531.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=55F1319ECEB2568D774066E12FAC3AFE3BD7BE3CA31BE6CD397D062578DA6594)或Zoom Out按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/Vu9tVuACT6ac-mLU32tQyQ/zh-cn_image_0000002821822501.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=91EF44CC31988C588A8100B6F6FF4B62C645F5F9382DB29303CE9FF6D2A0392C)，能够放大或缩小3D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/GeAOUHwwSkSenSQYKUWntQ/zh-cn_image_0000002821742537.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=B264894D43FE72BDE18881C35B0340C70070C38161EC7EDEBFB9F41CBC71F7A1)

### 自适应窗口

点击Zoom to Fit Screen按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/lrLUDpLqRFiA7DM65PhtEA/zh-cn_image_0000002821742493.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=B844B4A010E1A79723030BD1613D99B6D2E1A6C9BAE3BBF7E8DF3A1F94647CFE)，能够自动根据窗口大小，调整3D图层的缩放比例，并使3D视图回到区域中间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/PYELA_fcQbSnL5zNAQlL_w/zh-cn_image_0000002792862618.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EF4594BD31FFDEBC6C81483DDAC0B66052EB13212D4B9CC3CC31AB4E33702CA)

### 切换正面/侧面视图

DevEco Studio默认展示侧面视图，经过复杂的旋转后，可点击Switch to Front View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/0G3NJ6vkRzu5_MBndgH_vg/zh-cn_image_0000002792862622.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=695E881965544CEAE88187BE57338FAF0FF9E98E20151660949E34FA550703E5)或Switch to Side View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/nELOrIR-Tf-pHTJzPXkPpA/zh-cn_image_0000002793022598.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CF11ED0FE62D0539BA4753BB05AF5B471B67033BE28ADB7ACEACB150936D7C1)，将3D视图自动调整到预设的正面或侧面视角。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/cEdtHJ2rTNqVYyJ401pXcQ/zh-cn_image_0000002821822483.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=219E28A3F224E5015BC1C417B402CC788FEC7B4767F1D37D985E6F87C061AE14)

### 返回2D视图

点击2D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/Ek2Vgl0fTXuPM6r-Z9iJDw/zh-cn_image_0000002793022556.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF3588EFFE579BCCEF08982A02C924F06D930AD02C931CB6B04DC318B3CFB74F)，可切换至2D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/TrFKBbJQQN2Cm_Ha6J9WMg/zh-cn_image_0000002821742527.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F9BE00D48209C880E9C3F2B4F3B3ECA36C8A646CF5E4098992D943FDA0FDF93)
