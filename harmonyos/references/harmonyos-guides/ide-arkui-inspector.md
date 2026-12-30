---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-inspector
title: 布局分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 布局分析
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:37+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:e54b1cb664003540f43a09af5c3f6d343d0675d84a24db0fb5181501be2f16bf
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/aALe58A6QOOBPtYbhdi7qQ/zh-cn_image_0000002821822491.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=FED0795C70FCF4EE09983F6018102F0556258E09F0855559A646ECC0F6BC9DA4)
2. 点击RUN![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/o7KFFCfyRRKS9Yrilc_Rbw/zh-cn_image_0000002821822525.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E91D8F419B38072BD38313E72A93BAE0FCC74B41723D9B756A1538A43135EE2)或者DEBUG![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/cUbQes0BTOeti1aUaWXltg/zh-cn_image_0000002793022600.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=45ABA51EE14D8F5EF73DAA3BB7D9EFB7AC571FDFC169DFB5FB88972197E5CC44)按钮，将应用推送安装到设备上，在设备的应用列表中选择当前显示在前台的UI进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/HglwX1LOTxOAx_ar3Lu7DQ/zh-cn_image_0000002821822477.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=40D1B6C6FE62D23904D59C93CDDFB5A421347E250CCD4540A9FFA83ABDAFEDFF)
3. ArkUI Inspector左侧为当前的组件树结构，中间栏显示当前设备的UI界面，右侧在选中组件的情况下为当前组件的属性信息。可以在左侧组件树上或在中间UI界面点击选择组件。当设备上UI发生变化时，可点击中间栏右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/aW8zQAY4TBWLuOLflMYr8A/zh-cn_image_0000002792862626.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB266E3D13B4F8194D6925F952BBE51D83668D0D6DFFA6CAAB262440177B7222)按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/gVAKBQhmSkWCARBL1RGPuQ/zh-cn_image_0000002821742501.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED0467DDBE01E0F395E06BF3B025F3F952BF9B01050071ED29B2F63FD1F9CBE2)
4. 在设备框，点击设备列表的最后一项**Stop inspector**，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/igbttOhiQIy8i38j_QPTtg/zh-cn_image_0000002821742513.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=139745F1598604E689A89F158A3AE72BA5E6AEF2A27BC566014680302BD64260)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/dK6rrXjPSmGG8Y9k3F9OFA/zh-cn_image_0000002793022562.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EED5FB76FA60C7BEA48C12A443FBA04DDD46734A73A4D7F188C543FEDC091E5 "单击放大")，勾选**Show Tree Statistics**，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/YVShBRDYQ7CXk_v2Kh3wYQ/zh-cn_image_0000002821822521.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=90588264168B03AF62695B53093B908220247E801B3D287FB646332374EBA891)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/LzsQDI29RJmrG588gsMp7Q/zh-cn_image_0000002821822517.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=17CF8128B6EFA80C3E42E7F10E9C452F01B603640B53ED4E26AEF4129B7C743C "单击放大")，勾选**Show Hidden Components**，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/ZmURy4OFRhWy_x4yC8cuPA/zh-cn_image_0000002821822481.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D4D80D155015863D7C9BB7487843716D3DB894AF69D5B090B7DCD448457448B)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/n4uMnElIR1Wqe5GIvDiuMw/zh-cn_image_0000002792862566.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AE3029DB78BA5B5C1A83F40275357015851A6F6F3517C9E35B7A5DD57E5C6D5 "单击放大")，勾选**Show Custom Components**，可过滤自定义组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/ES9bjAsGTriOfwwn4ES2Tw/zh-cn_image_0000002793022560.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2B596CAF0307EC799F0A211530DEC51A00DDF190FDC0487C08783DACE6D881D)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/1FfpS-ZJRuqpMrhb46XtWA/zh-cn_image_0000002821742525.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=F87F9B74556A2CDFFD4DF43B283D45CE075FA62E74AD41D6785815D8357988D0 "单击放大")，勾选**Show System Components**，可过滤系统组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/jTgoDihjQ1arVzYOHH5Qtg/zh-cn_image_0000002821822497.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=66597544A4F94B31A1F26C92ADEBD1E7DD919D124938D328D229F36612C54669)

