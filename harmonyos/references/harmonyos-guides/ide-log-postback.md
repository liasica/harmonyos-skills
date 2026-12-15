---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-log-postback
title: 日志收集和诊断数据
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 附录 > 日志收集和诊断数据
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:48+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:29fe38fdd93b2d07d7ba7a32ac3ed35b81f43c7cffca8673c26f7babd5a22221
---

若开发过程中遇到DevEco Studio卡顿、卡死或其他故障时，可通过如下两种方式回传日志信息，帮助DevEco Studio提升稳定性体验。

**说明** 

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

**方式一**

可点击**DevEco Studio** **Error**问题弹窗中的**Send Report**，点击**OK**后向DevEco Studio回传日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/cnakf8gCRn-fn1XHqsyB9Q/zh-cn_image_0000002793023576.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=D53B6EA0562CE2712185B11685BD6CAD62A39141454784F418906D9CB230C160)

**方式二**

1. 开发者需要开启数据采集功能，请在**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**）**> Appearance & Behavior > System Settings > Data Sharing**设置界面，勾选**Send usage statistics**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/1vJkkyZxTkesrBPet3taSQ/zh-cn_image_0000002821823521.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=57891AF3ADA318A5E8846797169D93FCB1848135BDB78FDCCB9E514A3CDCE2D7)
2. 回传DevEco Studio日志信息。

   * 26.0.0及以上版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data**或点击工具窗口右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/3cbFtrBKR6qsarz2uzj3Fw/zh-cn_image_0000002792863598.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2D976A30A7B9E2760615FB4FFDDF78571987FDE39FAD0C11E681B82FEDD2BF6)Feedback按钮。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/FrPAMl7nTXqyq2CyEk53kg/zh-cn_image_0000002793023568.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D069F47D9BEBA7112ECF0CA619473EA867EF7C71C28C3EC0E5F9FB0E070A97C "单击放大")
     2. 在**Problem Description**中填写问题描述，点击**Add**可上传图片或视频文件，点击**View Details**查看和选择要上传的.log文件。若需上传日志文件，请勾选**Upload DevEco Studio Logs。**点击**Submit**，向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/SaByBuJNTjKMpfAMx7w06A/zh-cn_image_0000002792863612.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABCA0C485FADF8CD58EB944AF9FB400308D5C30322098C2F759F8E6AB2D136CB)

        **说明** 

        附件和日志文件最大支持上传500MB的文件，且附件仅支持上传图片或视频文件。
   * 26.0.0以下版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data。**

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/mS_ATNf7SVCaomFl2wyXHg/zh-cn_image_0000002793023572.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2D94E53E662B5E2AB0220673B6F8715180CF0839FD8CFA5C4A490FF21E10C26 "单击放大")
     2. 选择.log文件后，点击**OK**向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/LSxk_V51S3-gAYMpdL9jbw/zh-cn_image_0000002792863602.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF22B2D54823B22D6F2383A9EB7A628B0085D23240194E02BB83D11BE52EF90C "单击放大")
