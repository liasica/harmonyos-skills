---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-inspector
title: 布局分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 布局分析
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:19+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:db106e364dcf40bd8145f55125a73e3168c4ee871f0774b2dcc1831ad7e43a00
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/ex1Y_iZ4QR2XFFF34k8EBA/zh-cn_image_0000002821822491.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=155237571DD2E811C8B923F88814851C0A05692C5A235081C8B56CE3A8763FE9)
2. 点击RUN![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/ek_Njs5xSViEprw4LC4wVA/zh-cn_image_0000002821822525.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF82A084AD0DFC0C3955B4431C99397C2B218E97C1B7F061BB25CCD423815AF4)或者DEBUG![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/vmHz_hB9TJKlKqvtqPohLw/zh-cn_image_0000002793022600.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=E73B9FAF688D2EA0C119C375123A686FB437B9CAB4C4298680683D1F5BC1903B)按钮，将应用推送安装到设备上，在设备的应用列表中选择当前显示在前台的UI进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/sh8l5WYTQYSKHkKodMxtEA/zh-cn_image_0000002821822477.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=899B277FB33ABA726DC31A5E07B54624F0A5BC750047EEE6560D04A6F60BA7AC)
3. ArkUI Inspector左侧为当前的组件树结构，中间栏显示当前设备的UI界面，右侧在选中组件的情况下为当前组件的属性信息。可以在左侧组件树上或在中间UI界面点击选择组件。当设备上UI发生变化时，可点击中间栏右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/74IMmZBsRQ6iyz3FynHVLA/zh-cn_image_0000002792862626.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD200570AB5B7C0EF6332A7088A2A2CC3C15AE06DFCFBC02DA812E9E3C2555D9)按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/wjWQOgsmSjyssSvz3EMS2w/zh-cn_image_0000002821742501.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=23411EECF19E282861458707F8309FD0F3D4FA4F2BAD008C4EB015AAE32082A2)
4. 在设备框，点击设备列表的最后一项**Stop inspector**，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/k7gOhXi0TX6upaPOAatrzw/zh-cn_image_0000002821742513.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3CD0A3EC234210118279D85CD388F3D35FBBE78D9C59AA6186D10819A2A1959)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/9BPKs3-tQ4SBcsik-y6_MQ/zh-cn_image_0000002793022562.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=2208EEF711939C0946C46361B0A2815CDE8D6B3FA1F9A4F0653B19FBAC609F17 "单击放大")，勾选**Show Tree Statistics**，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/HqmfPAc3T6eEqLCOXodxlA/zh-cn_image_0000002821822521.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=22EE1103B62CDB3A8901AE80C744FE3CDF4D7987C5984F225CFAADC6D6C95174)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/nUQ2VstKRlezBrpDaEdYNg/zh-cn_image_0000002821822517.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E5125FF5BF09CEC67B9A2EF6A222C82DA696709B9C1CF92ADEF5D35456776E6 "单击放大")，勾选**Show Hidden Components**，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/ZE7SSDmRRuSaGw0GRt_Lyg/zh-cn_image_0000002821822481.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD4DDE3F85AB9D3DADF3A795EDED942EAFE85991E30D38A44A42386860C9A8C4)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/0iez-6C6TL-5H3jNjzUgAg/zh-cn_image_0000002792862566.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA2C36F1E86F25467CEDDE08E6A7704712CC025BC789FC5398AFD02A9D172335 "单击放大")，勾选**Show Custom Components**，可过滤自定义组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/KhAQwTOiQe2KkbXuA7bJUg/zh-cn_image_0000002793022560.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD7CAD5A16C98BD8201FFD5DB306080614C5B6B485E0752D168C05623D471E97)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/2yWxSNciSSefQQ7A9rg79A/zh-cn_image_0000002821742525.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=3505EB70E625293B871BE3347E68E43D999647A52BCD0231EC739E691EB7AA20 "单击放大")，勾选**Show System Components**，可过滤系统组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/P3heEb2pS5KQ753k71bD3g/zh-cn_image_0000002821822497.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=A07A9D945A3E54A7D80782EC8CC1333931E03ECEED6DAB443C7FB60CA1B6B970)