## 导入/导出UI界面快照

ArkUI Inspector支持导出及导入应用UI界面快照，脱离设备查看应用UI界面显示效果。

* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/ANuhxgF_RfyPtjulg8Y-8Q/zh-cn_image_0000002793022534.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=08A64EEAC7B2F2A02B3650F9A09E36AD105C6292DAABFF3B83EDA72D020B9B30)可以导入本地的应用UI界面快照。导入成功后将在DevEco Studio中打开该快照。
* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/yhetyLn2Q--PmauVP0BAfQ/zh-cn_image_0000002792862630.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AC3F5FB433178F8D05D6BB5EC17DD115026FED27991E7C6B1E962F87D3DF091)可以将应用UI界面快照导出到本地。导出成功后将默认在DevEco Studio中打开该快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/ULGYsFe1TJ6LZLF1o0zBNA/zh-cn_image_0000002793022594.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=E941E896FCA92AC507320EB029B81D6257C3B0F76E2040B89F5B7CDA801798C6)

## UI组件源码跳转

1. 单击**Run > Edit Configurations**，勾选“**Enable DebugLine**”，点击**OK**保存后，重新运行工程，表示开启源码跳转功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/UrK3ctMHRXeQFxooJcMhTg/zh-cn_image_0000002821822531.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F60FEBE9C89513ADC3F60A894C303D04FB0F52EC95876597359A0977849BEAD)
2. 在ArkUI Inspector中，选中要进行源码跳转的UI组件，点击右侧的源码跳转，即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/oRzqO7PGSz2yuEqvErprjQ/zh-cn_image_0000002792862606.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8152F80638B77F0EC8EBD5BC73068F704CB6123177B95EA039639F10A6ACDB3)

## 显示布局边框

在UI显示设置上，勾选“**Show Component Border**”，可显示当前页面所有组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/cFJCoJTfRECu3aq8hqpnpw/zh-cn_image_0000002821742507.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FB97381AD0DFFA3A73035AA1D387EFF2143320D899AD75FFE198B7D344666C2)

## 查看UI组件的状态变量

点击自定义组件，可以查看自定义组件的状态变量，以及状态变量影响的下一层组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/S1m527eNRXioPnfQnQODDw/zh-cn_image_0000002792862590.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=640A48131D9197F71971F726B982DBA0A57FD8AAD51517B8F70C93BA68742C6A)

## 查看窗口交互事件

从DevEco Studio 6.1.0 Beta1版本开始，支持查看[窗口交互事件](arkts-interaction-capability-overview.md)，包括触屏、鼠标、按键、滚轮、窗口焦点变化事件，帮助开发者定位窗口发生失焦、获焦、重绘等问题。

选择**WindowEvents**页签，点击Start按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/xHI-mwAHTuOMQNESSwN2qg/zh-cn_image_0000002793022550.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EBCDD2D54B4776F4B29C5F4FB94A1932739B73A4F50B6200181209C1594B88F)，开始上报事件消息，包括事件时间戳、窗口ID、事件类型、坐标等，支持按事件类型过滤。点击Stop按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/IoESnCoZRQS56h9g6lSXKQ/zh-cn_image_0000002821742521.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C2EDFC7F4B1AB285B184D180E4F68E149B4F5D271214A2DA2E9B754847BC97C)，即可停止上报事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/xYFXKKMBRLGOm_fhOkn-Gg/zh-cn_image_0000002821742511.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=0422905A7E136D9A56E0F983EE1FE2CFBB5AFC2A4ACDD0A3DD8E91CA55026154)

## 3D展开应用

ArkUI Inspector支持将应用按照组件粒度进行3D展开，即UI界面能够在Z轴展开，方便查看组件之间的嵌套、遮挡关系。

该功能从DevEco Studio 6.0.0 Beta1版本开始支持，同时设备系统版本需要升级到API 20。

### 使用场景

