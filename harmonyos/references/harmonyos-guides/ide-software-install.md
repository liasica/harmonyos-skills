---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-software-install
title: 下载与安装DevEco Studio
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 下载与安装DevEco Studio
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:35+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:8dfea3f8fac31cc9d975b7b00a9af6cc8a7fbe66c5ac078f60686f8150a65b0d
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/QI1WIlgUTSSipOgsX50hHQ/zh-cn_image_0000002821822763.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=30D5F3D9DBB4BE483632BE54B672594E4FAF7FB757C90628373BE4FD821FF07D)
2. 在如下安装选项界面勾选**DevEco Studio**后，单击**下一步**，直至安装完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/1_Uuim7fShyR1WtJLKnWQA/zh-cn_image_0000002793022816.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=37747CCC4E371F36890C94D5C06E1D22A1EF7AB972D6F1FE481F0B51032147E7)
3. 单击**Finish**完成安装。安装完成后，如有需要请根据[配置代理](ide-environment-config.md)，检查和配置开发环境。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/0WFPTtM3RzSRKLhCV8T50Q/zh-cn_image_0000002821742753.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3EE16F46A526A8D524D2B62263DFC2A204415B6A917D71A8FBC6F4AF0916A80)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/dF6dURM7SdGe_c1bEZlVwA/zh-cn_image_0000002821822759.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=606E9E1E22C8BFD45643EBFF1A1B1957B200910C667EA5C06BA9F232ABF0BEB5 "单击放大")
2. 安装完成后，如有需要请根据[配置代理](ide-environment-config.md)，检查和配置开发环境。

   **说明** 

   * DevEco Studio提供开箱即用的开发体验，将HarmonyOS SDK、Node.js、Hvigor、OHPM、模拟器平台等进行合一打包，简化DevEco Studio安装配置流程。
   * HarmonyOS SDK已嵌入DevEco Studio中，无需额外下载配置。HarmonyOS SDK可以在DevEco Studio安装位置下DevEco Studio\sdk目录中查看。如需进行OpenHarmony应用开发，可通过DevEco Studio > Preferences/Settings **>** OpenHarmony SDK页签下载OpenHarmony SDK。

## 诊断开发环境

DevEco Studio提供开发环境诊断功能，帮助您检查开发环境是否完备。您可以在欢迎页面单击**Diagnose**进行诊断。如果您已经打开了工程开发界面，也可以在菜单栏单击**Help > Diagnostic Tools > Diagnose Development Environment**进行诊断。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/__NHaIWRSFuAvITqaJeg1Q/zh-cn_image_0000002821742759.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDF0F4FBFB5BACF917FBDF2719AB8D038256E4DB31DC8DCE903FC5C0B1F900B7)

DevEco Studio开发环境诊断项包括电脑的配置、网络的连通情况、依赖的工具是否安装等。如果检测结果为未通过，请根据检查项的描述和修复建议进行处理。

## 启用中文化插件

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

* 从DevEco Studio 6.0.0 Beta1版本开始，中文化插件默认启用。如需切换为中文显示效果，在菜单栏进入**File > Settings...**（macOS为**DevEco Studio > Preferences/Settings** ） **> Appearance & Behavior > System Settings** > **Language**，语言选择**Chinese**并点击**Apply**，在弹窗中点击**Restart**重启即可完成语言切换。若语言选择时未找到Chinese，请按照[之前版本操作](ide-software-install.md#li1956431816322)启用插件后，再选择。

  **说明** 

  从DevEco Studio 6.1.0 Beta1版本开始，语言选择时**Chinese**变更为**Chinese(Simplified)**简体中文。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/tSe2kgzoQsKaH5HVGRadtw/zh-cn_image_0000002792862844.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=175C78A60821AC92B9E226B92F2FDAF73492D6382C06132AF70C1834B6275ED8)

* 若使用DevEco Studio 6.0.0 Beta1以下版本，请在菜单栏进入**File > Settings** （macOS为**DevEco Studio > Preferences****/Settings** ）**> Plugins**，选择**Installed**页签，在搜索框输入“Chinese”，搜索结果里将出现**Chinese(Simplified)**，在右侧单击**Enable**，点击**OK**，在弹窗中单击**Restart**，重启DevEco Studio后即可生效。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/EFnVLo9FQlSX2P8SwuAk9A/zh-cn_image_0000002792862846.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=427628E91FE5C7E559A0976AFC76434F6115072DD1C8304A098DCE467365F1AA)
