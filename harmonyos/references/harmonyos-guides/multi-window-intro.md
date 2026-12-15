---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/multi-window-intro
title: 智慧多窗简介
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > 窗口管理 > 窗口模式 > 智慧多窗应用开发指导 > 智慧多窗简介
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:10+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:89e30e721695bf7d432b009fd86781fcd5654c927160eda10f7bf0d612fdd6ed
---

智慧多窗是一种多任务处理解决方案，它允许用户在同一时间、同一屏幕上以悬浮窗、分屏或全景多窗的方式同时运行多个应用窗口。在智慧多窗的显示模式下，用户可以根据自己的需求，合理安排应用窗口的位置和大小。

## 悬浮窗

悬浮窗是一种在设备屏幕上悬浮的非全屏应用窗口。一般用于在已有全屏任务运行的基础上，临时处理另一个任务，或短时间多任务并行使用。如浏览网页的同时回复消息。

针对手机，一个屏幕内最多支持显示一个悬浮窗；在折叠屏手机展开态、平板类设备上，一个屏幕内最多支持显示两个悬浮窗。在超出悬浮窗显示最大个数限制时，打开新的悬浮窗会替换未操作时长最久的悬浮窗。

### 悬浮窗的类型

**悬浮窗的常见类型主要分为如下两种：**

* 竖向悬浮窗：一般用于新闻资讯、社交以及购物类应用等场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/L1zUYXOHSlC7rs_jfG6Orw/zh-cn_image_0000002806145416.png?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=648F3C0EC60209180239896AE1F1FC58F1C2D437286AE316CD0C97E3F8D01F21)
* 横向悬浮窗：主要用于横向游戏和视频全屏播放的场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/49LCukbwQFKX5vS9KzJcdg/zh-cn_image_0000002834385173.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E486EB2DF7909DBD75FC9A085C529BED5C1DC4119772BC158FB11DA42DCBE65)

### 悬浮窗的触发及恢复方式

**悬浮窗的触发方式有以下几种：**

* 手势触发：应用全屏时从屏幕底部向上滑至右上方热区，松手后可开启悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/X1kKlVYOQPyWhIejAYsnqQ/zh-cn_image_0000002805985482.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=C38CE9B442E26E8CC2211F3421C1E39AB7903BD51E8443D9ED7C836BABF9D786)
* 通知消息下拉触发：在系统接收到通知消息未收起时，可直接下拉此通知消息开启悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/EutHYgC9S_GiUudxADZJAQ/zh-cn_image_0000002834465167.png?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=C70E0E39D2B2633A406FDE4D89584CC315C4664004637689E0A549C9EFE5AF8E)
* 侧边Dock触发：侧滑调出侧边Dock栏，点击Dock上的应用，支持悬浮窗的应用以悬浮窗模式开启。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/7-_eoJvxTM6R_wnJDz83IA/zh-cn_image_0000002806145418.png?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=90384942480C81C37E5D5DC87BC66316F9CDD16ADAE985B845CCC94687733B37)
* 分屏切换悬浮窗，支持以下两种方式：

  + 分屏时，按住分屏应用顶部横条，拖拽到相应的热区，应用从分屏切换到悬浮窗模式。
  + 分屏时，点击顶部横条显示菜单，点击切换悬浮窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/NNcfZmaJRaml7n8son6Mlw/zh-cn_image_0000002834385175.png?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F7E7CC3C91501B52ECCFD6052D9A2D9B34DDFD353A171536F6973C7D2E314CE)

**悬浮窗的恢复方式主要有以下两种：**

* 多任务中心中恢复：对于已开启悬浮窗模式的应用，在进入多任务中心时，悬浮窗应用同全屏应用一起显示在多任务中心，用户选择点击悬浮窗应用卡片时可恢复悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/Uvuiuv4TRieAS5DQhyq9TA/zh-cn_image_0000002805985484.png?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C87377010D491731843F8EC6234D17F499FC77D36258E436FC972393E495509)
* 侧边条恢复：对于已开启悬浮窗模式的应用，其最小化后会暂存在屏幕上的侧边条中，点击或者长按侧边条可展开任务选择界面，选择点击侧边条中悬浮窗应用卡片时可恢复悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/iDkxD1QCSDqK3Ht53V63Rg/zh-cn_image_0000002834465169.png?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=455EF3960814095917DB388236AB8042C87BF26966EE5E996E69897613497FD9)

### 适配注意事项

