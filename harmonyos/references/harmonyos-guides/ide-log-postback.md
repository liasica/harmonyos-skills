---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-log-postback
title: 日志收集和诊断数据
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 附录 > 日志收集和诊断数据
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:39+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:a0c93e7f852a3ca70f83131df9f50770b0d7ce06d8d36b20f4dc275f36042f33
---

若开发过程中遇到DevEco Studio卡顿、卡死或其他故障时，可通过如下两种方式回传日志信息，帮助DevEco Studio提升稳定性体验。

**说明** 

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

**方式一**

可点击**DevEco Studio** **Error**问题弹窗中的**Send Report**，点击**OK**后向DevEco Studio回传日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/tHZF8-V-QueTt7vEVAwYcA/zh-cn_image_0000002793023576.png?HW-CC-KV=V1&HW-CC-Date=20261230T011639Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB61CD5B71AF1B5990025127CCEC56199C486215ABE68FC48AA7E28DE55B8740)

**方式二**

1. 开发者需要开启数据采集功能，请在**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**）**> Appearance & Behavior > System Settings > Data Sharing**设置界面，勾选**Send usage statistics**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/lQRViN39SFWdcvBMHs0jRQ/zh-cn_image_0000002821823521.png?HW-CC-KV=V1&HW-CC-Date=20261230T011639Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5C673A8465EF0498688934B519319F30996D4C66C30A40C8FEBE6360ED7C65E)
2. 回传DevEco Studio日志信息。

   * 26.0.0及以上版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data**或点击工具窗口右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/P0l01uMIRkmuXa5M92NO0Q/zh-cn_image_0000002792863598.png?HW-CC-KV=V1&HW-CC-Date=20261230T011639Z&HW-CC-Expire=31536000000&HW-CC-Sign=90F13B032E8B1A388284273F9B0BC0C1371954EDA86137B478AA38AD51FA41A3)Feedback按钮。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/tYIQSSSCR_ujPoTUC6Pftw/zh-cn_image_0000002793023568.png?HW-CC-KV=V1&HW-CC-Date=20261230T011639Z&HW-CC-Expire=31536000000&HW-CC-Sign=17B52F9B52D2A9B94724970EA21368B6D7214789B8D080F42C9FCF072FCB18FA "单击放大")
     2. 在**Problem Description**中填写问题描述，点击**Add**可上传图片或视频文件，点击**View Details**查看和选择要上传的.log文件。若需上传日志文件，请勾选**Upload DevEco Studio Logs。**点击**Submit**，向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/ITs-tltvRoKx15Sg7jEgNg/zh-cn_image_0000002792863612.png?HW-CC-KV=V1&HW-CC-Date=20261230T011639Z&HW-CC-Expire=31536000000&HW-CC-Sign=3151FDFBDF39B102B011CA688B88FF34100B029EC06FC27530F8FB3DD2A09C77)

        **说明** 

        附件和日志文件最大支持上传500MB的文件，且附件仅支持上传图片或视频文件。
   * 26.0.0以下版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data。**

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/WjQzEAS3Q_SQlATS01jBOA/zh-cn_image_0000002793023572.png?HW-CC-KV=V1&HW-CC-Date=20261230T011639Z&HW-CC-Expire=31536000000&HW-CC-Sign=91B43F01C0594696D2631585E3FD27821451E31BD4FA810326A37912E9AC52BE "单击放大")
     2. 选择.log文件后，点击**OK**向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/X3MHPmU0RuCelTfwWRzYcg/zh-cn_image_0000002792863602.png?HW-CC-KV=V1&HW-CC-Date=20261230T011639Z&HW-CC-Expire=31536000000&HW-CC-Sign=46B6A409C8CC210BD185D20C4ECFC1B6F6CEAFB6E18759D138908CA7FB1A8106 "单击放大")
