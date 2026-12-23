---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-inspector
title: 布局分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 布局分析
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:44+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:2bcfaf79024df2e3657e5567240000a712fc27db150fc12b671062abe4a07e8e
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/8u3CuKA4QZu-9pGqCREnNA/zh-cn_image_0000002810431604.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=B330309ED2D9B38A787668DC0FBF8FB2C7672BC1B94FF0D4D4C8035A2F500FCB)
2. 点击RUN![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/l6UHM1dcTRizzBitvrs6lQ/zh-cn_image_0000002838591483.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=F34AFCEA31BE85C2BB0D4C604FCDA656D58EA889BB278D4931AD902492DBB18D)或者DEBUG![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/EpqBwQxNTMOWRlfoFNi59Q/zh-cn_image_0000002838711529.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DDBDEC1D0D17A494FEACB0B3F481331EB4117FE7B9C946F3ED4677B7DA24C16)按钮，将应用推送安装到设备上，在设备的应用列表中选择当前显示在前台的UI进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/hgsmRmC8QRmqB9U9BdHTwA/zh-cn_image_0000002838591491.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=06E4ABBAB56463C651F22D7E8C606E08E6C1267240D06F58711EC6F7DD9500B4)
3. ArkUI Inspector左侧为当前的组件树结构，中间栏显示当前设备的UI界面，右侧在选中组件的情况下为当前组件的属性信息。可以在左侧组件树上或在中间UI界面点击选择组件。当设备上UI发生变化时，可点击中间栏右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/mYvYf6kwSeqDk7GAY-2O4Q/zh-cn_image_0000002810591606.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E8597D51E663DBBEF595D42402BD926F9353548A0E3ECE052DBCF5B66393D55)按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/PzlToD8GRrqerkmOMD2Khg/zh-cn_image_0000002810431596.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AED4892A1581B842B502CCFF2C34F15C1961C0DF5749CC90CDED995341E66DD)
4. 在设备框，点击设备列表的最后一项**Stop inspector**，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/ETHjesZCQY6LnVu85X00Rw/zh-cn_image_0000002838711497.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=B79084E1A61A87BEC06A918A3A489696C32C63096F7F01DBE3D17F20892832A9)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/rWL3e7I1RYeIZqypeTkRMw/zh-cn_image_0000002838711533.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=F62705CC1786875194B5B0CB0AA31AFAC42C85ADEE7E7DC292C7E2F6E38A80CB "单击放大")，勾选**Show Tree Statistics**，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/uBvVNoACRuCWsy3Mxdgy9g/zh-cn_image_0000002810431568.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=4448E784E47EC1E4EFE0F85C91774EAC05B8AF2425F9AA1D82B4F8D4CF424318)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/UiKz0soETXSSlKEuJQ0_jw/zh-cn_image_0000002810591568.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=23EED3DDB820436F35B693A9294B356F41E941C76B9C75BEE6A95CCE3F6A7976 "单击放大")，勾选**Show Hidden Components**，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/7Koyr8C-Tqe6JI50fPI0OQ/zh-cn_image_0000002838591469.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=B07D2070701667B1BA0280D366B814599257CA4F84ACACEF31EDBC69990E8DA2)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/ADBO6t9MTy6Y3fANz0sUVw/zh-cn_image_0000002810431582.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B6BF9536A835264C24497088903ED1726093C6C449D38D610C2B4FBA1FE70E6 "单击放大")，勾选**Show Custom Components**，可过滤自定义组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/i1n-ukyqThuALXQKmved6Q/zh-cn_image_0000002810591610.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=49E99B0055A8A545AE3368674273593A7F352BE5A132206F8123EAF6F353D37B)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/KEaHy_YZTnaGrD7dKzTwjA/zh-cn_image_0000002810431588.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=5612FE6B8DD05AAFD93407925A3A4D47F686A3E1BB48DA2F46D44D3A2F59CDBB "单击放大")，勾选**Show System Components**，可过滤系统组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/1_NfiqtIRTKOESVpF4U7yQ/zh-cn_image_0000002838591529.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6ECE4235872904354F33937D29A23936B78A0F18A08F728F07CC95874D9D7B0)

