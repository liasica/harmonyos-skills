---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-arkui-inspector
title: 布局分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 布局分析
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:47+08:00
doc_updated_at: 2026-12-17
content_hash: sha256:a1df9d140785f6f7da9a4e3408dc7d2d695cf88e8dd1df26ecac7bc6761e7f91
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

1. 在DevEco Studio右侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/QGELXrzZT1ms6lqd5OFx_Q/zh-cn_image_0000002838447093.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=C18591E0D1AD5E6AEAC433CCBD41D9A46A24585229F6D1D391B0400892DFB24F "单击放大")图标展开ArkUI 界面检查器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/srHjN3bqQfqb2-ZLJU3uhw/zh-cn_image_0000002838447087.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CFF4A451707C2862205726916BEC75007A462262B5DAE5B706974488857ABC5)
2. 在设备应用列表选择要查看的设备和设备上的进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/-X5GtqD2RY-XFXklZzMgTA/zh-cn_image_0000002810167164.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=933236FE72197B93BF97F8EEFFE1AA73D9331AC830FCB33084341DE03DE7B089)
3. ArkUI 界面检查器上方区域显示当前设备的UI界面，左下方区域为当前的组件树结构，右下方区域为选中组件的属性信息。

   可以在左下方区域组件树上或在上方UI界面点击选择组件。当设备上UI发生变化时，可点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/OO1qJZE0TdSig-pifgXZgA/zh-cn_image_0000002838367079.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=F91DC731AD987377E43C0E15DDEB2425F561DBB6476338C72EB8A2C7E5CC228E "单击放大")按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/cxrlcUthRm-9b06PlXP9GA/zh-cn_image_0000002810167170.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=68F18FEB91CB3C42F46A3CCC542823515437BAF6E4EFD074B59E4D3B92E06638)
4. 点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/WnvdJ0M4RoqOq6BRIEPlGQ/zh-cn_image_0000002810327140.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=34BFD557A2C35958EAA5A29AFC987F84DE1EC576E817E608C7A7FD2102FC18A7)按钮，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/z-aHjQR3Q5OZguzOX8KZYg/zh-cn_image_0000002838447099.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=E39663ED0A1B81BB8D880FD481FE73839C292712C7AE2E5529CEC3A0015556F3)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/-FfNT1KMT2G7LGv7b0Az6g/zh-cn_image_0000002810327152.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EFF28E52D69768BF81B0C75C660EB8FE5305C322F39ADEF4C1C922E8C55CD19)，勾选**显示统计数据**，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/AhD_SadlSDyNEroFmNTKNA/zh-cn_image_0000002838367087.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=7842776272E842A9A42EB49947F3A4522257C53C40437627EE6172AB1495509B)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/UmcHDSKlTbG-PMmN8GZiRQ/zh-cn_image_0000002838367077.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2B936C3C4F58BA0DB3C98F3167B96B8C5B081934608A3B9EA21884E9ECD743D)，勾选**显示隐藏组件**，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/ybu5yS0mQiu5vI-CM_D7ow/zh-cn_image_0000002838447085.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC21929F95CF27E6E5EDB3B071DDB01632ED6A5CC167A8CB6E0862D7BDC2007F)

## UI组件源码跳转

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/NEMF5FL8SwyerWE-jAM7WQ/zh-cn_image_0000002838447089.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4A1E9889F754D7C6007426A29B0F3012C5F54BC2CA5B7C0BB9EA6A24A8AD6C1)按钮，在菜单中点击**Application**并选择相应模块，点击右侧编辑![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/YuwJjXukTLKwKeatgjXp0g/zh-cn_image_0000002838367075.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=C31551DF7D0ED7144DCE0C4346610A54B38BBC3D0FA9B97DBD966AC048EB7C16)按钮打开配置界面。在**通用**中，勾选**启用源码行跳转**，重新运行工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/Dg-mSN-lRoqJRxsXECZb1Q/zh-cn_image_0000002838367071.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F42405CD1FB2904D4760EEAF541CAA6BA0C1ED62C6F9E7BD171845B9D117BB6)
2. 在ArkUI 检查器中，选中要进行源码跳转的UI组件。点击右下方的源码跳转，即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/hSSY42nqSdSuJ-nKM9Sjkg/zh-cn_image_0000002810167154.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CF4EF1764D88B0FC4CAC4FB79FB9690A368781462E2C9CF46D364CC73C0191D)

## 显示布局边框

点击组件树上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/eryU40kXSxqHSEjDTZWggQ/zh-cn_image_0000002810327138.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A7DC00A534E56A854AAD2285810FE18063DDCE4A5660DE92E5828FC0761786B "单击放大")按钮，可显示当前页面组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/8uN4Vo0ETl6UXyx5xjQKBA/zh-cn_image_0000002810167156.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBDA2BF6FA07F3421B177FF5E78B701BA33F06AEDC2731A7933A6569DF067C4F)

## 查看UI组件的状态变量

点击组件，可以查看组件的状态变量，以及状态变量影响的下一层组件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/wG8ITS0PRfujs-aU4cTiMg/zh-cn_image_0000002838367081.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1B22C96491C9B795BE08C8D77AFDCF392A1809194B6CD48525501D39968F8D4)
