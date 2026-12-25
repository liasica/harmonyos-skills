---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/multi-window-intro
title: 智慧多窗简介
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > 窗口管理 > 窗口模式 > 智慧多窗应用开发指导 > 智慧多窗简介
category: harmonyos-guides
scraped_at: 2026-12-25T07:59:29+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:49d3fa74036c5e6572c30d85a59881e37a8bf738d274e636f75205c2a0920aa9
---

智慧多窗是一种多任务处理解决方案，它允许用户在同一时间、同一屏幕上以悬浮窗、分屏或全景多窗的方式同时运行多个应用窗口。在智慧多窗的显示模式下，用户可以根据自己的需求，合理安排应用窗口的位置和大小。

## 悬浮窗

悬浮窗是一种在设备屏幕上悬浮的非全屏应用窗口。一般用于在已有全屏任务运行的基础上，临时处理另一个任务，或短时间多任务并行使用。如浏览网页的同时回复消息。

针对手机，一个屏幕内最多支持显示一个悬浮窗；在折叠屏手机展开态、平板类设备上，一个屏幕内最多支持显示两个悬浮窗。在超出悬浮窗显示最大个数限制时，打开新的悬浮窗会替换未操作时长最久的悬浮窗。

### 悬浮窗的类型

**悬浮窗的常见类型主要分为如下两种：**

* 竖向悬浮窗：一般用于新闻资讯、社交以及购物类应用等场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/HO7F6cQ5R4qCORl0yC9bsg/zh-cn_image_0000002840744949.png?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D806E501A46CF9D4BC23D2F53732B8C716886441C29F472F58D42B450F950F6)
* 横向悬浮窗：主要用于横向游戏和视频全屏播放的场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/4gtWvPa4R2KMlrglyUVsXA/zh-cn_image_0000002840624957.jpg?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBE517D69D66B2504CE32803FB8857B0A893D1D13A233C9209F7F4CF9A46C274)

### 悬浮窗的触发及恢复方式

**悬浮窗的触发方式有以下几种：**

* 手势触发：应用全屏时从屏幕底部向上滑至右上方热区，松手后可开启悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/N85OqPnYRjOR_cgi5A74zg/zh-cn_image_0000002812585104.jpg?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C52CCE056CBFE8C41A72BB8EF58A826B90A64C50132B9F836CC457D05F90F7E)
* 通知消息下拉触发：在系统接收到通知消息未收起时，可直接下拉此通知消息开启悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/tg177RHkQSqEB1Zz6ezj-g/zh-cn_image_0000002812745106.png?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=C88E409EF27F710A09206166CE53E63301D2BB1D5B05B8541355BA049A20A441)
* 侧边Dock触发：侧滑调出侧边Dock栏，点击Dock上的应用，支持悬浮窗的应用以悬浮窗模式开启。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/hi29ilSMQfa_Eim3SU1z5A/zh-cn_image_0000002840744951.png?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B4D2D35A9B6EAD929F04B8956CD74D17E012139DAF576F276CF411A8DB7BD3E)
* 分屏切换悬浮窗，支持以下两种方式：

  + 分屏时，按住分屏应用顶部横条，拖拽到相应的热区，应用从分屏切换到悬浮窗模式。
  + 分屏时，点击顶部横条显示菜单，点击切换悬浮窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/sn6ijhLASzCEQq-78XjRvw/zh-cn_image_0000002840624959.png?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE04586E021415AAB332C1052054FAC835B36563E90E4FB77355DBE1AA49021E)

**悬浮窗的恢复方式主要有以下两种：**

* 多任务中心中恢复：对于已开启悬浮窗模式的应用，在进入多任务中心时，悬浮窗应用同全屏应用一起显示在多任务中心，用户选择点击悬浮窗应用卡片时可恢复悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/81l9EzD6SzWeII-JmfJmsA/zh-cn_image_0000002812585106.png?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=E57D5F94C54BE8944385649092D95C40FB6CA166B4171E3CF308A9B123C7BBA1)
* 侧边条恢复：对于已开启悬浮窗模式的应用，其最小化后会暂存在屏幕上的侧边条中，点击或者长按侧边条可展开任务选择界面，选择点击侧边条中悬浮窗应用卡片时可恢复悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/ue4PshSnT_GMQRWjQ-h-xw/zh-cn_image_0000002812745108.png?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=22AE82CDF32AD3319B471C1D5A2098BED28F5710C81BB3522755E3B61764DD20)

### 适配注意事项