## 导入/导出UI界面快照

ArkUI Inspector支持导出及导入应用UI界面快照，脱离设备查看应用UI界面显示效果。

* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/RkkHERO7TfWyaojyLz9L8w/zh-cn_image_0000002810591588.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=878AE44E5A3A33C96A653208628873B620F667106168F114798271F92DA75B18)可以导入本地的应用UI界面快照。导入成功后将在DevEco Studio中打开该快照。
* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/keJyHBQKT-a01uPMmszr3g/zh-cn_image_0000002838711519.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=19A0D951A202761BF7A4A7FF1849E1503585BED2FFC3EF840DDC274EB6D8AFBC)可以将应用UI界面快照导出到本地。导出成功后将默认在DevEco Studio中打开该快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/uvBJ5s9OTGGuhv8N5TGzkA/zh-cn_image_0000002838591475.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=2236C7EFF2DED548AD6A4432558E1D2A4CB9913A83108D8AD4E323031D30FF9B)

## UI组件源码跳转

1. 单击**Run > Edit Configurations**，勾选“**Enable DebugLine**”，点击**OK**保存后，重新运行工程，表示开启源码跳转功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/V_RD652rRPGlMJCw3HznTA/zh-cn_image_0000002838711535.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E612EBCD32EBF3EA57E95BE0B180E5A37A878C98F7F769DF98A98605FD893C1)
2. 在ArkUI Inspector中，选中要进行源码跳转的UI组件，点击右侧的源码跳转，即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/q_FQJutnRYGUuFP9hGcIDQ/zh-cn_image_0000002810431578.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B08BFDA0EFB83108D0F7CEB9DBBE841DCB0FA812C9D6066D5B320EA306E5861)

## 显示布局边框

在UI显示设置上，勾选“**Show Component Border**”，可显示当前页面所有组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/qt2-nBDTRi22Xmg6S0mGXQ/zh-cn_image_0000002838711543.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=F15676F3870C6B90CA95A67E1324B2AA52CBA5B74DDA4EEF6026FA1C33FDC469)

## 查看UI组件的状态变量

点击自定义组件，可以查看自定义组件的状态变量，以及状态变量影响的下一层组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/16WUJdwsTq6k0A59L-xKyQ/zh-cn_image_0000002838591515.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CCA04B029B759465EEBA8629D979106BD2E33F4E228541E30D8C81C71B293B5)

## 查看窗口交互事件

从DevEco Studio 6.1.0 Beta1版本开始，支持查看[窗口交互事件](arkts-interaction-capability-overview.md)，包括触屏、鼠标、按键、滚轮、窗口焦点变化事件，帮助开发者定位窗口发生失焦、获焦、重绘等问题。

选择**WindowEvents**页签，点击Start按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/cHRrlzQVR9y0lbm0Z9Nmwg/zh-cn_image_0000002838711487.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F285D9AD2B9CE869517342585895B3D2BA3244F94AE87EF1690D12FC18B0463)，开始上报事件消息，包括事件时间戳、窗口ID、事件类型、坐标等，支持按事件类型过滤。点击Stop按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/E1wkcaWeROCm1-d0HzaUYw/zh-cn_image_0000002838711491.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=111FD862E8206F4231D454AC4D15B2859D8B8B24A11EA231F85C5BD3F24040F8)，即可停止上报事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/ybJI2b_8S3KNKoOjgs4wUQ/zh-cn_image_0000002810591604.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=5591DCF804AC19EE12849626334E0625D7B6A3645CAF538FECD3E26F532D3F32)

## 3D展开应用

ArkUI Inspector支持将应用按照组件粒度进行3D展开，即UI界面能够在Z轴展开，方便查看组件之间的嵌套、遮挡关系。

该功能从DevEco Studio 6.0.0 Beta1版本开始支持，同时设备系统版本需要升级到API 20。

### 使用场景

