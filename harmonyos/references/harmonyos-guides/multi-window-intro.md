---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/multi-window-intro
title: 智慧多窗简介
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > 窗口管理 > 窗口模式 > 智慧多窗应用开发指导 > 智慧多窗简介
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:39+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:9d09b1c0adb013ded9925fd9971675dc718171cdac1c972e534adcadeef63773
---

智慧多窗是一种多任务处理解决方案，它允许用户在同一时间、同一屏幕上以悬浮窗、分屏或全景多窗的方式同时运行多个应用窗口。在智慧多窗的显示模式下，用户可以根据自己的需求，合理安排应用窗口的位置和大小。

## 悬浮窗

悬浮窗是一种在设备屏幕上悬浮的非全屏应用窗口。一般用于在已有全屏任务运行的基础上，临时处理另一个任务，或短时间多任务并行使用。如浏览网页的同时回复消息。

针对手机，一个屏幕内最多支持显示一个悬浮窗；在折叠屏手机展开态、平板类设备上，一个屏幕内最多支持显示两个悬浮窗。在超出悬浮窗显示最大个数限制时，打开新的悬浮窗会替换未操作时长最久的悬浮窗。

### 悬浮窗的类型

**悬浮窗的常见类型主要分为如下两种：**

* 竖向悬浮窗：一般用于新闻资讯、社交以及购物类应用等场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/hUAFNLPQQviyi5R-RO0fTQ/zh-cn_image_0000002829707061.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C2A77337F52C81F0B66610C62BED4127A4002A2C2E5F728CA4E686F500477FC)
* 横向悬浮窗：主要用于横向游戏和视频全屏播放的场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/bK1LJ1PfQQ2SgaOg-Icmuw/zh-cn_image_0000002829747001.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=5914955942C1CBEE9802DE02D37A9D0A0262E1D8781404722483D8DD8229974B)

### 悬浮窗的触发及恢复方式

**悬浮窗的触发方式有以下几种：**

* 手势触发：应用全屏时从屏幕底部向上滑至右上方热区，松手后可开启悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/9MYvNocyQwqO0xvIVvh1IQ/zh-cn_image_0000002801307150.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=A970576D285E6F9F2BC10C7117C668F0A4D987177BD16C09CB21EAA96101F95C)
* 通知消息下拉触发：在系统接收到通知消息未收起时，可直接下拉此通知消息开启悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/opNyNJzJRqSozlfp5ksuKw/zh-cn_image_0000002801147204.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E07B6B8120C1CC2C1D252EDB4C433758204AE3A34AC4843F5E0F4394DA1EEC5)
* 侧边Dock触发：侧滑调出侧边Dock栏，点击Dock上的应用，支持悬浮窗的应用以悬浮窗模式开启。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/asMox5G4QTaM5Iz8jFJX2w/zh-cn_image_0000002829707063.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5BAF018066FFC87315E1C743AC68D36C4F08E87AE7C0D0DB3E89BC6DC3BA488)
* 分屏切换悬浮窗，支持以下两种方式：

  + 分屏时，按住分屏应用顶部横条，拖拽到相应的热区，应用从分屏切换到悬浮窗模式。
  + 分屏时，点击顶部横条显示菜单，点击切换悬浮窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/AORjFY6XToeslWC2HWkKzA/zh-cn_image_0000002829747003.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CA4334D99629C8B49B7A8B36FED5161E833875C9BECB9B8EB046BE690C2C8D0)

**悬浮窗的恢复方式主要有以下两种：**

* 多任务中心中恢复：对于已开启悬浮窗模式的应用，在进入多任务中心时，悬浮窗应用同全屏应用一起显示在多任务中心，用户选择点击悬浮窗应用卡片时可恢复悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/bTUt0JbYToG3eL9d1afRUQ/zh-cn_image_0000002801307152.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B92CD30A87222FBE6DC582BCF05061606A7424DF5A681D853EDEEC1DF5EB212)
* 侧边条恢复：对于已开启悬浮窗模式的应用，其最小化后会暂存在屏幕上的侧边条中，点击或者长按侧边条可展开任务选择界面，选择点击侧边条中悬浮窗应用卡片时可恢复悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/IXA-dI_dQgyb9MbZL6jeCQ/zh-cn_image_0000002801147206.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB9C09D3DEC9F1000E15673C99C24D9DE1B997516331726B181BB6A4637A0750)

### 适配注意事项

