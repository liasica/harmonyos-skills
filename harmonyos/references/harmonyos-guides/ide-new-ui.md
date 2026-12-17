---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-new-ui
title: 使用新UI
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 使用新UI
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:23+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:523f19933e3817b76fcd276996f105e8beb3fb6d0fe819bc49914958fd220bf7
---

从DevEco Studio 6.0.0 Beta1版本开始，IntelliJ 2024.3.3底座升级，提供全新的用户界面（User Interface，简称UI），简化工具布局，优化图标、窗口等显示效果，带来更简洁的外观及开发体验。

## 开启或关闭新UI

从26.0.0版本开始，启动DevEco Studio时，默认开启新UI。26.0.0以下版本，启动DevEco Studio时，将有弹窗提示是否启用新UI。点击**Enable and Restart**，将重启DevEco Studio开始体验新UI。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/515HsXg9TsWsdSfEzZJQbg/zh-cn_image_0000002821823647.png?HW-CC-KV=V1&HW-CC-Date=20261217T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA5DD6149E9E11367E364C7E788C336BEC23375E2FFE6DF68735E0F02424BFBE)

此外，也可以在菜单栏进入**File > Settings...**（macOS系统为**DevEco Studio > Preferences/Settings...**）**> Appearance & Behavior > New UI**，勾选**Enable new UI**，点击**Apply**，在弹窗中点击**Restart**重启完成后体验新UI。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/W1HgrTK1SMeeXhxcYivIXg/zh-cn_image_0000002821743649.png?HW-CC-KV=V1&HW-CC-Date=20261217T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A197777FC3A562E4115842AD91E5F3EBDA6CF00BEB9A472BF90A49A6261575E "单击放大")

如需切换回原有的经典UI，在界面左上角点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/Wxj22L7aTbCVvrPTRUo9Fg/zh-cn_image_0000002821743655.png?HW-CC-KV=V1&HW-CC-Date=20261217T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF2FED958E9F5FA615F3E6D385207065FC728202E7217B009687C39183132657 "单击放大")图标，进入**File > Settings...** （macOS系统为**DevEco Studio > Preferences/Settings...**）**> Appearance & Behavior > New UI**，取消勾选**Enable new UI**，点击**Apply**，在弹窗中点击**Restart**重启即可完成切换。

## 菜单栏体验变化

原有固定于界面上方的菜单栏，在新UI中收起到页面左上角工具栏中Main Menu主菜单![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/kHnCjE07RQqbFcoNNUNQlQ/zh-cn_image_0000002792863740.png?HW-CC-KV=V1&HW-CC-Date=20261217T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0D3F7C0CAA93B1D533EC762BED3F161B6B02F666DF25C044F40D7378DAB124C "单击放大")图标内。点击图标即可展开菜单，继续选择需要执行的功能或操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/Bm8qsahSR8qE4QanOJ6YRw/zh-cn_image_0000002821823655.png?HW-CC-KV=V1&HW-CC-Date=20261217T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=F86F6E2EF8102BE8AF84B0793A4EB172ABBED72A24D4E101705FC5124F5E9C02 "单击放大")

如需将菜单栏展开并固定在主界面。从26.0.0版本开始，在菜单栏进入**File > Settings... > Appearance & Behavior > Appearance** > **UI Options**，在Main menu下拉选项中选择**Show above Main Toolbar**，点击**Apply**；26.0.0及以下版本，在菜单栏进入**File > Settings... > Appearance & Behavior > Appearance** > **UI Options**，勾选**Show main menu in a separate toolbar**，点击**Apply**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/4vltg3JsTLWPFSHlCTJyKw/zh-cn_image_0000002793023704.png?HW-CC-KV=V1&HW-CC-Date=20261217T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB06EE907BD0E4A274C651BCEB32E3FB7C2ABF888BBEBCE16763838F39551637)

## 工具窗口优化

主窗口两侧的工具窗口提供更丰富的功能选择。与经典UI相比，ArkUI Inspector、Services、Terminal、Problems、Version Control等功能图标在左侧工具窗口中呈现。点击工具窗口中Project![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/UFxWkEccT3mu8NYtF5Ktcw/zh-cn_image_0000002821743653.png?HW-CC-KV=V1&HW-CC-Date=20261217T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=D614E071F9942B7D24C85DBF8B8455831C47C5188EB62FB4DD0AFD628FADA5CD "单击放大")图标，显示当前工程目录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/SMR7f2vNSrew8zHeZaFFGw/zh-cn_image_0000002821743641.png?HW-CC-KV=V1&HW-CC-Date=20261217T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=F878F224BF4F56B8DDF7AEAE7A24DF26AD54A0D40D2C6F93BCE4B036C2CA7C01 "单击放大")

在菜单栏进入**File > Settings... > Appearance & Behavior > Appearance** > **Tool Windows，**勾选**Show tool window names**后点击**Apply**，或将鼠标放置于工具窗口区域右键选择**Show Tool Window Names**，选择在界面中展示各功能图标的名称。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/5zShIC6CQFeOuyDHFvY1Fw/zh-cn_image_0000002792863750.png?HW-CC-KV=V1&HW-CC-Date=20261217T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CF2ADC8AFEA4F0F15D5283BB05DAF33CE01A65A9303E6F14A422A389B6BA9C5 "单击放大")

## 文件路径展示位置变化

在新UI中，当前编辑的文件所在的工程路径将展示在页面左下方。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/JxJW71cwRm62-HjE2wjzog/zh-cn_image_0000002792863752.png?HW-CC-KV=V1&HW-CC-Date=20261217T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=65695101C947441FC38245E8076BF180C538FC8A5E145011BE4F7E5D2A73479E "单击放大")

**说明** 

更多新用户界面变化详情，请参见[New UI](https://www.jetbrains.com.cn/en-us/help/idea/2024.3/new-ui.html)。
