---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-inspector
title: 布局分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 布局分析
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:33+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:d5ad57824a64dd322a969b7f23104e705a6d14a31279b390f3783fa265879d7a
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/y-qsGoZhTk619Fi17Pu3vw/zh-cn_image_0000002821822491.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4E96F65FAEC7E048C6EF67CEC7962A339C773F0982327A9381223DD58D61CF5)
2. 点击RUN![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/gGSPUz1IQkSYsMtYGBJWRQ/zh-cn_image_0000002821822525.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8C7AB5BA4EC4D8DCE766ECA8A6C39D0AC87DE58668817D637774FA2DDDB69AB)或者DEBUG![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/f_gIyryjQqmiVqXhFXHFyQ/zh-cn_image_0000002793022600.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDB9D1B11C28585A7B4515017AF9AF1C21D75670964491472251ED18AB20E4F9)按钮，将应用推送安装到设备上，在设备的应用列表中选择当前显示在前台的UI进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/hwr3o0nNSsWosRKOauSw6g/zh-cn_image_0000002821822477.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F3BB9C8C700B66D4C02FED113F793E30886B9EAA699D9A6EED682B4B86541ED)
3. ArkUI Inspector左侧为当前的组件树结构，中间栏显示当前设备的UI界面，右侧在选中组件的情况下为当前组件的属性信息。可以在左侧组件树上或在中间UI界面点击选择组件。当设备上UI发生变化时，可点击中间栏右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/cYAzQdurRxmFwDvmDHcwPw/zh-cn_image_0000002792862626.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=32204F7243BF0E4BB1B76CFE314929B0F05C0A55DDF0DFFE38A9AEB1D7AA4D69)按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/vlFBI877RmKP06Nra2mJZA/zh-cn_image_0000002821742501.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FB5417AD5789354E870C5DA6C7482C1AA83DDB0ED5C499630962A7389960406)
4. 在设备框，点击设备列表的最后一项**Stop inspector**，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/d7f6mib_TMeT7a0gwe1g-Q/zh-cn_image_0000002821742513.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=2055CAAA1C9A871FA3A57B4B3FFF50F431E0149EA91D1C2822B4D11BAD9A06D8)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/rHjQf09tSSOCrUNEDFGnqA/zh-cn_image_0000002793022562.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=691803E9A838C31B2448FC970D942FB389E1DC39308FDD2C07EF0A0A4425FB11 "单击放大")，勾选**Show Tree Statistics**，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/YJ2Kt1AoT0il_Q8pRTa0mQ/zh-cn_image_0000002821822521.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E235EEF3A4D4BCB1FA42BCE70C96777DE05E05B9572F9701B77933CC80963AF)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/6sKd44oTQdGe5Iv8ozpuMg/zh-cn_image_0000002821822517.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=21508CFF3E24A363B9E69E7E2A6E65C9411EB9C1239F824D9AE12C0DD071AA03 "单击放大")，勾选**Show Hidden Components**，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/OGlRvNoyTyi0_vpwISL-4Q/zh-cn_image_0000002821822481.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=D062E741806F0FED0935EE3FFD6D8E0419022B56B012446C22F73C1850DE13C2)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/fyOu7oMBRv-4OSpM0TeEJA/zh-cn_image_0000002792862566.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=618E848047DE3EE372E06E4771D7B7DCA1162CB70F0A40B67D6BA4E2973A86B5 "单击放大")，勾选**Show Custom Components**，可过滤自定义组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/y3R27IjmRmmRLbc1RYUVdw/zh-cn_image_0000002793022560.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=F609DDC81FAFC49B90F2D1CAE57B72E2117F455A957BFDEFC84FE9CF1DE01E78)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/EECHHAmgSwSn__6A-ol-pA/zh-cn_image_0000002821742525.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=E097CAED9755AC97F38F736E815FD66A20B802ED716BF462DB4C2FE32E20D6A9 "单击放大")，勾选**Show System Components**，可过滤系统组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/F05QwIvQTAuKnIR3VgySGg/zh-cn_image_0000002821822497.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=82B122E8E2F1BCC01A1EAE1D76BFAA5FCB3EC4E2B06C15B1BF3BF27951833AAA)