* 针对在Tablet设备上运行的PC应用，不支持悬浮窗。

  当应用[module.json5配置文件](../doccenter-getting-started/module-configuration-file.md)中的设备类型[deviceTypes标签](module-configuration-file.md#devicetypes标签)包含"2in1"且不包含"phone"时，系统判定其为PC应用。
* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](../harmonyos-references/arkts-apis-window-i.md#windowlimits11)约束。

## 分屏

分屏一般用于两个应用长时间并行使用的场景。例如：边看购物攻略边浏览商品；边看视频边玩游戏；看学习类视频的同时做笔记等。

### 分屏的触发方式

* 分屏通过手势触发：应用全屏时，从屏幕底部向上滑至左上方热区，进入待分屏状态，点击桌面另一个支持分屏的应用图标或卡片，可形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/KlG-nFuJTDWeMLc6201TgA/zh-cn_image_0000002829707065.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=01CEBB54207F7197A33D9F7DF52B5199C0A1D1397CB9C0FC0066D17177840184)
* 应用自主启动分屏：除了通过手势触发分屏之外，应用可以自主选择启动分屏，具体步骤可见[应用内分屏](multi-window-support.md#应用内分屏)。
* 侧边Dock栏触发：长按Dock栏中的应用图标并拖出，和前台支持分屏的全屏应用形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/E66BB6CYR5KVlHDqW7Dbgg/zh-cn_image_0000002829747005.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD9C9E61D10F40D44922E3B31C667D655F201D17651157572A1409F42BF9F8E5)
* 悬浮窗切分屏：按住悬浮窗顶部横条，拖到相应热区，悬浮窗和前台全屏应用形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/qyYcUJUVQS-vCTGZpYgXDQ/zh-cn_image_0000002801307154.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B64197B194B4F254C07C63937EE1233D24D754450941D04EBD394F0A9543C37)

### 适配注意事项

* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](../harmonyos-references/arkts-apis-window-i.md#windowlimits11)约束。

## 全景多窗

从HarmonyOS 5.0.1开始，折叠机、部分Tablet设备支持全景多窗。

全景多窗旨在帮助用户在折叠机设备展开态时高效处理多个任务。通过全景多窗，用户可以突破物理屏幕的围墙，实现在同一屏幕上同时运行多个应用，并在这些应用之间快速切换。

全景多窗在折叠机设备上最多可支持三个窗口同时运行（部分Tablet设备最多可支持四个窗口）。

### 全景多窗的样式

目前全景多窗在双折叠设备上支持小窗口与大窗口两个档位显示，在三折叠与Tablet设备上支持小窗口、中窗口、大窗口三个档位显示，且窗口的档位与位置支持调节。

* 双折叠设备全景多窗窗口档位及窗口宽高比：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/L913mu04TrCgDj3c-WoULA/zh-cn_image_0000002801147208.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F12157A02D1671C56045E5CD22F35D4DCD8549B627E3D30B184C61C58613A0E)
* 三折叠与Tablet设备全景多窗窗口档位及窗口宽高比：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/cI4sTA4xRJqnIvGCzLBSBQ/zh-cn_image_0000002829707067.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AB3FD1CEC7F7D8B221BACC6B6E60C81F6E2451EF53FE9CD814D79C2976E3390)
* 窗口状态分为平铺和侧身两种状态：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/4-GDN3hdRZOkjo8gxCU70w/zh-cn_image_0000002829747007.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=313AF52A1ADF01021FB49E7A0AB5A69FCF118E27CFFE69104BE5F4D3790E4819)

### 全景多窗的进入方式

* 全景多窗通过手势触发：

  应用全屏时，从屏幕底部向上滑至上方中间热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/ks5-foT3TQqz_Zri0Mr6uA/zh-cn_image_0000002801307156.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=F77DE30207BDCD7735D6311898C1E5F1CE5B39269EF8EC761176703C3EFBDC59)

  应用分屏时，从屏幕底部向上滑至上方中间热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/-IQV8G92R9-OFwtik89orQ/zh-cn_image_0000002801147210.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=A82A0D9E6DF5B54E1DA635527D509D3A94838408650B8EB18D78B41694ECA1BD)

  应用分屏时，从屏幕底部向上滑至左上方热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成三小窗全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/dIB-3H4uSdqAUKGaq8QSFA/zh-cn_image_0000002829707069.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AA30B2B609FCB4BCBC9FDC7343791B4DB8B8DD2D884EACF15F80DCD81EDC8FC)
* 全景多窗通过顶部横条触发：

  应用全屏时，点击全屏应用顶部横条，选择“全景多窗”，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/A0EsuxA8R1e6oYWMEVgAJA/zh-cn_image_0000002829747009.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=A354D2F1ADA759C48E20842064FBEFB974374E6C9D32ED72651686DF9D49A24F)

  应用分屏时，点击分屏应用顶部横条，选择“增加窗口”，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/4_eEbf9dRzidtlk__tm68w/zh-cn_image_0000002801307158.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=33658CC9695F638473802C114E6C29B47B566247AD91B66E3D72696AE50D4E76)
* 全景多窗通过分屏拖拽触发：应用分屏时，调节分屏比例到相应热区，进入全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/0GpN18ELSKKwKFIHScKdgg/zh-cn_image_0000002801147212.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=73162CA22C57AA5994971C701273F033D0CC2A81B8A9D2A756AA2C2B960C4FC6)

### 适配注意事项

* 全景多窗侧身窗口为不可见窗口，可以通过监听[on('windowVisibilityChange')](../harmonyos-references/arkts-apis-window-window.md#onwindowvisibilitychange11)感知应用是否处于侧身。
* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](../harmonyos-references/arkts-apis-window-i.md#windowlimits11)约束。
* 在Tablet设备上，全景多窗不支持模拟器。