* 点击图层可以精准选中和查看被遮挡的组件，可用于定位组件是否被遮挡等问题。
* 3D视图展示的图层均是组件树上参与渲染的组件，可帮助开发者判断组件是否需要进行渲染，例如过长的列表、不可见区域是否需要渲染，帮助开发者优化渲染性能。
* 对于页面复杂、小组件较多的场景，在组件树或者2D视图中难以选中，通过3D视图增加图层之间的距离，能够有效地突出小组件，使其更易于选中。

### 进入3D视图

点击3D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/hJfOvRfBTnmqCxk3hw89-w/zh-cn_image_0000002838711495.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=628F18AE6284DB751F6F3845053D9CCE722D0D0D32FD938A2029697D570DB25F)，进入3D视图。首次进入3D视图会加载3D数据，请等待数据加载完成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/u-ObMCRpTdS3lmGV6XU5KQ/zh-cn_image_0000002838711499.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C850AAB7EA60A82DE815BE334DA23B447B9825DDB3921C566AECEC11FE95841)

### 基础操作

* 旋转视图：按住鼠标左键移动。
* 平移视图：按住鼠标右键移动。
* 放大/缩小视图：滚动鼠标滚轮。

### 隐藏前方图层

选中图层后，图层会显示蓝色边框，点击Hide Views in Front按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/PEGjkP9aREGbzNyUbW5sjw/zh-cn_image_0000002838591503.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BE87CE354C830C938A9A0AC69BED9ECD378EE95D4BBD69C19C725B81C1E5D43)，能够隐藏当前选中图层前方（朝向用户）的所有图层，避免不必要图层的干扰。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/cIdEynzqR3qRB9347qsgww/zh-cn_image_0000002838591507.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C65FB6E31988B6B37EDE4EF9F92B50405F5E904E29290CAC03D3AA91A81E85F)

### 隐藏后方图层

和隐藏前方图层类似，选中图层后，点击Hide Views Behind按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/x8E9av5fRHyLfluedKNShg/zh-cn_image_0000002810591566.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=05F562EF2FCD9D5C85F2BE7DAC6685109778009781E3FCB94D78C6AF6E30FA71)，能够隐藏当前选中图层后方的所有图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/HI7pY9OrQMSeQWDM52C3eg/zh-cn_image_0000002838591525.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E65DFECD9719A508456A56E4C954D6C4BC0C34DD7141BA72F674FDCACEFE102)

### 恢复隐藏图层

点击Restore Hidden Views按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/DCU3eJZJSyW7gtfAdOtVUg/zh-cn_image_0000002810591594.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D08D036DD0C2208230280ED467C871FB5393D9C95FF91B8A9808E4D0A90CA4C)，能够恢复所有隐藏的前方图层和后方图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/TCgNucFeRCG73eHmrUbSvg/zh-cn_image_0000002810431564.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=10926D8D4B49BE57235896BE87BD4F697AC531033A06F45A964A39A7C3B6C04F)

### 切换图层排列顺序

图层有两种排列顺序，id顺序和层级顺序。

* id顺序：默认顺序，即渲染的顺序，也是组件真实显示的顺序，图层的遮挡关系和实际应用一致，每个图层显示在一个Z轴平面上，但如果图层数量较多，会导致Z轴过长，操作不方便。
* 层级顺序：组件树上同一层级的组件，在3D视图中会显示在相同Z轴平面上，能够有效减少3D视图下Z轴长度。

切换方式：点击Switch to Layer Order/Switch to Id Order按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/GNFOrm3xQtCzCVSY0XzKAg/zh-cn_image_0000002838711527.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C28B70B8DD3622E68B2AAF1EA9F892047A6A7F9B2C76B1833E54AF69DD54B10)，可以将图层的排列顺序分别切换至层级顺序/id顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/oIUcOoSdSqea_hyN060doQ/zh-cn_image_0000002810591600.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=A466A6E29B864C82F5217A8FC2F97481C30827616D8D9359B2AE8E3D509559BE)

### 调节图层间距