* 点击图层可以精准选中和查看被遮挡的组件，可用于定位组件是否被遮挡等问题。
* 3D视图展示的图层均是组件树上参与渲染的组件，可帮助开发者判断组件是否需要进行渲染，例如过长的列表、不可见区域是否需要渲染，帮助开发者优化渲染性能。
* 对于页面复杂、小组件较多的场景，在组件树或者2D视图中难以选中，通过3D视图增加图层之间的距离，能够有效地突出小组件，使其更易于选中。

### 进入3D视图

点击3D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/n3K9c9YcQnyxbfepy1BWfA/zh-cn_image_0000002792862612.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAC087A7DBE72D8418BDBF34AF4D0EC46F57429C2C8FC441CE2059B2B2600451)，进入3D视图。首次进入3D视图会加载3D数据，请等待数据加载完成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/kVvx1kpPTIeFMDYweJOMPQ/zh-cn_image_0000002793022546.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DAB55D0335D307CA77069AA9F9AEB90BD558FB9D918EA8F5020CA19D4741CE7)

### 基础操作

* 旋转视图：按住鼠标左键移动。
* 平移视图：按住鼠标右键移动。
* 放大/缩小视图：滚动鼠标滚轮。

### 隐藏前方图层

选中图层后，图层会显示蓝色边框，点击Hide Views in Front按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/Gk3ktKTlTTyM0NSyeOSXcg/zh-cn_image_0000002793022538.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=066F7968D690F35D51BD635328F6FDB0AD6546F44A1C76021F87D3E2D2B9B822)，能够隐藏当前选中图层前方（朝向用户）的所有图层，避免不必要图层的干扰。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/dCVhGfzyQ_WTMYsCXvD45g/zh-cn_image_0000002792862598.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=B04E1F4C16614235A06C8CD3701C48FA501A481BE4E62AF4A8FD5291C6B21C8E)

### 隐藏后方图层

和隐藏前方图层类似，选中图层后，点击Hide Views Behind按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/KB3ZgzyNREy1kUNKimY78A/zh-cn_image_0000002792862614.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=801944EE1107ADBB33A7D1EAFC930C1AEA9BA23FD1804C8DCB0FB0D898000F83)，能够隐藏当前选中图层后方的所有图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/OXtNbZdxTUOJYmps1Jc1ZA/zh-cn_image_0000002821822499.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=B81AB519C088D923D478DD2194A0FF82E18D036881AACE185F84977C184EDD17)

### 恢复隐藏图层

点击Restore Hidden Views按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/kAb8LLH6SvC0kbiwOOUbSw/zh-cn_image_0000002821742543.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=10B32FEE32DA71BF3092F34ED980870A768BB8CFB6C72395CA9C04262707EEF1)，能够恢复所有隐藏的前方图层和后方图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/1tLhKVMVTTuGvg57QtZFrw/zh-cn_image_0000002821822485.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=79F75DE0374D2345026AB81D0D2095E56B55CFDD13C994900005A24BE968654C)

### 切换图层排列顺序

图层有两种排列顺序，id顺序和层级顺序。

* id顺序：默认顺序，即渲染的顺序，也是组件真实显示的顺序，图层的遮挡关系和实际应用一致，每个图层显示在一个Z轴平面上，但如果图层数量较多，会导致Z轴过长，操作不方便。
* 层级顺序：组件树上同一层级的组件，在3D视图中会显示在相同Z轴平面上，能够有效减少3D视图下Z轴长度。

切换方式：点击Switch to Layer Order/Switch to Id Order按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/IIXKTkKhSwmsH-7HBQSirA/zh-cn_image_0000002821742539.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E2DA60DE8CE4CDFB3CB3C0C824457DF22C2DD663018AA40FD9251E5D6458B6D)，可以将图层的排列顺序分别切换至层级顺序/id顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/EstyWaWLTg-rcYthQnTlsQ/zh-cn_image_0000002792862584.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=52A1CD44D83B07DF0D28B420EE0573DD925C663ABB1F8920B17288D00BE11B83)

### 调节图层间距