## 导入/导出UI界面快照

ArkUI Inspector支持导出及导入应用UI界面快照，脱离设备查看应用UI界面显示效果。

* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/kz6JsKXBTLO_r20szb31Nw/zh-cn_image_0000002793022534.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=050AA218BAF1F1C1AA5CCBB4CCF018829B7410F8BC4C23E7F0B57F633A5E5323)可以导入本地的应用UI界面快照。导入成功后将在DevEco Studio中打开该快照。
* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/0Ez7A59pTAGvQOQHbl8kRg/zh-cn_image_0000002792862630.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D64C6FB09E65F0C5C1B6CEA078C8453D9A6813FD39F824BBA3B1363F1AA8593)可以将应用UI界面快照导出到本地。导出成功后将默认在DevEco Studio中打开该快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/LN5tlhG5SKKRIsTYp-ePhw/zh-cn_image_0000002793022594.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=A124490D5110D3476689579009D19E7F65442780A8BAFF516BE9C1A85258770B)

## UI组件源码跳转

1. 单击**Run > Edit Configurations**，勾选“**Enable DebugLine**”，点击**OK**保存后，重新运行工程，表示开启源码跳转功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/OlHxGbxKSV2LknEyKS6kTg/zh-cn_image_0000002821822531.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2A6ACCF579EE7FAC82D20E6CB29215E29A88178D0EF0C1BDE719431A689D1D8)
2. 在ArkUI Inspector中，选中要进行源码跳转的UI组件，点击右侧的源码跳转，即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/zdHc2E2ASwaLMj-944frOA/zh-cn_image_0000002792862606.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E9709A6677B84D19A2711C92E58F0881EDF0D757BDC4FE6CB17EEA82EA64FCD)

## 显示布局边框

在UI显示设置上，勾选“**Show Component Border**”，可显示当前页面所有组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/uWtnmhq-QBi2r-dS4ZX2lA/zh-cn_image_0000002821742507.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=43CD011D693A763145371C5BEC25E8102B193EA780ACB34DDDD17D8B8CCFE658)

## 查看UI组件的状态变量

点击自定义组件，可以查看自定义组件的状态变量，以及状态变量影响的下一层组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/6-cGDITrSeq28E_3zD5ybg/zh-cn_image_0000002792862590.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F7E2D81975F051FCC84573D372E1890141F37B38ECBDB77415CF6C64EC843DC)

## 查看窗口交互事件

从DevEco Studio 6.1.0 Beta1版本开始，支持查看[窗口交互事件](arkts-interaction-capability-overview.md)，包括触屏、鼠标、按键、滚轮、窗口焦点变化事件，帮助开发者定位窗口发生失焦、获焦、重绘等问题。

选择**WindowEvents**页签，点击Start按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/aUQAGf5wR16yWyK9pTiG0g/zh-cn_image_0000002793022550.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=53F41F90E8A7D94426830A95D245971018D06C9B01097DD56BCEB294B0F22E4B)，开始上报事件消息，包括事件时间戳、窗口ID、事件类型、坐标等，支持按事件类型过滤。点击Stop按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/ATP8kGSSS_qw5U7fS06rhQ/zh-cn_image_0000002821742521.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=C679448D44645C304A80A15272B83D2417486B967E9068EBD1D85E224DCE568F)，即可停止上报事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/70qaHGeBTEqAsF_FLzcabw/zh-cn_image_0000002821742511.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=B31D83BE04D89A706FEF37EA4FEA8F9CC158F3FECC4931C1CC6BC975C4B8A597)

## 3D展开应用

ArkUI Inspector支持将应用按照组件粒度进行3D展开，即UI界面能够在Z轴展开，方便查看组件之间的嵌套、遮挡关系。

该功能从DevEco Studio 6.0.0 Beta1版本开始支持，同时设备系统版本需要升级到API 20。

### 使用场景

