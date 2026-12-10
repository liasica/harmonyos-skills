---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-arkui-inspector
title: 布局分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 布局分析
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:04+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:4928f2d86ec3a8f0b38da4ad8b586b352c1d8358b7a86aed4dd896c06c8b31d8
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

1. 在DevEco Studio右侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/969WGinJR4uYR3y6D_S_pQ/zh-cn_image_0000002798751180.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C283AB988DB35F5FF17E6686A2068D0FECF9115668F36125046BC5CF8EC4B8C "单击放大")图标展开ArkUI 界面检查器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/Y_lErj94QYmLxCJWG2gJkQ/zh-cn_image_0000002827191109.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EA5B1AB90FFA0A8E550B091C93AE948D0B6498CDAD72A9009C99B3F5EC86E0A)
2. 在设备应用列表选择要查看的设备和设备上的进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/NdzYKBjWQ1iftrKhJRjsxg/zh-cn_image_0000002827031147.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=8041B71D60F54F632CF2EC5AC46CECBCE6EAFEC2067C893A1215B5160689D4C3)
3. ArkUI 界面检查器上方区域显示当前设备的UI界面，左下方区域为当前的组件树结构，右下方区域为选中组件的属性信息。

   可以在左下方区域组件树上或在上方UI界面点击选择组件。当设备上UI发生变化时，可点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/-EhAQU13TieDIuGPsz1uYQ/zh-cn_image_0000002827191107.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B938AA8CBB679EBA1FD1B7530D5B48D51A595A4D368B6B9A7A3DB677DFFBFB8 "单击放大")按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/qs9sKHQXQqih7G0ueINJ0g/zh-cn_image_0000002798591260.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=80BA9722DADD84D70B08FE883F28AAA9E8D04FDB4E2020D5D09DFB92DC8D0D1E)
4. 点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/PGtpOM9US0iDRkwO1oFPIw/zh-cn_image_0000002798591268.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=B643284A9F88B524C8D430E8E8A21639A6E077CA53F2519936EB3D0FE15BF90A)按钮，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/q33c1v-VRiy9Wc-vgxEEzQ/zh-cn_image_0000002827191111.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BEE47049E6D35C55D3D077AF3D866CFC99D423786356FB796530BCE0D3BE786)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/l0oY92KtSryL7LNQ7riXMQ/zh-cn_image_0000002798751178.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B56D6B3C5BE5BEC9DAE6D5D77F65CF0072927579BF1EB16D5EFD298044CD868)，勾选**显示统计数据**，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/M02THxTZTP26dwNaNazXcQ/zh-cn_image_0000002827031155.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAE5D80122854546B1586D40377B71B00BFA7F338A7B1A54DC78DC3D66AA3937)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/eFIJvpsRR1edbzz2OGujeQ/zh-cn_image_0000002798591266.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=746E8AE46F3240D30084512B3A34F332077AA4F6413C080001CA2E5CDB38DEB3)，勾选**显示隐藏组件**，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/38jCpYHcR0KbKnNm3S-kog/zh-cn_image_0000002827031157.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=767D1874FBB4074081D6E34EE392F0723EAA2ABD1AAABC8595135FD9A60EBFCE)

## UI组件源码跳转

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/JK9nyX9dRgKoJWrQt10Orw/zh-cn_image_0000002827031153.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A92661A25430CB05BA84CE06084ACA9DC6B889EBC1B3CDBE2ECC1ABBAA779F9)按钮，在菜单中点击**Application**并选择相应模块，点击右侧编辑![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/geqQig9oTzi-7mxdjwENWA/zh-cn_image_0000002798591256.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8FF7913357451B0B03026EA4B9A5FAE2356B3B3F6721DA569B8D136FA14FFC5)按钮打开配置界面。在**通用**中，勾选**启用源码行跳转**，重新运行工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/M168fZpRT5WNrCV3YPPCJg/zh-cn_image_0000002798751186.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=25B8DA649A9E055199AFF11B7172381FE3450F9BC7B7BC98B7E6CC2E1859CA8D)
2. 在ArkUI 检查器中，选中要进行源码跳转的UI组件。点击右下方的源码跳转，即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/tjpCscjzRHOAJmD3G6RbrA/zh-cn_image_0000002827031145.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F932661838C801080496E05B4A8D2656D95347352396D9577496C5583569CBB)

## 显示布局边框

点击组件树上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/1zN3g1-IQn-O7gLN_KAeOw/zh-cn_image_0000002827191105.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=62506FA082FAA0E799736ADD142737C23A1DB865313327648DC6625A8A9138A7 "单击放大")按钮，可显示当前页面组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/cj8-BLaLTKu_s4jK1MGb4Q/zh-cn_image_0000002798751182.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAAD4CA6966A5C5900D7F06C708CC6EBCE504505B91FEA4B893B861401819C65)

## 查看UI组件的状态变量

点击组件，可以查看组件的状态变量，以及状态变量影响的下一层组件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/fKGHhj0PTYiCWBdODxjpag/zh-cn_image_0000002798751184.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=E25F6F746513E5C9BA216F45571145FC64BC0CBCDB3E04F3E78A3A0A04D52651)