## 导入/导出UI界面快照

ArkUI Inspector支持导出及导入应用UI界面快照，脱离设备查看应用UI界面显示效果。

* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/oaaQmqBmTp-pDaRy84dkNQ/zh-cn_image_0000002793022534.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD29A53AE372FA4BA5A3C0F5A2500AE6E99B6DDDCF9A877B2EF795E724590DDD)可以导入本地的应用UI界面快照。导入成功后将在DevEco Studio中打开该快照。
* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/-kwfw50CQVK7_ZR7oexPvg/zh-cn_image_0000002792862630.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B013EFAABADA15A4F966E595E367BEE41F51D7DA7335DE0604E85CFDC3A0452)可以将应用UI界面快照导出到本地。导出成功后将默认在DevEco Studio中打开该快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/7kVh17KYQcKvqMVW6fn8Uw/zh-cn_image_0000002793022594.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=51C090A923C423A3D2D0DC82E227CA4B70654248CEFFE09B42C9F85D3BEB5071)

## UI组件源码跳转

1. 单击**Run > Edit Configurations**，勾选“**Enable DebugLine**”，点击**OK**保存后，重新运行工程，表示开启源码跳转功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/8fFc_ckDS4eRKurH1yvQyA/zh-cn_image_0000002821822531.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=518365776F3EC4E589A537BC4ECE3760BFB408665D51F6B5B343E4043900FAAD)
2. 在ArkUI Inspector中，选中要进行源码跳转的UI组件，点击右侧的源码跳转，即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/MUxJFdYBTz2aLhgxLrMdLQ/zh-cn_image_0000002792862606.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC6892C91EC151A3CBC8B2DA625EC7D31E79D60FA330D27E4FAB2A6C19E04A90)

## 显示布局边框

在UI显示设置上，勾选“**Show Component Border**”，可显示当前页面所有组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/gkNSA2RQRzGpRhzZV6xzNA/zh-cn_image_0000002821742507.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC1BCD6312C80422E6FCCAFB1386A0F0E34285CEC2D9740C7552425F7B2A7D54)

## 查看UI组件的状态变量

点击自定义组件，可以查看自定义组件的状态变量，以及状态变量影响的下一层组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/vL03iuQ2R56JiTh64zGCYQ/zh-cn_image_0000002792862590.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C0F0A042B16839B33D40BB11CFE5A46F442FCA2398CF56F748A9C50A5702670)

## 查看窗口交互事件

从DevEco Studio 6.1.0 Beta1版本开始，支持查看[窗口交互事件](arkts-interaction-capability-overview.md)，包括触屏、鼠标、按键、滚轮、窗口焦点变化事件，帮助开发者定位窗口发生失焦、获焦、重绘等问题。

选择**WindowEvents**页签，点击Start按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/T4yWLHi3T5O0KRJ2WhiN8g/zh-cn_image_0000002793022550.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE565EBFD1B9AFB30D14C8E3CB38CA5262A69638255E3AD678DEEFA28087EAD5)，开始上报事件消息，包括事件时间戳、窗口ID、事件类型、坐标等，支持按事件类型过滤。点击Stop按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/qxUTvd79R0C85PcwUEIUQQ/zh-cn_image_0000002821742521.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=B65E78B6645042EFA828EEC6559968B6599B5A94D5356C8270F4B3AEBF4144E5)，即可停止上报事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/yXPinHGjT7-rOqFQbQ-K1w/zh-cn_image_0000002821742511.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=443AF569872116BAA45FAAA550FF4BE968517F99CF3EB67BE00FE13FC1C6A123)

## 3D展开应用

ArkUI Inspector支持将应用按照组件粒度进行3D展开，即UI界面能够在Z轴展开，方便查看组件之间的嵌套、遮挡关系。

该功能从DevEco Studio 6.0.0 Beta1版本开始支持，同时设备系统版本需要升级到API 20。

### 使用场景

