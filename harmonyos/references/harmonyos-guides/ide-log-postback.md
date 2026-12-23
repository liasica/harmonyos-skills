---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-log-postback
title: 日志收集和诊断数据
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 附录 > 日志收集和诊断数据
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:46+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:0bedc137ce268d988ee6eadae3051491b36e42600f05a3e95dc5226538c6d4ec
---

若开发过程中遇到DevEco Studio卡顿、卡死或其他故障时，可通过如下两种方式回传日志信息，帮助DevEco Studio提升稳定性体验。

**说明** 

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

**方式一**

可点击**DevEco Studio** **Error**问题弹窗中的**Send Report**，点击**OK**后向DevEco Studio回传日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/ejKekTrwR6mEKNg_23Uq1A/zh-cn_image_0000002838711903.png?HW-CC-KV=V1&HW-CC-Date=20261223T001546Z&HW-CC-Expire=31536000000&HW-CC-Sign=07B09181EAEC5C0B155841B6A2F1A91912709890DCB38AFA7CA43E20C8551CD1)

**方式二**

1. 开发者需要开启数据采集功能，请在**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**）**> Appearance & Behavior > System Settings > Data Sharing**设置界面，勾选**Send usage statistics**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/ZVK1ZEQvQeS3xqlIqlsgAw/zh-cn_image_0000002838591889.png?HW-CC-KV=V1&HW-CC-Date=20261223T001546Z&HW-CC-Expire=31536000000&HW-CC-Sign=C49059832348579638351559D06F04E73998EFA084B776E14767CF43DE2AB672)
2. 回传DevEco Studio日志信息。

   * 26.0.0及以上版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data**或点击工具窗口右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/Ac2GtcQwTl-jaTnLv2HnLw/zh-cn_image_0000002810591968.png?HW-CC-KV=V1&HW-CC-Date=20261223T001546Z&HW-CC-Expire=31536000000&HW-CC-Sign=045CEE55A61DC1B7F4909B1ED34A2B68F5D3EACDC0566D7345F55BF311C9EE70)Feedback按钮。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/F9Z4cJnVTrGzpnViJaHnZQ/zh-cn_image_0000002810431972.png?HW-CC-KV=V1&HW-CC-Date=20261223T001546Z&HW-CC-Expire=31536000000&HW-CC-Sign=C337796961E79945D01BD2C4E549E507B1CED290D2AE466E69D890E032D1681E "单击放大")
     2. 在**Problem Description**中填写问题描述，点击**Add**可上传图片或视频文件，点击**View Details**查看和选择要上传的.log文件。若需上传日志文件，请勾选**Upload DevEco Studio Logs。**点击**Submit**，向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/pLfr2B_2SuGmI6fNFRHBqQ/zh-cn_image_0000002838711909.png?HW-CC-KV=V1&HW-CC-Date=20261223T001546Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9DE70BDD92C5A27769A2CB134B3A6050016327BC9FAA5EC48108CDFB780723A)

        **说明** 

        附件和日志文件最大支持上传500MB的文件，且附件仅支持上传图片或视频文件。
   * 26.0.0以下版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data。**

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/aW933kR7R3aYy7Ifs5JqRg/zh-cn_image_0000002810591974.png?HW-CC-KV=V1&HW-CC-Date=20261223T001546Z&HW-CC-Expire=31536000000&HW-CC-Sign=490026EBBC52F10C9FA096DFE474F025486F815DD8D5B31E5DB9874F43541AAE "单击放大")
     2. 选择.log文件后，点击**OK**向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/sSsoh6cqQL6V69tCohWJag/zh-cn_image_0000002810431978.png?HW-CC-KV=V1&HW-CC-Date=20261223T001546Z&HW-CC-Expire=31536000000&HW-CC-Sign=385F9CCB8DAB1597D40AF8B71462EF2F657C82A046173CC9C3015C2E565B6BE2 "单击放大")
