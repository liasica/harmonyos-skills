---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-log-postback
title: 日志收集和诊断数据
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 附录 > 日志收集和诊断数据
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:21+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:7d0d32ca47b6773b2f74515140cc283991087b6fef2878c1dc9c1cb11c37c2b8
---

若开发过程中遇到DevEco Studio卡顿、卡死或其他故障时，可通过如下两种方式回传日志信息，帮助DevEco Studio提升稳定性体验。

**说明** 

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

**方式一**

可点击**DevEco Studio** **Error**问题弹窗中的**Send Report**，点击**OK**后向DevEco Studio回传日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/ing_JIHbRQy2hNIXjdamJA/zh-cn_image_0000002793023576.png?HW-CC-KV=V1&HW-CC-Date=20261209T043920Z&HW-CC-Expire=31536000000&HW-CC-Sign=F81DF291E39E911E5823F83DD40C99EB280271E837016A1AED73FB1C3B3C3CB4)

**方式二**

1. 开发者需要开启数据采集功能，请在**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**）**> Appearance & Behavior > System Settings > Data Sharing**设置界面，勾选**Send usage statistics**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/JeJnr_y0Ta-qIQcEvf3Ovg/zh-cn_image_0000002821823521.png?HW-CC-KV=V1&HW-CC-Date=20261209T043920Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1720E4C5DFA42538CE8086B1B4B33251B99E1BB1A8157B6BE4BC3CC6DFD270F)
2. 回传DevEco Studio日志信息。

   * 26.0.0及以上版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data**或点击工具窗口右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/RpRtbzyjR6KimdZU350Z4w/zh-cn_image_0000002792863598.png?HW-CC-KV=V1&HW-CC-Date=20261209T043920Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E6F0E70FB78713CB7E79913B8E812F2A6607A5AB81BB52AAB4FBF196C5EE7D5)Feedback按钮。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/zNm8n3EtRiSiqQk5F9Lkrw/zh-cn_image_0000002793023568.png?HW-CC-KV=V1&HW-CC-Date=20261209T043920Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB9D4944F12D7F75A6609533BA78F830A5731E5002A7A05B00CB2276630F70D2 "单击放大")
     2. 在**Problem Description**中填写问题描述，点击**Add**可上传图片或视频文件，点击**View Details**查看和选择要上传的.log文件。若需上传日志文件，请勾选**Upload DevEco Studio Logs。**点击**Submit**，向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/BWWtRSV_RRWHzcTaK9ooYQ/zh-cn_image_0000002792863612.png?HW-CC-KV=V1&HW-CC-Date=20261209T043920Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D011D4F6803BC3CC4DEDA5CCF2613E1C2D1F660ABE276FE296533B6B5E8E9DA)

        **说明** 

        附件和日志文件最大支持上传500MB的文件，且附件仅支持上传图片或视频文件。
   * 26.0.0以下版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data。**

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/RcajORPtRnWPkNyzTQO__Q/zh-cn_image_0000002793023572.png?HW-CC-KV=V1&HW-CC-Date=20261209T043920Z&HW-CC-Expire=31536000000&HW-CC-Sign=15A509336892BE848C029955128C6D66D0A6DEFA9E5F8C3777299A0EF0C4E86C "单击放大")
     2. 选择.log文件后，点击**OK**向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/6sih4Z9jTm-c4RIVPPQEag/zh-cn_image_0000002792863602.png?HW-CC-KV=V1&HW-CC-Date=20261209T043920Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F1FECC4F6C6E7AAD697D9F114AC24CDAB702985BF9FF5FFABDDC1440EF3D7D3 "单击放大")
