---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-log-postback
title: 日志收集和诊断数据
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 附录 > 日志收集和诊断数据
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:19+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:73260b14cd2953cd56b245e387489f72c4c0a34a0a211875f56dd9b9b79f11b5
---

若开发过程中遇到DevEco Studio卡顿、卡死或其他故障时，可通过如下两种方式回传日志信息，帮助DevEco Studio提升稳定性体验。

**说明** 

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

**方式一**

可点击**DevEco Studio** **Error**问题弹窗中的**Send Report**，点击**OK**后向DevEco Studio回传日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/yIdfgyRJTFygmyWDHwHXGw/zh-cn_image_0000002793023576.png?HW-CC-KV=V1&HW-CC-Date=20261201T092119Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F92270C0028A3A3E57B8FACC76F44172B171F4CE83AD4E03A80C02711C0B8B0)

**方式二**

1. 开发者需要开启数据采集功能，请在**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**）**> Appearance & Behavior > System Settings > Data Sharing**设置界面，勾选**Send usage statistics**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/NTxNWTqyTaq05WBfcg4jaA/zh-cn_image_0000002821823521.png?HW-CC-KV=V1&HW-CC-Date=20261201T092119Z&HW-CC-Expire=31536000000&HW-CC-Sign=5807F049C70744FA84884FAF56775BFC41D9B41BAA536DD6F9D0C5AA34CE9F2A)
2. 回传DevEco Studio日志信息。

   * 26.0.0及以上版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data**或点击工具窗口右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/mT33ZVD2RQihZirkYas7IQ/zh-cn_image_0000002792863598.png?HW-CC-KV=V1&HW-CC-Date=20261201T092119Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0A840FD5DB351767674C7E27EC7DE69E06D6EA8E16D92F429839DF581F161D1)Feedback按钮。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/fYADqcgZSnyNehcJZXxaIw/zh-cn_image_0000002793023568.png?HW-CC-KV=V1&HW-CC-Date=20261201T092119Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC3E6DC51503EFB17E135A5DE21140979DED1540EDDD2B3449E5DA63DBAF2BB3 "点击放大")
     2. 在**Problem Description**中填写问题描述，点击**Add**可上传图片或视频文件，点击**View Details**查看和选择要上传的.log文件。若需上传日志文件，请勾选**Upload DevEco Studio Logs。**点击**Submit**，向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/lDXi0v7cRG-HTYK65Ue95g/zh-cn_image_0000002792863612.png?HW-CC-KV=V1&HW-CC-Date=20261201T092119Z&HW-CC-Expire=31536000000&HW-CC-Sign=6634524F16A5BF2E0D0CA46093D2D885CF68EBF21BDD932F24DC4079BDAA4894)

        **说明** 

        附件和日志文件最大支持上传500MB的文件，且附件仅支持上传图片或视频文件。
   * 26.0.0以下版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data。**

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/TenaNzm9Sh6D53_YybmIOg/zh-cn_image_0000002793023572.png?HW-CC-KV=V1&HW-CC-Date=20261201T092119Z&HW-CC-Expire=31536000000&HW-CC-Sign=697AEB05345C358183B44A1C2AA88EC8A8EDFDF82D6E5FB74F791C5302D71D2F "点击放大")
     2. 选择.log文件后，点击**OK**向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/tfvEn7gQQL63DiGxYPs4OQ/zh-cn_image_0000002792863602.png?HW-CC-KV=V1&HW-CC-Date=20261201T092119Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD10430927A24B9DCC9EB667590E44310E1E157EC3191740460CEE56D01748C9 "点击放大")
