---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-inspector
title: 布局分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 布局分析
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:47+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:cf0a2116d2515d90309766bf5fbde6b07d9c91bee20a13cc0b5025cbb8850ecc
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/42IkH8TiQ46w3vAUaW6kWA/zh-cn_image_0000002821822491.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF24A787F3AFEF413A463CE7940897F33525D571AB75E88DCD7C47AA75009BC0)
2. 点击RUN![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/75zJidxFSBm2vKBhcE9tUw/zh-cn_image_0000002821822525.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=8674F6CC0F63737B201B9A54033AF1F685A913E96D873D1F626B268885D283B9)或者DEBUG![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/Mvbc4y0zScSX5GVlsKoU3g/zh-cn_image_0000002793022600.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=18AD689ED959E1C3AA6473C7804FBF97C31A42676A54359B7CF21F3B501C8F85)按钮，将应用推送安装到设备上，在设备的应用列表中选择当前显示在前台的UI进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/zae5br8SQW2vv3_9oUK9Xw/zh-cn_image_0000002821822477.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4A3CF5C225D8D9705B234C2FBA2D1834C578F58770E1620F67C948390664C64)
3. ArkUI Inspector左侧为当前的组件树结构，中间栏显示当前设备的UI界面，右侧在选中组件的情况下为当前组件的属性信息。可以在左侧组件树上或在中间UI界面点击选择组件。当设备上UI发生变化时，可点击中间栏右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/3hy5dfwMSS-jGC5fRioNEg/zh-cn_image_0000002792862626.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=72D8BF09F1C4238EFCC86EED1E38BD496AFC52565E1A78248A9736922B186449)按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/oEX0vko-QH--Iykj4_De_g/zh-cn_image_0000002821742501.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=68B30B1690AEC396EC898B145083869135A60DF5A3D1E59A038DFCD089DBAFFD)
4. 在设备框，点击设备列表的最后一项**Stop inspector**，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/UMhk6tdcRma7wOzfbcF1Lg/zh-cn_image_0000002821742513.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=5743EE4FCEA5DDB049FD9139F9CCC40F4FEECA811929CD773BE795FDC3853AD5)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/olJMWCG_RVO6vhYr2ScLdg/zh-cn_image_0000002793022562.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=7865C6FE044E0D3E7478D631535568731F5DE1EC6D241F0D08242CA0BDCE1501 "单击放大")，勾选**Show Tree Statistics**，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/TtOkjNWOSBCmT-MQdzTBeg/zh-cn_image_0000002821822521.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=2446AA0511D12D58AF0B8C88A9338DA4C30C34C0005A20F9A73BDD8EFB6B6DB5)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/Np9O7VuUR7yERTMFGfN6_Q/zh-cn_image_0000002821822517.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FC3F95420190B4DF50E79A53FF711B81259022DF72B9C1A34E575903CCA956B "单击放大")，勾选**Show Hidden Components**，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/-7-Vss_MQJ-L8xtKvx1StQ/zh-cn_image_0000002821822481.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B10301942906CB0A675F7D285FCE8146FC932C945A388E8BCD90019D9AB10A8)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/Yz3W_rOeQQicFhHMlH1Gsw/zh-cn_image_0000002792862566.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E39288BBD718DD745CB46263EE1D649E9778B1A4C70D583B1A4522AE07AC582 "单击放大")，勾选**Show Custom Components**，可过滤自定义组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/4Z2ufqCfRVijrzKSdkMsng/zh-cn_image_0000002793022560.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F5D8B940F2CC592FBA949BF2578336AE5A1BB80A05D66D6646CDD8EC8F6B86C)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/amGLIjH7QjmZm67pSti3dA/zh-cn_image_0000002821742525.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEBEC296B2BC5389D4BA805878A5FBD1C222D5DC75EF0DA4CBE0BF92EC87F84E "单击放大")，勾选**Show System Components**，可过滤系统组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/JZtqMsqLQzi7WFDJrH3Otg/zh-cn_image_0000002821822497.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=001A6A3EACC70510F629844DEC2D7751135A1888716F28246E1EC9182B139CB8)