* 点击图层可以精准选中和查看被遮挡的组件，可用于定位组件是否被遮挡等问题。
* 3D视图展示的图层均是组件树上参与渲染的组件，可帮助开发者判断组件是否需要进行渲染，例如过长的列表、不可见区域是否需要渲染，帮助开发者优化渲染性能。
* 对于页面复杂、小组件较多的场景，在组件树或者2D视图中难以选中，通过3D视图增加图层之间的距离，能够有效地突出小组件，使其更易于选中。

### 进入3D视图

点击3D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/ENvmvAyYRWq1vxmCwne77Q/zh-cn_image_0000002792862612.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=253CAB499867B8F6EA21712DEB14296747577500B6AB04CAD9343D5803D55F83)，进入3D视图。首次进入3D视图会加载3D数据，请等待数据加载完成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/fKnwz9vrRiKUgaanpaVOYw/zh-cn_image_0000002793022546.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF1F1B0CF3121169F34AE1A24A34820D96537190ACEF49A718D7683190EC5CD8)

### 基础操作

* 旋转视图：按住鼠标左键移动。
* 平移视图：按住鼠标右键移动。
* 放大/缩小视图：滚动鼠标滚轮。

### 隐藏前方图层

选中图层后，图层会显示蓝色边框，点击Hide Views in Front按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/p5-USMQYTqyw1pEP8xqXYQ/zh-cn_image_0000002793022538.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BB2E4F8EBC201A479E4809C0EFC0C0A452D83AC3F21F1E6898F33FDC0A3099A)，能够隐藏当前选中图层前方（朝向用户）的所有图层，避免不必要图层的干扰。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/gK4BBrOUQf6ty5dugmLFmA/zh-cn_image_0000002792862598.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=41833EFBE3ED0ED379CBF952B5AEFC50D1635F043347487372AA46B4FF7CC550)

### 隐藏后方图层

和隐藏前方图层类似，选中图层后，点击Hide Views Behind按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/LgVEQ-B0TP2uJwsc35_0vQ/zh-cn_image_0000002792862614.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDABE20A02FCF4D547CA2D98F7DF0A3DB9CF73DAC31F66003174D38880A38AB1)，能够隐藏当前选中图层后方的所有图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/C2ohz2ioTxa9L9nrlw8Hgw/zh-cn_image_0000002821822499.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=66CE7BC7552B973BF971452CC3FAA8257C413A5207A8EA198B5A449854090D26)

### 恢复隐藏图层

点击Restore Hidden Views按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/CwSN_bpkS9ekVigU_zc02A/zh-cn_image_0000002821742543.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2901B849FDC8655CFD63FAF88FD879BCFCFE93B799D7D5F7B5A83D6AD224487)，能够恢复所有隐藏的前方图层和后方图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/N2NMw8HBS5qWV0ti8noH0w/zh-cn_image_0000002821822485.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7982AF49FC966B0656EDC14AB7C533144B5F5AED1863B889F544B8B4965A28D)

### 切换图层排列顺序

图层有两种排列顺序，id顺序和层级顺序。

* id顺序：默认顺序，即渲染的顺序，也是组件真实显示的顺序，图层的遮挡关系和实际应用一致，每个图层显示在一个Z轴平面上，但如果图层数量较多，会导致Z轴过长，操作不方便。
* 层级顺序：组件树上同一层级的组件，在3D视图中会显示在相同Z轴平面上，能够有效减少3D视图下Z轴长度。

切换方式：点击Switch to Layer Order/Switch to Id Order按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/2KPV4xkiSIWdUw4gGs-bPA/zh-cn_image_0000002821742539.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=A017CE7E2722EA86C7F6566D7A064A819123A0F808E52E97D61AF756CE5E6899)，可以将图层的排列顺序分别切换至层级顺序/id顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/wBatYnlgQiiVNEpViFV9vw/zh-cn_image_0000002792862584.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=C64731B9BEFE7E6225487F6C56F6D3E74EA84637AAE5038DFB8F2D062ADE2453)

### 调节图层间距

