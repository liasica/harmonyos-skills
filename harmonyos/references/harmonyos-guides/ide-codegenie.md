---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-codegenie
title: 工具概述
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 工具概述
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:27+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:6a1adbe95a25f119aa02bca569c394b5806e59d976ff6bbe846139fbfb9aec80
---

DevEco CodeGenie是DevEco Studio AI辅助编程工具，支持智能问答、代码生成、页面生成、万能卡片生成、单元测试用例生成、代码智能解读、编译报错智能分析、智慧调优、应用UI生成、意图装饰器生成、小艺智能体创建、自定义Agent等能力，帮助开发者更高效地开发应用。

## 使用方式

在DevEco Studio右侧边栏点击**CodeGenie**，26.0.0 Beta1之前版本，可直接进入CodeGenie问答界面；从26.0.0 Beta1版本开始，进入CodeGenie后界面如下图显示，点击**View Installation Guide**可查看DevEco Code的具体操作指导，点击**Continue with CodeGenie**可进入CodeGenie问答界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/RNNsQ3ZURBmhaCja2-t-NQ/zh-cn_image_0000002821743837.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=02D8A04CAA9D511ECF916D41DB9D0C5921C271A26193896814C356CBC2A53907 "单击放大")

进入CodeGenie问答界面后，若未登录点击**Sign in**，跳转至华为账号登录页面。授权登录完成后返回DevEco Studio，提示登录成功后点击**Agree**，同意隐私安全政策及使用条款后开始体验。

若需使用最新版本的CodeGenie，可通过[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-codegenie)获取并使用相关功能，具体请参考[插件获取及安装](ide-codegenie.md#section18337533718)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/YuFmxaJ1TCmQh_udhwOU3Q/zh-cn_image_0000002792863936.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D82E4832A772483F624D1753564818F0B7327921661BDD9D6822E61819FC826)

**说明** 

* 若已经安装DevEco Code，打开CodeGenie后直接进入CodeGenie问答界面。
* 支持通过快捷键**Alt****/Option+U**，进入或隐藏CodeGenie问答界面。

## 插件获取及安装

若在历史版本的DevEco Studio中使用最新版本的CodeGenie，可通过[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-codegenie)获取最新的CodeGenie插件版本，并根据下载中心页面**工具完整性**指导进行完整性校验。插件安装包的存放路径不能包含中文字符。

下载完成后，插件安装包**无需解压**，依照下方步骤进行安装：

1. 在DevEco Studio菜单栏，点击**File > Settings**（macOS为**DevEco Studio > Preferences****/****Settings**）**> Plugins**，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/I5IXLosbSDGY41G-czR-JA/zh-cn_image_0000002793023888.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EDBE67BB487F9958708BFCBE215FA842CD26161C07B32FBD2BACE80313B8EAB) **> Install Plugin from Disk…**安装本地插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/hETTlSIlTSC7tJNeZxWp_g/zh-cn_image_0000002821743835.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=097770B93590F1F68BF7EE448BC24B1AC8F29E8819DC395EEDD525D677EA124C)
2. 在弹出的文件选择窗口中，选择**未解压的插件****包**的存放位置，点击**OK**确认安装插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/x-qnxoA0QxihfAHjx3-PRg/zh-cn_image_0000002792863934.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=71923665F48404543EDC87CB4695FF5FAC0724A36BC64B58B0BCD3FF3D7AA91E)
3. 点击**Restart IDE**，重新启动DevEco Studio。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/byfJjB9QSleSqnQ5AWPejw/zh-cn_image_0000002821823841.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=40ADD6388769E1BAE457EEE9E08611CAE4023CE4CE8188C85E5F8E0E52EAED5E)
4. 在DevEco Studio右侧边栏点击**CodeGenie**，完成登录并开始体验。

**说明** 

进入**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> CodeGenie****> General**页面，勾选**Auto Update**，可以自动升级插件配置。

若管理台配置的插件可以静默升级，且系统检测到插件需要更新时，插件会自动升级；不勾选时会有弹框提示用户手动升级。若管理台配置的插件不支持静默升级，均有弹框提示用户手动升级。