## 导入/导出UI界面快照

ArkUI Inspector支持导出及导入应用UI界面快照，脱离设备查看应用UI界面显示效果。

* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/-8zsg5MATAaB7GtE9s4WPQ/zh-cn_image_0000002793022534.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=F504CA54D1686FFC09877C28250C424715481824E1FD358AA509FB713C424EF1)可以导入本地的应用UI界面快照。导入成功后将在DevEco Studio中打开该快照。
* 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/ULG1-QDfRWmvU1B7tRiQfg/zh-cn_image_0000002792862630.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAF49238DF99DB4B4A6FB0EEF1C6BD5118E7637D72B77F2B489A6EEADD492BFF)可以将应用UI界面快照导出到本地。导出成功后将默认在DevEco Studio中打开该快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/ZsdzitWqTSiQmWc5psGzhA/zh-cn_image_0000002793022594.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=6829A7ECB4D8DD9A8C9945BC22E47275115D73738D041C41735154CAA31D02E8)

## UI组件源码跳转

1. 单击**Run > Edit Configurations**，勾选“**Enable DebugLine**”，点击**OK**保存后，重新运行工程，表示开启源码跳转功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/ChpoUf6NQ8O4B_o_HbXaJw/zh-cn_image_0000002821822531.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=82796F68DD12B1EF5FE26D73A764538A21CD60ABDF4DD42D42C5F72CD88E8E32)
2. 在ArkUI Inspector中，选中要进行源码跳转的UI组件，点击右侧的源码跳转，即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/SRIlInlcSNq_LLzih0WhsQ/zh-cn_image_0000002792862606.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=63DE15E4831B4E9A42193F70A46B18284DD13F062ADECBC54B1FB90E100C7321)

## 显示布局边框

在UI显示设置上，勾选“**Show Component Border**”，可显示当前页面所有组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/_z6rnVeZTHOpWhEZqJ1CCA/zh-cn_image_0000002821742507.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7714EF2A2B7D0EAEEDA4BC8489D6AAB8EDE5807CDB45FB5D0555861E96AC27A)

## 查看UI组件的状态变量

点击自定义组件，可以查看自定义组件的状态变量，以及状态变量影响的下一层组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/-VzntU76SSmD1fwzTM-jww/zh-cn_image_0000002792862590.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DE5F64B7293C43C3ADCC61543FF96A6F82F201EA0AB55DAF6A9AB0AC47C9E8A)

## 查看窗口交互事件

从DevEco Studio 6.1.0 Beta1版本开始，支持查看[窗口交互事件](arkts-interaction-capability-overview.md)，包括触屏、鼠标、按键、滚轮、窗口焦点变化事件，帮助开发者定位窗口发生失焦、获焦、重绘等问题。

选择**WindowEvents**页签，点击Start按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/e5ui9eFbTWCdcvVVlsYI2Q/zh-cn_image_0000002793022550.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=263EBAD24008CFB5ABFDA5A1976448B859A472F5863B41DF2C57439DC04A71EB)，开始上报事件消息，包括事件时间戳、窗口ID、事件类型、坐标等，支持按事件类型过滤。点击Stop按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/JznNclgGRNuUHIlIk2QGkA/zh-cn_image_0000002821742521.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA49709FC5CB29AFC07E53580B1BD43E32E88D21CF46F69B1136867A069FED48)，即可停止上报事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/VRUk8__gSqe449FWXEXtQg/zh-cn_image_0000002821742511.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9CD84E8954E66AAECFF5F8713B4F5947213B00723223A8F4F70BC38F75F5D08)

## 3D展开应用

ArkUI Inspector支持将应用按照组件粒度进行3D展开，即UI界面能够在Z轴展开，方便查看组件之间的嵌套、遮挡关系。

该功能从DevEco Studio 6.0.0 Beta1版本开始支持，同时设备系统版本需要升级到API 20。

### 使用场景

