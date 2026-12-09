---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-arkui-inspector
title: 布局分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 布局分析
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:35+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:3c5b7153be69d6b803f5cefdfe4bbd302c38beebd7675ee959f3f374e54692d4
---

开发者可以使用ArkUI 界面检查器，在鸿蒙电脑DevEco Studio上查看应用在真机上的UI显示效果，并通过查看多次操作后的界面状态，快速分析定位UI界面存在的问题。

ArkUI 检查器支持的功能包括：

* [查看设备上应用的UI显示效果](ide-hmos-arkui-inspector.md#section754645394618)。
* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* [UI组件源码跳转](ide-hmos-arkui-inspector.md#section44774145517)，选中UI组件后点击源码跳转按钮即可跳转至源码位置。
* [查看当前页面上所有组件显示区域](ide-hmos-arkui-inspector.md#section141101548183310)。
* 在组件树上选择自定义组件，属性列表显示当前组件配置的[状态变量信息以及影响组件](ide-hmos-arkui-inspector.md#section1267731618213)。

## 使用场景

针对界面较复杂的应用：

* 通过组件树查看组件的父子关系，检查是否存在冗余组件。
* 针对应用在真机上运行出现UI界面显示异常，尤其经过多次界面复杂操作后产生的界面错误以及后台逻辑错误，进行问题分析定位。

## 使用约束

* 已连接设备并运行应用或启动调试。
* 仅支持全屏应用。
* 不支持应用市场上架的发布签名应用。

## 操作步骤

1. 在DevEco Studio右侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/X3PEDyWMTZaV22QbfX1NCA/zh-cn_image_0000002798751180.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=819881862D516E734756BC8D27AFCE2CF6FC62A5615DAEF22259F2B501A2DBD9 "单击放大")图标展开ArkUI 界面检查器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/kFmK7M8SQ5mGf4eR2NFEyg/zh-cn_image_0000002827191109.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D8F96EFD6BEE7E3F8A0AC8F4E66148C5E2C702A5B8FC34957220F61113927AB)
2. 在设备应用列表选择要查看的设备和设备上的进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/ME6zDC5SRm2pafn85CrPNQ/zh-cn_image_0000002827031147.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=A268315FECA7CDA2BBDFC3CCE1274C00668503713FB098E9DCB66E9A68223710)
3. ArkUI 界面检查器上方区域显示当前设备的UI界面，左下方区域为当前的组件树结构，右下方区域为选中组件的属性信息。

   可以在左下方区域组件树上或在上方UI界面点击选择组件。当设备上UI发生变化时，可点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/K8Mme4olTSC2_8p6aotj7w/zh-cn_image_0000002827191107.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6D7F997EDF98ED70744331F9BC31315EF43E1F692E4AF5F553493510CB6483D "单击放大")按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/k9yfEhDXRLuZ8kCCGe4hQg/zh-cn_image_0000002798591260.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A9C95EBE7A367208DE53C36DD676958AE79B18520F387D8210F06275B66FBA5)
4. 点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/W68fyH1LTAK7a0SharxYng/zh-cn_image_0000002798591268.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=A194D471426E96B77F6C49D8393F3C5AAB208C3CA77B04100F3CB0673EE8E69C)按钮，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/nnKzAdzuRZiiRX5UUfuxsg/zh-cn_image_0000002827191111.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AEF7C3B36ECEBD473ABB098987DE37F54D97646E8D7B88200CF0C95DCA0843E)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/MVRbHv9VTwKJJuVORCYIaw/zh-cn_image_0000002798751178.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=C971FF6D070393E5223E2CA495AF7AB5B1A96BD04468C330B6092F8263ADA8E9)，勾选**显示统计数据**，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/JvAPyT3QQ6Gf6oFHhL5LEw/zh-cn_image_0000002827031155.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=26558A1E07E5B2E34C45060308B5010CDDDF5FB07BF1B273715718FF100F33CE)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/1uyxtdHaTDKwIK_rkVKuUA/zh-cn_image_0000002798591266.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=8345C0FDFB1343EB38E80EF98E3BA658B929B4FAEF2A174928290FCBA7A4B833)，勾选**显示隐藏组件**，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/r_XaZ-c8SWeU7PdPgljw4Q/zh-cn_image_0000002827031157.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=40623D68A69AB6156280677C5EEF17184710573FE3E7C304BF547B6B0066967E)

## UI组件源码跳转

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/YrKiq4fNSbK8-DL20noJtw/zh-cn_image_0000002827031153.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF812F56085662D0E0F41BC85C494CE0D6F903E8C1CE01C67747A1E86C70EF7C)按钮，在菜单中点击**Application**并选择相应模块，点击右侧编辑![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/ODZKVQeBS2GPeVPe5WqUJw/zh-cn_image_0000002798591256.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=C28CC702E030AFC034EABF3FF161D60BA96BC901236319EDB92DF750EE99052E)按钮打开配置界面。在**通用**中，勾选**启用源码行跳转**，重新运行工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/dkcJft8xRzCc0xChJy7qtQ/zh-cn_image_0000002798751186.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=E744D959E8B5DA5C002A793E11748CBADA8B7DBBBA2F4ACF006BCD0FC1685220)
2. 在ArkUI 检查器中，选中要进行源码跳转的UI组件。点击右下方的源码跳转，即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/VBn571veTvqYPDBywSEH8A/zh-cn_image_0000002827031145.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=F88129E340E6E1252940EEF1394B1BB813FBE88D996DD5BD033726222E5C7005)

## 显示布局边框

点击组件树上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/e1pa_SxTSLi3798VeaMZhg/zh-cn_image_0000002827191105.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B816AB49F87DF4D91CDC553B6B528C2E841F0240596CC05CE8A16E32EBE0DF6 "单击放大")按钮，可显示当前页面组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/kYwvlwEdRt2JMh8jlTGvew/zh-cn_image_0000002798751182.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=80793056EDB5460FE7FE6BF463256663D71BF8BC946135D4CB317F8AE57B5153)

## 查看UI组件的状态变量

点击组件，可以查看组件的状态变量，以及状态变量影响的下一层组件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/wStljcpMSK2j0BPeC20TjQ/zh-cn_image_0000002798751184.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=51240914B44A5E89F89AB3B3A0EC3C9E41B11B40F43542780E769C88E0DCE8A6)
