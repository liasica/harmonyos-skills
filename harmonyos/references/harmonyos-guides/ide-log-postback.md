---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-log-postback
title: 日志收集和诊断数据
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 附录 > 日志收集和诊断数据
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:50+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:b38cfdd7567c699c71508bcaddbef32deaab7a61b8fb4189e204b76d4d65112d
---

若开发过程中遇到DevEco Studio卡顿、卡死或其他故障时，可通过如下两种方式回传日志信息，帮助DevEco Studio提升稳定性体验。

**说明** 

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

**方式一**

可点击**DevEco Studio** **Error**问题弹窗中的**Send Report**，点击**OK**后向DevEco Studio回传日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/8XcRlFp5TH6wKYWXWKfh4g/zh-cn_image_0000002793023576.png?HW-CC-KV=V1&HW-CC-Date=20261210T084750Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4E6651F4E5E1BEAD37721BFAC047FA55205C522CB3BD7DC24E430E20A8F8D79)

**方式二**

1. 开发者需要开启数据采集功能，请在**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**）**> Appearance & Behavior > System Settings > Data Sharing**设置界面，勾选**Send usage statistics**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/E2PxcgOQTuSYRoJfUH7N0w/zh-cn_image_0000002821823521.png?HW-CC-KV=V1&HW-CC-Date=20261210T084750Z&HW-CC-Expire=31536000000&HW-CC-Sign=5765CDC3664A98BCCA08B5A51B88D708040042F8E176CD347BB23E4B6D28D820)
2. 回传DevEco Studio日志信息。

   * 26.0.0及以上版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data**或点击工具窗口右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/JtTBmhtYSYaSMKkV_BVOmg/zh-cn_image_0000002792863598.png?HW-CC-KV=V1&HW-CC-Date=20261210T084750Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3FB8ADA1A3B5F581142EE7E94E5277DFBD9E968561FEF71634A6E41852DCC3C)Feedback按钮。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/YN3W9DuRTe-LU4kE6Puq4w/zh-cn_image_0000002793023568.png?HW-CC-KV=V1&HW-CC-Date=20261210T084750Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9BBEE607731D0DF56AA71F26BDB7673F679277F84D718D9BC018CF9F38BC5F2 "单击放大")
     2. 在**Problem Description**中填写问题描述，点击**Add**可上传图片或视频文件，点击**View Details**查看和选择要上传的.log文件。若需上传日志文件，请勾选**Upload DevEco Studio Logs。**点击**Submit**，向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/pWv9Ep4zSda1KPcuaw7nmQ/zh-cn_image_0000002792863612.png?HW-CC-KV=V1&HW-CC-Date=20261210T084750Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3541745E5E02906FA83592FABAB719B4BA51D7C415D01457F3EDF943831CBDB)

        **说明** 

        附件和日志文件最大支持上传500MB的文件，且附件仅支持上传图片或视频文件。
   * 26.0.0以下版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data。**

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/0o25NZiAT7e7L4sxAQF7bg/zh-cn_image_0000002793023572.png?HW-CC-KV=V1&HW-CC-Date=20261210T084750Z&HW-CC-Expire=31536000000&HW-CC-Sign=0696E16B16C1DBDC3631B64BFD07878587336B3FBDDDA0FB31D933A8C18F85EC "单击放大")
     2. 选择.log文件后，点击**OK**向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/wGfrm0x_QOS97ooFO5-8-g/zh-cn_image_0000002792863602.png?HW-CC-KV=V1&HW-CC-Date=20261210T084750Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B04AFB24A9144D413697DC6805091C8411D3930D4420B4BBEF9314F63B29E89 "单击放大")