* 点击图层可以精准选中和查看被遮挡的组件，可用于定位组件是否被遮挡等问题。
* 3D视图展示的图层均是组件树上参与渲染的组件，可帮助开发者判断组件是否需要进行渲染，例如过长的列表、不可见区域是否需要渲染，帮助开发者优化渲染性能。
* 对于页面复杂、小组件较多的场景，在组件树或者2D视图中难以选中，通过3D视图增加图层之间的距离，能够有效地突出小组件，使其更易于选中。

### 进入3D视图

点击3D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/nJ_5SuKIQEaLnclgY2fmWA/zh-cn_image_0000002792862612.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8231E84DB6BB1CAE7F65EE93F8F3EF9A46CEEE290B6695F094BAEC1DEDBBBAE)，进入3D视图。首次进入3D视图会加载3D数据，请等待数据加载完成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/HRhea4dyRimU0oT4he2lEQ/zh-cn_image_0000002793022546.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=807309CD0A672E81450990CD203E000579BB90883C18A7D83E811AC5D376369E)

### 基础操作

* 旋转视图：按住鼠标左键移动。
* 平移视图：按住鼠标右键移动。
* 放大/缩小视图：滚动鼠标滚轮。

### 隐藏前方图层

选中图层后，图层会显示蓝色边框，点击Hide Views in Front按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/JdoIYBIQTqONCt34lqoERg/zh-cn_image_0000002793022538.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=30D4A1576D75F489EF2F40C9F333AF9A13EE2C4CD3FB57B58CA5153EBEE06431)，能够隐藏当前选中图层前方（朝向用户）的所有图层，避免不必要图层的干扰。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/27HJ26YaSbCpPHQgJMk3cA/zh-cn_image_0000002792862598.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4913ECD682592299873E2B9E77C7051F1241D2C126EAEBF3FBAAA859795236E)

### 隐藏后方图层

和隐藏前方图层类似，选中图层后，点击Hide Views Behind按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/wC4m_D5ZRZiPLhlBpvGEXw/zh-cn_image_0000002792862614.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=275FBB5FA2700F24E63BE16DD3A167392A1AA89A552912AE01A862F274D5BB3D)，能够隐藏当前选中图层后方的所有图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/isB1uVKFQ9W4i6RQd1qLVQ/zh-cn_image_0000002821822499.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5CC7DF9EB910B46FB5FB1855E5255D61AF546913F74B49AE281906394382B55)

### 恢复隐藏图层

点击Restore Hidden Views按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/dEfh28r1Saqac67vy5bgqA/zh-cn_image_0000002821742543.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=9353AAFBFD47A14163DA4ED3F9DD1D34939167265E8851159A247E478E7AAD27)，能够恢复所有隐藏的前方图层和后方图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/LAd7p0vNSQutfhg18LeZog/zh-cn_image_0000002821822485.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE0131D961E6DF3CCC333EBABE2F5D1976FDED0FD3FCF0801FFF4794D410233B)

### 切换图层排列顺序

图层有两种排列顺序，id顺序和层级顺序。

* id顺序：默认顺序，即渲染的顺序，也是组件真实显示的顺序，图层的遮挡关系和实际应用一致，每个图层显示在一个Z轴平面上，但如果图层数量较多，会导致Z轴过长，操作不方便。
* 层级顺序：组件树上同一层级的组件，在3D视图中会显示在相同Z轴平面上，能够有效减少3D视图下Z轴长度。

切换方式：点击Switch to Layer Order/Switch to Id Order按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/bR24UNv7QHOBMOkFq_dzEg/zh-cn_image_0000002821742539.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDE3AD53AAC3EE344B22991B13610C95DCB06A360DEA1FE6F4A5BC67BA305317)，可以将图层的排列顺序分别切换至层级顺序/id顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/rlsCeMJMT82aNdkD-QF2tw/zh-cn_image_0000002792862584.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BF4700946467CAC20D6DD5A140861538931A2AD8D1E42CAFD5695305176CF1F)

### 调节图层间距

