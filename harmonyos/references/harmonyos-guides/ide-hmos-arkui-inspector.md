---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-arkui-inspector
title: 布局分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 布局分析
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:57+08:00
doc_updated_at: 2026-12-17
content_hash: sha256:a56c58fa97a8679c6f86e4d1d5c84989b229676b625470f7832cb93fb1994212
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

## 约束与限制

* 已连接设备并运行应用或启动调试。
* 仅支持全屏应用。
* 不支持应用市场上架的发布签名应用。

## 操作步骤

1. 在DevEco Studio右侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/3AVpBy2fTk2VKpk6LmUgog/zh-cn_image_0000002838447093.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=4072EE25DDF3688F9CF0E35617FEFDAB531C8D513AC95B9156F0F81A02B1032B "单击放大")图标展开ArkUI 界面检查器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/t73ed7EqT9yIS1j4QVGphQ/zh-cn_image_0000002838447087.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD6C93AA18947C2EE911E09E41471DA30B8AA003A3DD6CADC52EE13DB407BD24)
2. 在设备应用列表选择要查看的设备和设备上的进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/oHz8vL2DQX6j1-IySD50sA/zh-cn_image_0000002810167164.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F1A979DEEB710B47BEBDAD0994CE81A5D4D1FB6B743860859D27D8400DB28B5)
3. ArkUI 界面检查器上方区域显示当前设备的UI界面，左下方区域为当前的组件树结构，右下方区域为选中组件的属性信息。

   可以在左下方区域组件树上或在上方UI界面点击选择组件。当设备上UI发生变化时，可点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/b11ehNrCQ6Sql09eXOFelg/zh-cn_image_0000002838367079.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=D41E8CA3FE12BC84CE915A4B2ED03B33C1B16AC5FA4E8EE036DB5A76822659DA "单击放大")按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/8GbrIEMkSA2oPIvIfNXGAg/zh-cn_image_0000002810167170.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=45481E7BDADAAC30AD06E9B2A0AB86B5199D011FD1879A47D8CE0BFF59554929)
4. 点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/62GR-_aKQw24QWQBJBTAhg/zh-cn_image_0000002810327140.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CDE2B6621E34ED9834FF91C6F48E957D2993DB11061EFCEA5F240EB7DA4122F)按钮，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/47I__15nQo-ak3dhlspPRA/zh-cn_image_0000002838447099.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE04938977BD156D77C799264EB24EA10D12DC8092D4EB7585C4BC994036A68B)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/-EtkxdW7TRqDt-k_V3_BXw/zh-cn_image_0000002810327152.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD1225EFD3B41F1C9CF3354DFA3F78B8042575FCAB7ED4CC0DC7B0E9F3F50B81)，勾选**显示统计数据**，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/b7YTnBsTTuyzHeFsAEJLAA/zh-cn_image_0000002838367087.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=66174450EA9707697D341C5FB87D3DA772BB42B1BC8CFE8F1F17E4FEAC57D8CB)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/Xk2lckMjQrmQroaIwVeupQ/zh-cn_image_0000002838367077.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A50331B9A596C97279A7AD26D6086B43ACF9F66E86CF98D1CCDF13D70EA5CAA)，勾选**显示隐藏组件**，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/efL4dbWMRjmS739k5hMOXg/zh-cn_image_0000002838447085.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=63B1F285C56B040784656A03039630ABFBB0BC09FA5B09F382B50CFC7700F5B1)

## UI组件源码跳转

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/LlCQvdaAQUyvKogqy5pVzg/zh-cn_image_0000002838447089.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=726518FE48642433D6ADB77318A554170B0004C122BDA61D87E6AD5142A78A69)按钮，在菜单中点击**Application**并选择相应模块，点击右侧编辑![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/29f8AxzkRcm4LPOEeA9Otg/zh-cn_image_0000002838367075.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A798478BCBA693B2BA68CA8A0F03B7F60D3771BB2ACCEA21A45CA40B7F41474)按钮打开配置界面。在**通用**中，勾选**启用源码行跳转**，重新运行工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/I-Rsfa-yTR-lBOriIjbXUw/zh-cn_image_0000002838367071.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=C98270F45B19FC0ECC1A67B2EDC714CA7D51383484D577E90811F7FDC7AD18D3)
2. 在ArkUI 检查器中，选中要进行源码跳转的UI组件。点击右下方的源码跳转，即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/celv0J-5RvylJmVVCDq0uQ/zh-cn_image_0000002810167154.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDCC828AAA49FBC139214341E4D1D27B1568D70B1A9F6C83D836553A6C5BD65C)

## 显示布局边框

点击组件树上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/dFKkYoKuRM6ic9TTLPQ2jg/zh-cn_image_0000002810327138.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFCFD523C92E4A227706F6D874F292D146857B8E6B33B65ABB2C873A4A289F8B "单击放大")按钮，可显示当前页面组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/meE3AyRoQa63QR59fxlGCQ/zh-cn_image_0000002810167156.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B280498CFB09D37FD36F9BCB3C0C0EB1A844A8F9D1BECE02D4AFF30EC4085A7)

## 查看UI组件的状态变量

点击组件，可以查看组件的状态变量，以及状态变量影响的下一层组件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/xCN6NXdGTUuLLYW3e0JpWg/zh-cn_image_0000002838367081.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4E68D985B8376C4920909359B14048C88AE3275BCAE5EF49CF34189C9FB4880)