鼠标悬浮在Adjust the Gap of Layers按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/dmUXm0uaTsOuW-6aNKWr0g/zh-cn_image_0000002793022576.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=B906D9ADE60D84FC813022D760A04FBF69D669F0A9336A90593F1A03D7B6B756)上，出现一个拖动条，拖动后可调节图层间的距离，范围是0~100px。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/BQmeQVlCTaqLOX4AtRKbKQ/zh-cn_image_0000002793022544.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=E92E562FB9BF8EFA03C27D548E728D48BC76812B05ADF5F5EE9E9B733A954468)

### 显示/隐藏图层边框

DevEco Studio默认给图层加了边框，此边框并非应用自身边框，便于查看透明图层。点击Hide Border按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/VHO7MVa1S2u7uWqKNNOrXQ/zh-cn_image_0000002792862628.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C1CAB806135F69B5708E0B4D07805DB40C4904BD4A3153A840E16FF5CCB63F9)或Show Border![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/tqwp1yXgRL6vvISv28zvBA/zh-cn_image_0000002821822509.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=03CD45F4401AED62BC41F95213C022CDDD4D0FAC1F5C96454FF421FFA6F7F71E)可以隐藏或显示图层边框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/7r-H8pNbSOqA2DjucD9OCA/zh-cn_image_0000002793022582.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=A93B4A4053A32FD946F817362F1C0EDFADC969C787A4FE1E6751EC83F5C83F4C)

### 放大/缩小视图

点击Zoom In按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/FOxXCTWXReqRQmzBLbUAaw/zh-cn_image_0000002821742531.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=84D235E2C6D7B5497D61866B5F8678282466ACA6A40EDAD8016440A843E2A933)或Zoom Out按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/Wchf4AfaQ5yLvi2QkEaHFg/zh-cn_image_0000002821822501.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=14AC23B8ADD2568E6D17C6AD43F2296110B1AAF5AA832FCF05B6CDA66320C2DC)，能够放大或缩小3D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/5jb5JhR0TRyMGS7idghNYA/zh-cn_image_0000002821742537.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BEC1991F866F40DF521F4069C287F6523ED2F185BF57DC53271D841C2525B14)

### 自适应窗口

点击Zoom to Fit Screen按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/joTfTWkKT0GufuCzLzKS4Q/zh-cn_image_0000002821742493.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=1813B45AF41B093877ABD62BBD7721DF490904ADDD5441A3407B5F18F1988B21)，能够自动根据窗口大小，调整3D图层的缩放比例，并使3D视图回到区域中间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/zOha9QmKRMmpOt2vuFFgTg/zh-cn_image_0000002792862618.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5892AB3B911EF93929BA8FFC917155955BDC26DF75DD0D1051A0D6618128532)

### 切换正面/侧面视图

DevEco Studio默认展示侧面视图，经过复杂的旋转后，可点击Switch to Front View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/zRrJLekkSJiLZEqV8xg3tw/zh-cn_image_0000002792862622.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=472CC168AB1AA6310E0866226D60A84C70442A84344BDCF5ABA49AA497CC4881)或Switch to Side View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/u40Qb9mpSxmwMBRELSJ0-A/zh-cn_image_0000002793022598.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=F24F51D17FB7AB3230BFFBD1EC0EB097480D88697A91BD6941F43302DE638370)，将3D视图自动调整到预设的正面或侧面视角。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/DzMaHJtbRHSLj_5SpJc3ew/zh-cn_image_0000002821822483.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=C24D21E1703E427D00978F8E4D5B98EB441DA051F8089993FBEE67DFDF4ED01A)

### 返回2D视图

点击2D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/00dDgD_jSU6e4SaM2rcNLA/zh-cn_image_0000002793022556.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9ED925A713BA4D051AE24DDE98E7BB55F3154BDA64347C0A8EC269FB56131C0)，可切换至2D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/EvFTxALTQM6aReNCZ02ssQ/zh-cn_image_0000002821742527.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=68159A366A2EAEEC3D04CF6623A4553249ED7E2DD60C836FEDC563664C2C3B97)