* 点击图层可以精准选中和查看被遮挡的组件，可用于定位组件是否被遮挡等问题。
* 3D视图展示的图层均是组件树上参与渲染的组件，可帮助开发者判断组件是否需要进行渲染，例如过长的列表、不可见区域是否需要渲染，帮助开发者优化渲染性能。
* 对于页面复杂、小组件较多的场景，在组件树或者2D视图中难以选中，通过3D视图增加图层之间的距离，能够有效地突出小组件，使其更易于选中。

### 进入3D视图

点击3D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/WeyoqCDuTFWDda5QaNNmbQ/zh-cn_image_0000002792862612.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=D65688AEF03B466BFB81114BD90982A63FDD08FC15C2C12C00BF092487C33CC7)，进入3D视图。首次进入3D视图会加载3D数据，请等待数据加载完成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/4kcQPrJlT8yXHkuyokD4ug/zh-cn_image_0000002793022546.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=3961D980FE02DBE91748C8E629D0E5207ED56FF21751B5077489C1DC82B27DAC)

### 基础操作

* 旋转视图：按住鼠标左键移动。
* 平移视图：按住鼠标右键移动。
* 放大/缩小视图：滚动鼠标滚轮。

### 隐藏前方图层

选中图层后，图层会显示蓝色边框，点击Hide Views in Front按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/Q1KlACd0RoG_A486FxBlHg/zh-cn_image_0000002793022538.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=C66223218452E8A873A07A963CE16CA908043F20AC3C049AACE9D0B43582CD32)，能够隐藏当前选中图层前方（朝向用户）的所有图层，避免不必要图层的干扰。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/a2fqHnAcTYO0rfvcDkK1Ow/zh-cn_image_0000002792862598.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=750219181F21E57C0A52F0C3B4144210A9BA2DD738755EEBF98C61952A9AD093)

### 隐藏后方图层

和隐藏前方图层类似，选中图层后，点击Hide Views Behind按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/YyKjqHRETY6RfQY9_43wvw/zh-cn_image_0000002792862614.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EEA498BDB060F314BA1A8FB4C30281EDE1A9C541E874B301AD112645A3F0699)，能够隐藏当前选中图层后方的所有图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/2ZZ8KGJmRlyHWH0hD0nkRw/zh-cn_image_0000002821822499.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=3247A058E79368909647E2099339A6B5F5EFB4675B68CFE40270A43E2846D583)

### 恢复隐藏图层

点击Restore Hidden Views按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/V-i7WUzyTUG3Te_2az71iQ/zh-cn_image_0000002821742543.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CE87CFEF51A6631593CBAAB983C0C190E442531E2342DF3F4E07C21B62D480F)，能够恢复所有隐藏的前方图层和后方图层。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/fDDw5NbwQCm6UQJPthlyBw/zh-cn_image_0000002821822485.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B25A8088961F63949797657E8AF4213296A24126515CD7C3D01B8F40450FF95)

### 切换图层排列顺序

图层有两种排列顺序，id顺序和层级顺序。

* id顺序：默认顺序，即渲染的顺序，也是组件真实显示的顺序，图层的遮挡关系和实际应用一致，每个图层显示在一个Z轴平面上，但如果图层数量较多，会导致Z轴过长，操作不方便。
* 层级顺序：组件树上同一层级的组件，在3D视图中会显示在相同Z轴平面上，能够有效减少3D视图下Z轴长度。

切换方式：点击Switch to Layer Order/Switch to Id Order按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/ErgUrYI5S6uPAy5GtC8Z9w/zh-cn_image_0000002821742539.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E43C14CE41B3D2217E5AE67F567B87B483288CD8934ACB88BF928559723088F)，可以将图层的排列顺序分别切换至层级顺序/id顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/0O6KZZPdRR27YyBW9Vnyaw/zh-cn_image_0000002792862584.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAE4994E519A3535152EAB05A3B62EDCD2B953E2F0D4B2EC286E7EFD9CB29786)

### 调节图层间距

