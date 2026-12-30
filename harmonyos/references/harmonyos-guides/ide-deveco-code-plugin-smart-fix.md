---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-plugin-smart-fix
title: 修复编译报错
breadcrumb: 指南 > DevEco Code > DevEco Code Plugin > 操作指南 > 修复编译报错
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:56+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:1060ce03ad7b2bc43618675a4331d8d5cab1b3af235edbca18ad58190aaa56ea
---

应用工程构建过程中，如果出现ArkTS语法相关的编译报错，DevEco Code会提供AI自动修复能力。

**Windows/macOS****版**

点击报错信息后方**Quick Fix**，DevEco Code将自动引用构建报错信息，自动修复代码源文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/T0k5j9KVRBSHmN80ib9Htg/zh-cn_image_0000002811300816.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=63A354883D97D198FF60B3D0EE5D76959D800C9D17CC9B92FF29EEF5DA194E80)

如需关闭编译报错智能分析和自动修复，进入**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> AI****> General**页面，取消勾选**Enable AI auto-fix for build errors**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/OvrwV-6KRha9SLPv1jEN6g/zh-cn_image_0000002810656062.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C6D91C3C01BA4A651019DD73CF14164F7C173C1CCF091A6A32B9E0C5B9169E4 "单击放大")

**鸿蒙电脑版**

选中需要分析的报错日志，鼠标右键选择**Add to DevEco Code**后，直接点击发，或鼠标右键选择**Add to DevEco Code**，并在对话框中补充需求描述后，点击发送，DevEco Code将分析构建报错信息，修复代码源文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/UPDzL2LHRoC77-l2u-LTwg/zh-cn_image_0000002793023070.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=97C32058F78DCF2EF5C184A1B8F54B8226CEB3A8C5F3ACFF4013A127EB075D66 "单击放大")
