---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-codegenie
title: 工具概述
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 工具概述
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:55+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:cfcbb8e87ef2bd1ecaf1a01d93c734404f24b48c73a9918aa9fc873fe8927f5f
---

DevEco CodeGenie是DevEco Studio AI辅助编程工具，支持智能问答、代码生成、页面生成、万能卡片生成、单元测试用例生成、代码智能解读、编译报错智能分析、智慧调优、应用UI生成、意图装饰器生成、小艺智能体创建、自定义Agent等能力，帮助开发者更高效地开发应用。

## 使用方式

在DevEco Studio右侧边栏点击**CodeGenie**，26.0.0 Beta1之前版本，可直接进入CodeGenie问答界面；从26.0.0 Beta1版本开始，进入CodeGenie后界面如下图显示，点击**View Installation Guide**可查看DevEco Code的具体操作指导，点击**Continue with CodeGenie**可进入CodeGenie问答界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/1oa24VlwST27fjKtusOTLQ/zh-cn_image_0000002821743837.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=1324D2898418FF317FB11A5700ED0FD3B0CADB6AE469855FCAF3640642E47C1F "单击放大")

进入CodeGenie问答界面后，若未登录点击**Sign in**，跳转至华为账号登录页面。授权登录完成后返回DevEco Studio，提示登录成功后点击**Agree**，同意隐私安全政策及使用条款后开始体验。

若需使用最新版本的CodeGenie，可通过[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-codegenie)获取并使用相关功能，具体请参考[插件获取及安装](ide-codegenie.md#section18337533718)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/qmCrDclzR4Srvlat5Ek9jA/zh-cn_image_0000002792863936.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DC1269089E332397173942494681305515D348443448D8539EDD54A6DE3F56D)

**说明** 

* 若已经安装DevEco Code，打开CodeGenie后直接进入CodeGenie问答界面。
* 支持通过快捷键**Alt****/Option+U**，进入或隐藏CodeGenie问答界面。

## 插件获取及安装

若在历史版本的DevEco Studio中使用最新版本的CodeGenie，可通过[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-codegenie)获取最新的CodeGenie插件版本，并根据下载中心页面**工具完整性**指导进行完整性校验。插件安装包的存放路径不能包含中文字符。

下载完成后，插件安装包**无需解压**，依照下方步骤进行安装：

1. 在DevEco Studio菜单栏，点击**File > Settings**（macOS为**DevEco Studio > Preferences****/****Settings**）**> Plugins**，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/gcmcXi4HSKSEDF8aHOEtkA/zh-cn_image_0000002793023888.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BD334D5A8E070F2AEE4884C17041910045FC73727EA2CAA88A34F6CC9C29989) **> Install Plugin from Disk…**安装本地插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/c8MwEcHJRruFKtALYgrHnA/zh-cn_image_0000002821743835.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=129976D42EF38E61F334D5123C1E8C9281B015DE32F18E15737941B7F96A9C34)
2. 在弹出的文件选择窗口中，选择**未解压的插件****包**的存放位置，点击**OK**确认安装插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/mcp__fzgTEmOXbwOd3Be8Q/zh-cn_image_0000002792863934.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAD6F83C72C7A649C66C2BAA22F0D179A86DF5708593BC2373D1DD3836794D08)
3. 点击**Restart IDE**，重新启动DevEco Studio。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/rVXCviAeSrmmCTxzKlUEOw/zh-cn_image_0000002821823841.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=2452CB6EE17F28866E929177FE89D05BE9D246F7078487C1652E8DA91CDBE954)
4. 在DevEco Studio右侧边栏点击**CodeGenie**，完成登录并开始体验。

**说明** 

进入**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> CodeGenie****> General**页面，勾选**Auto Update**，可以自动升级插件配置。

若管理台配置的插件可以静默升级，且系统检测到插件需要更新时，插件会自动升级；不勾选时会有弹框提示用户手动升级。若管理台配置的插件不支持静默升级，均有弹框提示用户手动升级。