鼠标悬浮在Adjust the Gap of Layers按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/RLlV5eK9RwmODH481VR40g/zh-cn_image_0000002810431592.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BB14BA3A8207180C6DA570FE928D78A64E110C60E7D1A83139F76B1DC9B96C2)上，出现一个拖动条，拖动后可调节图层间的距离，范围是0~100px。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/DHNCua0RR9OZB61jA4jpCA/zh-cn_image_0000002810591570.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDBDC92CB0FFE0CE579182BA3C1A05DFC0EE873707E547DA6954A618A393A922)

### 显示/隐藏图层边框

DevEco Studio默认给图层加了边框，此边框并非应用自身边框，便于查看透明图层。点击Hide Border按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/rRSCpROiQyqYLA-zKFzJPg/zh-cn_image_0000002810431612.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=716B65203F2B3526DAEA35BBACE72EE32FAAD731BA70F685AD704E33112C8607)或Show Border![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/msZt7WqPTumVZOR4qSvmBw/zh-cn_image_0000002810431584.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=5992DA2F448D8CF1F03F726F006E5607297F5B21A637101B177A24C6287EF1F8)可以隐藏或显示图层边框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/_qsxXZ9kTymBQizYkEPmSQ/zh-cn_image_0000002838591493.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=37CE24BE381C38316D5A29539799424C6CF85523BEA9F218461FAF1E89264BDC)

### 放大/缩小视图

点击Zoom In按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/5qLSGseEQx2QiAhWhw4ClQ/zh-cn_image_0000002810431576.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5F6E367AFD0311C7F9ACDF6AC48F855914F021E4C6EEEE1F056FF80F8853708)或Zoom Out按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/A2JJsduzTpS8jly19CoOBQ/zh-cn_image_0000002838711523.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AFC8AD76F92692D6A56D53B28099BAB25E4253C96F6897CC8D51C29E0F58598)，能够放大或缩小3D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/MI9nTELnRXiZy1qnrU_YyQ/zh-cn_image_0000002810591596.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0A2B8AA08CCB42DD3269FF719B34F1697CFB2347D450BE7B6E46595FFD26D93)

### 自适应窗口

点击Zoom to Fit Screen按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/4FVmYX9hRHq0eVEoW0lHTg/zh-cn_image_0000002838591497.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=246369B2B951F820DCE44C8D81CDE3DBCB0BD6ED57734D151E86965089BD193B)，能够自动根据窗口大小，调整3D图层的缩放比例，并使3D视图回到区域中间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/_kHSchplRdy9zEglsPVFdw/zh-cn_image_0000002810591614.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=3549F9EEA4F48226D091289D49CBB725E74795B71BBE159C1FDAC8939D444E0B)

### 切换正面/侧面视图

DevEco Studio默认展示侧面视图，经过复杂的旋转后，可点击Switch to Front View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/11-9-vx6Rf29OrcH4hNWwg/zh-cn_image_0000002838711541.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C03E35B732F063D80512B12E4A453E9C0B97AB2298E9FC5AC8F962532787D87)或Switch to Side View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/nUNIBRA0RsSqVskUS0jFsw/zh-cn_image_0000002810431556.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=9558BC60599DDCA8A5FF72D5B49B32BEF38B2CDE6151CC7FC3BD5D42D6FA717F)，将3D视图自动调整到预设的正面或侧面视角。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/zzENouooTj2fB5QvjmIgEw/zh-cn_image_0000002810591562.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B1C73D547430378A2D44EF5C62A5AA880CF1D234EFF2B6CBE2F6DCBE6FFCA9C)

### 返回2D视图

点击2D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/BC31bOaGTN2xtvNPYi06uw/zh-cn_image_0000002838711483.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=B770558D2E5EFF00A3CE2594237F7D562B3E31A7B137D553B49471007579441A)，可切换至2D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/pXXU-gR9QKKNyu3Mlv9G7w/zh-cn_image_0000002838591501.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB477488672F03834C478E63B7EE5E4D9908D99AC8AE2391565367024CAAA899)
