---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-software-install
title: 下载与安装DevEco Studio
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 下载与安装DevEco Studio
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:06+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:130ea10c7d565c3e377580b3987390a1e3724d63781e1b1866922bc13e723589
---

## 下载软件

请前往[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-studio)，登录华为账号后下载DevEco Studio，并根据下载中心页面**工具完整性**指导进行完整性校验。

DevEco Studio支持Windows和macOS系统，下面将针对两种操作系统的软件安装方式分别进行介绍。

## Windows环境

### 运行环境要求

为保证DevEco Studio正常运行，建议电脑配置满足如下要求：

* 操作系统：Windows10 64位、Windows11 64位
* 内存：16GB及以上
* 硬盘：100GB及以上
* 分辨率：1280\*800像素及以上

### 安装DevEco Studio

1. 下载并解压完成后，双击下载的“deveco-studio-xxxx.exe”，进入DevEco Studio安装向导。在如下界面选择安装路径，默认安装于C:\Program Files路径下，也可以单击**浏览（B）...**指定其他安装路径，然后单击**下一步**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/XNc7-lvYQIuXyLl20t-PCw/zh-cn_image_0000002821822763.png?HW-CC-KV=V1&HW-CC-Date=20261209T043906Z&HW-CC-Expire=31536000000&HW-CC-Sign=853ABEF93522E872F529EB2156598803842211370ECDE8685C2C4361A0DD585F)
2. 在如下安装选项界面勾选**DevEco Studio**后，单击**下一步**，直至安装完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/6cZL-S0iQU-1kl6Bm4TApw/zh-cn_image_0000002793022816.png?HW-CC-KV=V1&HW-CC-Date=20261209T043906Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD504598EB99A34B9B52950B6AEE1487ADB01FBAED7EE0E5F163831E253BE9DC)
3. 单击**Finish**完成安装。安装完成后，如有需要请根据[配置代理](ide-environment-config.md)，检查和配置开发环境。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/kmhvVOTSS8yr8c6d4Zfqpw/zh-cn_image_0000002821742753.png?HW-CC-KV=V1&HW-CC-Date=20261209T043906Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDB6A4E6A4F98D15BBC792C759F5128AAF3BB60F6B60C47F34EF9887302FF293)

   **说明** 

   * DevEco Studio提供开箱即用的开发体验，将HarmonyOS SDK、Node.js、Hvigor、OHPM、模拟器平台等进行合一打包，简化DevEco Studio安装配置流程。
   * HarmonyOS SDK已嵌入DevEco Studio中，无需额外下载配置。HarmonyOS SDK可以在DevEco Studio安装位置下DevEco Studio\sdk目录中查看。如需进行OpenHarmony应用开发，可通过File > Settings > OpenHarmony SDK页签下载OpenHarmony SDK。
   * 首次运行DevEco Studio时，若出现**Import DevEco Studio Settings**弹窗，请选择**Do not import settings**后单击**OK**。

## macOS环境

### 运行环境要求

为保证DevEco Studio正常运行，建议电脑配置满足如下要求：

* 操作系统：macOS(X86) 11/12/13/14/15/26、 macOS(ARM) 12/13/14/15/26
* 内存：8GB及以上
* 硬盘：100GB及以上
* 分辨率：1280\*800像素及以上

### 安装DevEco Studio

1. 在安装界面中，将“**DevEco-Studio.app**”拖拽到“**Applications**”中，等待安装完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/M3i4h8nbQiyNPFqFAtUOhQ/zh-cn_image_0000002821822759.png?HW-CC-KV=V1&HW-CC-Date=20261209T043906Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D753C71E2A3B7D38E37D8429BB01E218D50820A2BF37FED45A31BA8B3127AAE "单击放大")
2. 安装完成后，如有需要请根据[配置代理](ide-environment-config.md)，检查和配置开发环境。

   **说明** 

   * DevEco Studio提供开箱即用的开发体验，将HarmonyOS SDK、Node.js、Hvigor、OHPM、模拟器平台等进行合一打包，简化DevEco Studio安装配置流程。
   * HarmonyOS SDK已嵌入DevEco Studio中，无需额外下载配置。HarmonyOS SDK可以在DevEco Studio安装位置下DevEco Studio\sdk目录中查看。如需进行OpenHarmony应用开发，可通过DevEco Studio > Preferences/Settings **>** OpenHarmony SDK页签下载OpenHarmony SDK。

## 诊断开发环境

DevEco Studio提供开发环境诊断功能，帮助您检查开发环境是否完备。您可以在欢迎页面单击**Diagnose**进行诊断。如果您已经打开了工程开发界面，也可以在菜单栏单击**Help > Diagnostic Tools > Diagnose Development Environment**进行诊断。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/WwGmHwU-RpeQpkHzFDHEKA/zh-cn_image_0000002821742759.png?HW-CC-KV=V1&HW-CC-Date=20261209T043906Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C53DF254F0594A53B53DA366560D573D82CE638CA7FBE011FEDB94DF03267C7)

DevEco Studio开发环境诊断项包括电脑的配置、网络的连通情况、依赖的工具是否安装等。如果检测结果为未通过，请根据检查项的描述和修复建议进行处理。

## 启用中文化插件

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

* 从DevEco Studio 6.0.0 Beta1版本开始，中文化插件默认启用。如需切换为中文显示效果，在菜单栏进入**File > Settings...**（macOS为**DevEco Studio > Preferences/Settings** ） **> Appearance & Behavior > System Settings** > **Language**，语言选择**Chinese**并点击**Apply**，在弹窗中点击**Restart**重启即可完成语言切换。若语言选择时未找到Chinese，请按照[之前版本操作](ide-software-install.md#li1956431816322)启用插件后，再选择。

  **说明** 

  从DevEco Studio 6.1.0 Beta1版本开始，语言选择时**Chinese**变更为**Chinese(Simplified)**简体中文。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/ECmicBDuSly7WozPfzdGMw/zh-cn_image_0000002792862844.png?HW-CC-KV=V1&HW-CC-Date=20261209T043906Z&HW-CC-Expire=31536000000&HW-CC-Sign=282073EE76E40D0503F91C5580415561A91CB7E06C9F56F987657B5F765FB2C2)

* 若使用DevEco Studio 6.0.0 Beta1以下版本，请在菜单栏进入**File > Settings** （macOS为**DevEco Studio > Preferences****/Settings** ）**> Plugins**，选择**Installed**页签，在搜索框输入“Chinese”，搜索结果里将出现**Chinese(Simplified)**，在右侧单击**Enable**，点击**OK**，在弹窗中单击**Restart**，重启DevEco Studio后即可生效。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/uj-HzcafRGmxn9dgrU0HsA/zh-cn_image_0000002792862846.png?HW-CC-KV=V1&HW-CC-Date=20261209T043906Z&HW-CC-Expire=31536000000&HW-CC-Sign=72ADBEE5654314B794E98B1B8124A1216778A2D015B0EBC83D3C0BF830494149)