* 针对在Tablet设备上运行的PC应用，不支持悬浮窗。

  当应用[module.json5配置文件](../doccenter-getting-started/module-configuration-file.md)中的设备类型[deviceTypes标签](module-configuration-file.md#devicetypes标签)包含"2in1"且不包含"phone"时，系统判定其为PC应用。
* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](../harmonyos-references/arkts-apis-window-i.md#windowlimits11)约束。

## 分屏

分屏一般用于两个应用长时间并行使用的场景。例如：边看购物攻略边浏览商品；边看视频边玩游戏；看学习类视频的同时做笔记等。

### 分屏的触发方式

* 分屏通过手势触发：应用全屏时，从屏幕底部向上滑至左上方热区，进入待分屏状态，点击桌面另一个支持分屏的应用图标或卡片，可形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/la7SzyYqR4eEBaE0GFXOgQ/zh-cn_image_0000002840744953.png?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=43CBE536974DFD00B217595B956B908DF78F70EC5BA761E6A5E6303CC455929A)
* 应用自主启动分屏：除了通过手势触发分屏之外，应用可以自主选择启动分屏，具体步骤可见[应用内分屏](multi-window-support.md#应用内分屏)。
* 侧边Dock栏触发：长按Dock栏中的应用图标并拖出，和前台支持分屏的全屏应用形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/EFnnHRUZRbGmHvFrD6H6wQ/zh-cn_image_0000002840624961.png?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1C5B57EF80142234CCF4E10965B855E12C64DCFD5C1DE4F35FBE3E730497AE4)
* 悬浮窗切分屏：按住悬浮窗顶部横条，拖到相应热区，悬浮窗和前台全屏应用形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/MKNi0k_lSXuqpOoCTL2eVw/zh-cn_image_0000002812585108.png?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9397F11BEF8EBD51769F9768B66098D609F0544A1CC42CD4D5DE7361D94E7D9)

### 适配注意事项

* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](../harmonyos-references/arkts-apis-window-i.md#windowlimits11)约束。

## 全景多窗

从HarmonyOS 5.0.1开始，折叠机、部分Tablet设备支持全景多窗。

全景多窗旨在帮助用户在折叠机设备展开态时高效处理多个任务。通过全景多窗，用户可以突破物理屏幕的围墙，实现在同一屏幕上同时运行多个应用，并在这些应用之间快速切换。

全景多窗在折叠机设备上最多可支持三个窗口同时运行（部分Tablet设备最多可支持四个窗口）。

### 全景多窗的样式

目前全景多窗在双折叠设备上支持小窗口与大窗口两个档位显示，在三折叠与Tablet设备上支持小窗口、中窗口、大窗口三个档位显示，且窗口的档位与位置支持调节。

* 双折叠设备全景多窗窗口档位及窗口宽高比：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/gdcNtMixSE2aUcVSYB_gKg/zh-cn_image_0000002812745110.jpg?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=61A64BD2FB8555BC074B41E0D2A90D568B22AE11FFD5F679F64927D3D43111E7)
* 三折叠与Tablet设备全景多窗窗口档位及窗口宽高比：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/zg1aBYgpTk-U2AcunNgzQQ/zh-cn_image_0000002840744955.jpg?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=925B96BC4058DC0E67DBF98145ED9CA593A6929D988933A8F9DFB351AC879F7E)
* 窗口状态分为平铺和侧身两种状态：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/iJhhcW8gTYCZjUJ7gUxBaQ/zh-cn_image_0000002840624963.png?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=9290A77506C75349235347DBA841045747F5E34500A3CF39E57EA11E055FC6A0)

### 全景多窗的进入方式

* 全景多窗通过手势触发：

  应用全屏时，从屏幕底部向上滑至上方中间热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/iUKTbRMMQJC0CuZNDvCI7w/zh-cn_image_0000002812585110.png?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD7CF34704F7E7EC98D719ED600CAD7EFB4D7378C88A7F13BC4DEA201EC6D83B)

  应用分屏时，从屏幕底部向上滑至上方中间热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/TFTVS-PZQjitmTfGo589Yw/zh-cn_image_0000002812745112.png?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C7E9ABE4AEAB234E038777F552C7EC7807FAB2D6040E77892EA8410D237B9DE)

  应用分屏时，从屏幕底部向上滑至左上方热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成三小窗全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/4gC0bKoLSgCe1K5XJLoCJA/zh-cn_image_0000002840744957.png?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=1826E6B14A197E4B4B06CAAF7F61377B84FBC8C179621E0362C816862952C3D6)
* 全景多窗通过顶部横条触发：

  应用全屏时，点击全屏应用顶部横条，选择“全景多窗”，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/dSdiFWBKS4yHQbHS6M6MuA/zh-cn_image_0000002840624965.png?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=71A8DF90FC3950775FC8D0591143576022149BD66D5C0D7BB07361B1BBB4A4FF)

  应用分屏时，点击分屏应用顶部横条，选择“增加窗口”，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/Waw_SeIrRiSX0Dy1L6jffw/zh-cn_image_0000002812585112.png?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0FE2A692072208DBCFCADC1DF4F67617DA3D8C491DE113D4365AC076675BE3C)
* 全景多窗通过分屏拖拽触发：应用分屏时，调节分屏比例到相应热区，进入全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/k9qNzJedQYG-MKD3IfU_FQ/zh-cn_image_0000002812745114.png?HW-CC-KV=V1&HW-CC-Date=20261224T235929Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3E6331FB34D05614F1E3965CE0DD56D2282E737AC26F5CE1F1D84FF6BAB4055)

### 适配注意事项

* 全景多窗侧身窗口为不可见窗口，可以通过监听[on('windowVisibilityChange')](../harmonyos-references/arkts-apis-window-window.md#onwindowvisibilitychange11)感知应用是否处于侧身。
* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](../harmonyos-references/arkts-apis-window-i.md#windowlimits11)约束。
* 在Tablet设备上，全景多窗不支持模拟器。
