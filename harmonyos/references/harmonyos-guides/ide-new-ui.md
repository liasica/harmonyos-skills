---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-new-ui
title: 使用新UI
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 使用新UI
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:35+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:0f31097f77bb989fe83a257bf346239dc1f9fca9885c1871b45a2e1eec117f6f
---

从DevEco Studio 6.0.0 Beta1版本开始，IntelliJ 2024.3.3底座升级，提供全新的用户界面（User Interface，简称UI），简化工具布局，优化图标、窗口等显示效果，带来更简洁的外观及开发体验。

## 开启或关闭新UI

从26.0.0版本开始，启动DevEco Studio时，默认开启新UI。26.0.0以下版本，启动DevEco Studio时，将有弹窗提示是否启用新UI。点击**Enable and Restart**，将重启DevEco Studio开始体验新UI。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/t4dGg_ISSk6c4ZKaLZsppg/zh-cn_image_0000002821823647.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAABEA57AEFFBA876894486705938B7EA7CA8A061E2F0F201BD1CBCDA264E868)

此外，也可以在菜单栏进入**File > Settings...**（macOS系统为**DevEco Studio > Preferences/Settings...**）**> Appearance & Behavior > New UI**，勾选**Enable new UI**，点击**Apply**，在弹窗中点击**Restart**重启完成后体验新UI。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/oxQ28LesQTqyIjySiRyYBw/zh-cn_image_0000002821743649.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=413234E051E8B4934542408F82838BEE3ACBA03035B4D3CD362351C0E5BDF1F2 "单击放大")

如需切换回原有的经典UI，在界面左上角点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/O9FXfwY3T2eLG4AMFAF0Rw/zh-cn_image_0000002821743655.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F2ADA92D4067463A1EDADF0EB36A871BEEEF3BA9CA5B3DB2F170692C01539FB "单击放大")图标，进入**File > Settings...** （macOS系统为**DevEco Studio > Preferences/Settings...**）**> Appearance & Behavior > New UI**，取消勾选**Enable new UI**，点击**Apply**，在弹窗中点击**Restart**重启即可完成切换。

## 菜单栏体验变化

原有固定于界面上方的菜单栏，在新UI中收起到页面左上角工具栏中Main Menu主菜单![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/sZj7Ibf6Tb6cm4mDge0xsQ/zh-cn_image_0000002792863740.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA17F4D85E38300F497B72FD18DEA4954A8490746BFECC8EEB94E4FF84F30539 "单击放大")图标内。点击图标即可展开菜单，继续选择需要执行的功能或操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/96SM5ETBTDSjuCnw1wjBpA/zh-cn_image_0000002821823655.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=FADEE1CBE478CCCD9F3FBA9BF0663303877C2B26A8B78A774DDC4EC7646F3E2C "单击放大")

如需将菜单栏展开并固定在主界面。从26.0.0版本开始，在菜单栏进入**File > Settings... > Appearance & Behavior > Appearance** > **UI Options**，在Main menu下拉选项中选择**Show above Main Toolbar**，点击**Apply**；26.0.0及以下版本，在菜单栏进入**File > Settings... > Appearance & Behavior > Appearance** > **UI Options**，勾选**Show main menu in a separate toolbar**，点击**Apply**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/NKfxwWYqS8Sm_ZrC3pDtCQ/zh-cn_image_0000002793023704.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=D49D1A7B4EC97DC1E662ECAA38D9C188D5A30E40E8554D9FEE2294437C7D458C)

## 工具窗口优化

主窗口两侧的工具窗口提供更丰富的功能选择。与经典UI相比，ArkUI Inspector、Services、Terminal、Problems、Version Control等功能图标在左侧工具窗口中呈现。点击工具窗口中Project![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/G773XrSdSKCciNWKQYrIEg/zh-cn_image_0000002821743653.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=50DC31111EDD2FA3FC4F76E52A8F01E5E1F03EA4B11D5341E5D8DAD7056DA573 "单击放大")图标，显示当前工程目录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/B89dVbcfTI6f-R4Dn1F6yQ/zh-cn_image_0000002821743641.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6A736A13D75A22B8240984FD9131B763DC411418AC84B1288F7DF5BBB383424 "单击放大")

在菜单栏进入**File > Settings... > Appearance & Behavior > Appearance** > **Tool Windows，**勾选**Show tool window names**后点击**Apply**，或将鼠标放置于工具窗口区域右键选择**Show Tool Window Names**，选择在界面中展示各功能图标的名称。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/sCyGrK8FQuWsjVhPVaFF0g/zh-cn_image_0000002792863750.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=56D4167B0E83951ED78054386FBD376B1C8269E740E854C89706F918201018C6 "单击放大")

## 文件路径展示位置变化

在新UI中，当前编辑的文件所在的工程路径将展示在页面左下方。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/7oJlsAXKSwGwjX8TRPhrNQ/zh-cn_image_0000002792863752.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4206F0325780DCFCCF14B8E29933708437490482C7E9D9D91C02E768C69F372 "单击放大")

**说明** 

更多新用户界面变化详情，请参见[New UI](https://www.jetbrains.com.cn/en-us/help/idea/2024.3/new-ui.html)。