鼠标悬浮在Adjust the Gap of Layers按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/3yt_avCnROOeuMJuTmLWpA/zh-cn_image_0000002793022576.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B2E1B3096E1B2EC5400795936093A57D18C171142E5450FCFA6BC5D3704346F)上，出现一个拖动条，拖动后可调节图层间的距离，范围是0~100px。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/ELtNDreCS0mHexp1paiETw/zh-cn_image_0000002793022544.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB5693766789E579F26888B3B44114745798FE6075576A655E05874C047754B5)

### 显示/隐藏图层边框

DevEco Studio默认给图层加了边框，此边框并非应用自身边框，便于查看透明图层。点击Hide Border按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/-__6lBrTRoqVs_d9g-KXuA/zh-cn_image_0000002792862628.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=E56D89FAF791F95E4D8541999CC7AC6751E2E3EDD9ECF7B33B319CF920288914)或Show Border![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/R0ZKlj-cT02zk4ARN56rKQ/zh-cn_image_0000002821822509.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B3B5813352A5A945E7BF8A9E295FB0F8AFAD53A5FD08BDBA1847B8F7B451C36)可以隐藏或显示图层边框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/47MF7yQESLW9DCt-PKYaNg/zh-cn_image_0000002793022582.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B158888919B69A76837396B9600B6758A1CCDA8C51CB6340E2773648EB5AE1B)

### 放大/缩小视图

点击Zoom In按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/2w31byTbTmiFB1waKuy2Ag/zh-cn_image_0000002821742531.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD5E16034909662E141312D01567F62207F23D29E95A7D4B30BB636EC7E5C855)或Zoom Out按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/tx8pTPyfRHWY7AN0bsvvug/zh-cn_image_0000002821822501.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=58541CA9E80EF18C62BF5F9218B8B252E7E7127D0B154657592C5A784A0AC09F)，能够放大或缩小3D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/x5LmohDbTgO3_x4zly7AFw/zh-cn_image_0000002821742537.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE16510A4579E6BECE595F32FC3CF0FF1EDAFFBD56A2551A10C20F76B728372F)

### 自适应窗口

点击Zoom to Fit Screen按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/v8B6wiHxT8CHfMb_48AlmQ/zh-cn_image_0000002821742493.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=720A4C33F3AF85707A0DC3C1C7ECC08E34C17A2DCEB0CBEB110215C81F430344)，能够自动根据窗口大小，调整3D图层的缩放比例，并使3D视图回到区域中间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/Q3qQHrkXS1Wy9NhMgG_40A/zh-cn_image_0000002792862618.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECF47D4E2F854302B7E9CDDD7FC88BCE44EB678E932D5C14FDE8447205B72AE1)

### 切换正面/侧面视图

DevEco Studio默认展示侧面视图，经过复杂的旋转后，可点击Switch to Front View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/tYzh2reEQhmGaCljZKW5dg/zh-cn_image_0000002792862622.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F94C88E7902B030FB8F7CD2973D8AB32CBAF969E373BCC7D235441C60EAA54D)或Switch to Side View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/M8-BTNUrQfq7_KxgCIxIaA/zh-cn_image_0000002793022598.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=19861FAF1BE2972C0C550A525A6E3EB9CEB81E680EC1411FA30E4941B632A9AE)，将3D视图自动调整到预设的正面或侧面视角。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/eYnmVs8qQd6qMVv6eBbPfw/zh-cn_image_0000002821822483.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=B03D4FEA5A2BBBA04477C7585AE57F1A8160EB90EA439BC60105562B4B18FFDC)

### 返回2D视图

点击2D View按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/WxYWScZdTfe9TLABW3ANfA/zh-cn_image_0000002793022556.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=87713B2941F15AEF8C4AF2A04180DDEF6C1C497613F265803F5F25FFFDB5E5C6)，可切换至2D视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/sqTD8frjR1Sa_ec9g1qAsw/zh-cn_image_0000002821742527.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=97B9C246AD029083B5AA2E6FC7DD06FB2B6E2F381FE9A2BAC9D1BD720673C50A)