鼠标悬浮在Adjust the Gap of Layers按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/Pg0bYVH7RjezQJo6Nvwf7g/zh-cn_image_0000002793022576.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=D099667A3E564CC4B62A59ED4508CD02F53078115EDC0CF11EEFBA1549CB2625)上，出现一个拖动条，拖动后可调节图层间的距离，范围是0~100px。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/5Ozdo_zjQ6WDh0YloFrfaA/zh-cn_image_0000002793022544.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4B554BBB980A3DB6E9A32A1812A3089C0147031902593564358E01CC8E727C6)

### 显示/隐藏图层边框

DevEco Studio默认给图层加了边框，此边框并非应用自身边框，便于查看透明图层。点击Hide Border按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/rc-fFJMmTuKP5JMhAtIw2g/zh-cn_image_0000002792862628.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=11916FEFFF138E79EAE38831DEC5586C6155CA13663A7FEE42020E9895C0DC1D)或Show Border![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/cYDIhfy5T2aAGVElvChSsg/zh-cn_image_0000002821822509.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6DB97BAAE606AF68E5B826F92C6B796B9913D49977FB947AA870F929C633688)可以隐藏或显示图层边框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/NT1Q0nwRTOywVlBAZfVEuw/zh-cn_image_0000002793022582.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=A23C695DEB52CD7D4A75DBFEEB5BC1EC2C5B69FA3DAD402FD71EA9E511E24411)

### 放大/缩小视图

点击Zoom In按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/jWZyTY3pQSqXlbal4vPmsA/zh-cn_image_0000002821742531.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=B837048B787A70C34BE6684BC81A62F7993CFE860552D2B0FAB2F2D2BB11AF66)或Zoom Out按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/Po9lVGwCSr2ZzEs8DSNSNg/zh-cn_image_0000002821822501.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3060E85556BF8F952DB704E9FABEA00CAC13C6A5B01FA55E0C63F5480D81B3E)，能够放大或缩小3D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/VXjwmR1GSNa2i2hbOfxM2w/zh-cn_image_0000002821742537.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=7816A9E4D9ACDD4672FBA22ECDD59340503B2BD5E96E73233F44E2E8A7DB977B)

### 自适应窗口

点击Zoom to Fit Screen按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/lgBYbidxTUGMywPv75PdSw/zh-cn_image_0000002821742493.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C2CF239C90BE315E20ED6EC78791DAF1BD94B812F0F7968DCE06A0A51EEB39A)，能够自动根据窗口大小，调整3D图层的缩放比例，并使3D视图回到区域中间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/UHLWQxlhTzeLQu_4ldqE5g/zh-cn_image_0000002792862618.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=0520B4871612FECC0427EBDE4F80A18667F873BE9E57D8A48CF2B94660A8605A)

### 切换正面/侧面视图

DevEco Studio默认展示侧面视图，经过复杂的旋转后，可点击Switch to Front View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/oF_CcNTXS9irvBl57V4GFg/zh-cn_image_0000002792862622.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4C0661C3BFC3CACDCCD6E5F04F15F94D395224D3E2EAB9BF3585BF5C0114593)或Switch to Side View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/7EF7ZDvVQ3CHJmsOOUHrjQ/zh-cn_image_0000002793022598.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=A602286486F403A8A961D5297038AF9B0A44126A7F5D6DBAAD20EA6B97DC3845)，将3D视图自动调整到预设的正面或侧面视角。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/yDJ7wX7dSyqp1RXlT8wF1A/zh-cn_image_0000002821822483.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=37608EBDCFB1F38484788C5A22669809E03EE414E5ACA5F545F6D92E619D2D3B)

### 返回2D视图

点击2D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/agrGuF_SRg-InLJt2XwR9A/zh-cn_image_0000002793022556.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=68992169A3D65A2F5C61276F3212C52415B3D2E2CB341C078C362E2FEB59F190)，可切换至2D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/dFi511OdRPar53dnA_ochg/zh-cn_image_0000002821742527.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFBE48223F89040DE94C4AAD092B6D5C66183B5A407720FED32EBD3980B74677)