鼠标悬浮在Adjust the Gap of Layers按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/PH0cNDXQTf2dRddLp7szTw/zh-cn_image_0000002793022576.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F1DB8965A22310212DBFB7386DC53183B0EFC11140FFF554B929BAF60ACE030)上，出现一个拖动条，拖动后可调节图层间的距离，范围是0~100px。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/Xj_KxS80TMK17Bi3ctJzmw/zh-cn_image_0000002793022544.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=24C063152CEA33ECB565A0AA0921CAC67F6EFF4C56FD4DB6B63242E4CF578C30)

### 显示/隐藏图层边框

DevEco Studio默认给图层加了边框，此边框并非应用自身边框，便于查看透明图层。点击Hide Border按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/QRt9p_OCRaq2zuSdEC0DrQ/zh-cn_image_0000002792862628.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D0155580B27B721BB123F7B3B0D6FAB6C26C36ADA41E952E312B17396DA8B3B)或Show Border![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/d9HAPDd6Qa2_AmjFWGhFdg/zh-cn_image_0000002821822509.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=93DFC4E3221FFB465F22F3E0A241B04DCBCB893634C829E6BD1E209EAEB68EA0)可以隐藏或显示图层边框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/j-g0jrCoRNS2EisZzcAVzA/zh-cn_image_0000002793022582.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AA658575486B2368334D937D06DA85B6E76507D0159E1A7BEA050086A891888)

### 放大/缩小视图

点击Zoom In按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/6NnIvoFDRZu-3KM_IWnyog/zh-cn_image_0000002821742531.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB2174E3E3F7B4EE4E9856A51EFA447C6B316B60EEB6A7AFB1C69EC6364B86F2)或Zoom Out按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/sNmo_JONQduW_YaPNNKnzw/zh-cn_image_0000002821822501.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CC7441289ABA5D96BE30F8AB15389545040FAC75FE08A684D51D827BE934505)，能够放大或缩小3D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/gSIU3VJwRFqtiOX76aEINA/zh-cn_image_0000002821742537.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=147BFB4BA41BEF0953B1EC4114DE402F60AF91B627CF3FAFF52C29EEAC2895B9)

### 自适应窗口

点击Zoom to Fit Screen按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/NJe57P1yRcK3DsuOIpU1hw/zh-cn_image_0000002821742493.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=51F0475F812324B764F0317B01C4145E5C1648C0EFC1B09609B47B778D0BA0BF)，能够自动根据窗口大小，调整3D图层的缩放比例，并使3D视图回到区域中间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/pHlBKBA9SuuDGUnO-l_ucg/zh-cn_image_0000002792862618.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E394FB66301DC31863D6F658BA2CB2D12DD54DEA241D668DB4D00B7A7AFCBAA)

### 切换正面/侧面视图

DevEco Studio默认展示侧面视图，经过复杂的旋转后，可点击Switch to Front View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/KhO5tT11SW-44l1uPuwwbg/zh-cn_image_0000002792862622.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5F0903DBB8F25A450FEF0D9D8538C04B1E9C44610B3A7EA0E11C14BDE556A53)或Switch to Side View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/2e1KqPD9T-uaNkR62v6nxA/zh-cn_image_0000002793022598.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=A950CFCE29ACC632A4F54EE417112648521E829F61C96A2F9F018669ECBBDA7C)，将3D视图自动调整到预设的正面或侧面视角。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/0pO7m-RwSQ2TQU-YGWlguA/zh-cn_image_0000002821822483.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=49693BC9C9CD005180E0D29E490E61F60182A3CC3B18E33FCE5869DEA2792AEE)

### 返回2D视图

点击2D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/FY5UgItqTleWYHAx6bafOg/zh-cn_image_0000002793022556.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C5ADEF2A2350D577A5D541888E98A9D078427487E2ACF544692BC769E025BA6)，可切换至2D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/vcC0e75jSQ6-zUBZV6PPrA/zh-cn_image_0000002821742527.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=618A80C046A162E0EC2511326D92B8227A3C5DB40882A2D32C425368506AAE44)