* 针对在Tablet设备上运行的PC应用，不支持悬浮窗。

  当应用[module.json5配置文件](../doccenter-getting-started/module-configuration-file.md)中的设备类型[deviceTypes标签](module-configuration-file.md#devicetypes标签)包含"2in1"且不包含"phone"时，系统判定其为PC应用。
* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](../harmonyos-references/arkts-apis-window-i.md#windowlimits11)约束。

## 分屏

分屏一般用于两个应用长时间并行使用的场景。例如：边看购物攻略边浏览商品；边看视频边玩游戏；看学习类视频的同时做笔记等。

### 分屏的触发方式

* 分屏通过手势触发：应用全屏时，从屏幕底部向上滑至左上方热区，进入待分屏状态，点击桌面另一个支持分屏的应用图标或卡片，可形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/ut6q3emoTJyW4QvCqrTnlw/zh-cn_image_0000002806145420.png?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E4636B18DEBCE1B80832EF6E591750454310D2CB545268DA4D0274A8B3D6B39)
* 应用自主启动分屏：除了通过手势触发分屏之外，应用可以自主选择启动分屏，具体步骤可见[应用内分屏](multi-window-support.md#应用内分屏)。
* 侧边Dock栏触发：长按Dock栏中的应用图标并拖出，和前台支持分屏的全屏应用形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/d57YOHW_Srq8FOXDot0CcQ/zh-cn_image_0000002834385177.png?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5AC1CC5E5C010433B20EA1FE09A1F0044A28F0C145E8D6F704C9D18D5E70CAE)
* 悬浮窗切分屏：按住悬浮窗顶部横条，拖到相应热区，悬浮窗和前台全屏应用形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/oGbWxrUjS5uMWxgrUeKT7g/zh-cn_image_0000002805985486.png?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B80BEFBD88A9C7D54DD20D75BE3E725635019E994DAE3172E5AA4AF903F77E4)

### 适配注意事项

* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](../harmonyos-references/arkts-apis-window-i.md#windowlimits11)约束。

## 全景多窗

从HarmonyOS 5.0.1开始，折叠机、部分Tablet设备支持全景多窗。

全景多窗旨在帮助用户在折叠机设备展开态时高效处理多个任务。通过全景多窗，用户可以突破物理屏幕的围墙，实现在同一屏幕上同时运行多个应用，并在这些应用之间快速切换。

全景多窗在折叠机设备上最多可支持三个窗口同时运行（部分Tablet设备最多可支持四个窗口）。

### 全景多窗的样式

目前全景多窗在双折叠设备上支持小窗口与大窗口两个档位显示，在三折叠与Tablet设备上支持小窗口、中窗口、大窗口三个档位显示，且窗口的档位与位置支持调节。

* 双折叠设备全景多窗窗口档位及窗口宽高比：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/4bcaoASBRSyT3HxcFnD5EA/zh-cn_image_0000002834465171.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5DF904063B665FF648E073AE76B7CC7B6B6E541EB42D5FB0FA011F79888E862)
* 三折叠与Tablet设备全景多窗窗口档位及窗口宽高比：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/cl0xY_4FRdCiT4uF67sozQ/zh-cn_image_0000002806145422.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E9AC740B7E1E956885FBCA2A3BC709BE0A63E92A50FD33A88FE163AF5781D7B)
* 窗口状态分为平铺和侧身两种状态：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/g1HSKVEWTcmoj5VJLL-F4g/zh-cn_image_0000002834385179.png?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC4CAA04F3683C37089E7E5BE72E1F17B40FAE63312077816D2C0FCC9227D333)

### 全景多窗的进入方式

* 全景多窗通过手势触发：

  应用全屏时，从屏幕底部向上滑至上方中间热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/qFrNOiM8Tc2LwMOldDJcVg/zh-cn_image_0000002805985488.png?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=A561DDCC666EA3D42F8A0EBCAB9145E90D5B84B585900C46C7FCF51D55038D54)

  应用分屏时，从屏幕底部向上滑至上方中间热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/NjDp_np8SoSuQrBupdAJhA/zh-cn_image_0000002834465173.png?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFAB9E88D6E3311A68AE417D4587E48C6A00C3C914742240901166107B6D6D7F)

  应用分屏时，从屏幕底部向上滑至左上方热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成三小窗全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/OYhPIaFURWesH8EWn6TD4g/zh-cn_image_0000002806145424.png?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCA01ED562490072CC6BEF14B17BC732FC4377A6401FC187710E5EC97159598B)
* 全景多窗通过顶部横条触发：

  应用全屏时，点击全屏应用顶部横条，选择“全景多窗”，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/A3UvPvpwS5y5D99pw36NMA/zh-cn_image_0000002834385181.png?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=56BDB68104525D70231EC1A727A52D99C99442F097FD6A989E41255FA4451A7E)

  应用分屏时，点击分屏应用顶部横条，选择“增加窗口”，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/NgNaS5nHQO-ssIoMt42DJQ/zh-cn_image_0000002805985490.png?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=372B734101AA88E84E5E2AB57374006E23CC2AE6130BBBC2F96B71DCE06E5674)
* 全景多窗通过分屏拖拽触发：应用分屏时，调节分屏比例到相应热区，进入全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/lJ6Z8XVWTvms1TCTOTsaCQ/zh-cn_image_0000002834465175.png?HW-CC-KV=V1&HW-CC-Date=20261215T145710Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6734A8868A9909E7A71DEF84FD038A4E346F8B85A7B6A12CEA8B1D23FC1DD75)

### 适配注意事项

* 全景多窗侧身窗口为不可见窗口，可以通过监听[on('windowVisibilityChange')](../harmonyos-references/arkts-apis-window-window.md#onwindowvisibilitychange11)感知应用是否处于侧身。
* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](../harmonyos-references/arkts-apis-window-i.md#windowlimits11)约束。
* 在Tablet设备上，全景多窗不支持模拟器。
