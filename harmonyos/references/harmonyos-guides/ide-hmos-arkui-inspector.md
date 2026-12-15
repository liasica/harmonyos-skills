---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-arkui-inspector
title: 布局分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 布局分析
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:03+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:97a6daacf6b89f4a25e66ebec94cd697c4334f186a37ba6a9be6f01d1fd3292a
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

1. 在DevEco Studio右侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/OpfghKRDRaShdG0O4M1qiw/zh-cn_image_0000002798751180.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=40E967631D8CBF4DE41AD38A220D6AD03559357DF7930412A144FFC12AA18DEF "单击放大")图标展开ArkUI 界面检查器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/116D4odGTludqWDOn4VjoQ/zh-cn_image_0000002827191109.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B37347F9CACE9352B275BA7F70D7F2C10D628D4362C7D53FA10A7EB028AC4EA)
2. 在设备应用列表选择要查看的设备和设备上的进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/RJqFXB2pQb-f4VM_OUwL3A/zh-cn_image_0000002827031147.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=68CCAEE23123577099F5EC0E19B604DF7C981A107EA19CB2B93B43BF02B65CF7)
3. ArkUI 界面检查器上方区域显示当前设备的UI界面，左下方区域为当前的组件树结构，右下方区域为选中组件的属性信息。

   可以在左下方区域组件树上或在上方UI界面点击选择组件。当设备上UI发生变化时，可点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/23EPrX1vT8WlfWYNwt3u-A/zh-cn_image_0000002827191107.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC08A2C1F5D2F27E5F73A23F47AF1CC120148F61B0E20323E0DF27D480B3D55B "单击放大")按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/BVhyU7fNRFOCmVfCRNNLJQ/zh-cn_image_0000002798591260.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CBA426290FF636BC99FA35EE67F83D14A9DEEC6832775DF35C1EB5B26C8CB38)
4. 点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/OqZAc_5jQNifL6_xwY1ISQ/zh-cn_image_0000002798591268.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=37CBE4B73280E7124D47E9F69640F1231E3B80957F3536C8066E20926D99B965)按钮，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/2NloSvUSSbuHINzae7BkPQ/zh-cn_image_0000002827191111.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=B30E6168F857B2EBC6FD5EFB16CA67E8665FB4962E44626CD00978E2926EE9DE)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/IJktKeZ6SN27oZY4DQXgqw/zh-cn_image_0000002798751178.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6FAF5D4F219E9A6FAF35ED0F09D2F2F4541ABAE58B9CD35F9E18C3B89575C63)，勾选**显示统计数据**，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/4uL0tiYkRE6cX_D7clWrGA/zh-cn_image_0000002827031155.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9010B5F9CECB025F3BD7DFEC362E728419AF7D56C9A92DE4B17E2B5E30399EC)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/LgP0HFP8RsSVswTZWTWAfA/zh-cn_image_0000002798591266.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=D21CDC4FFC368FD88F16E2214942CF10986A1799EAD85799875EF8195A48F038)，勾选**显示隐藏组件**，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/nMfDv4XtQfaQeFbu6CKbNg/zh-cn_image_0000002827031157.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=E841B90997029A34D2D51B93C9AA7F4B689AD16F7BCEFA2E937CAF8B4B5BCD41)

## UI组件源码跳转

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/GIn8Sl7tR6eTwLcGGDR95w/zh-cn_image_0000002827031153.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3337FA6302A05A9FC400A6EA23AF2718B40A2EE84FCD95BA46AEC386E494F93)按钮，在菜单中点击**Application**并选择相应模块，点击右侧编辑![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/AuLq_WZPQa6hGFQa3SuQFQ/zh-cn_image_0000002798591256.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E895E406A73A420380D8E73EBBE15C303D9E61F8C5C399ACAD5430A877DB66A)按钮打开配置界面。在**通用**中，勾选**启用源码行跳转**，重新运行工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/C28SuPfcTBCjHNv9mI50LQ/zh-cn_image_0000002798751186.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=D206FDF731D601248C5BDFE5876706EBB76AC28639CC36FDDCD052F590545E1E)
2. 在ArkUI 检查器中，选中要进行源码跳转的UI组件。点击右下方的源码跳转，即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/T3pkQhzxQBqXgVJwFZ18Dg/zh-cn_image_0000002827031145.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=77B95A05F7D582E6243DE24618EC223EFBD6CBCF167DBB445F2CBC9B52476BB0)

## 显示布局边框

点击组件树上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/NFCPehOsRL2KLkzu9HlQAw/zh-cn_image_0000002827191105.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=686120E58B3AD54E79BC136CB6E1822AC867ACC50E5C4EAFC5BDBA9E9F6484E7 "单击放大")按钮，可显示当前页面组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/_XqXNoTESG-88E2cz4A9Dg/zh-cn_image_0000002798751182.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=5855789DEAD8B678E2A3825EB94F900D7F88B1C7CEDBC06AACDF2D54C938B6E2)

## 查看UI组件的状态变量

点击组件，可以查看组件的状态变量，以及状态变量影响的下一层组件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/iJ1LnWbrQU6C9sBR9fZPzg/zh-cn_image_0000002798751184.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=7589665232E4401836AEC7B5D76D8BA51F45CA85C99C355478B32146DBEC35D4)
