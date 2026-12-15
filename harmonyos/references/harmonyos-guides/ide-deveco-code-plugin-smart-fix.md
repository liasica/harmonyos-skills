---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-plugin-smart-fix
title: 修复编译报错
breadcrumb: 指南 > DevEco Code > DevEco Code Plugin > 操作指南 > 修复编译报错
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:09+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:13a499dd787905c8e306fc48f5c383764aeb755433394c89fc27b0f7e9302fba
---

应用工程构建过程中，如果出现ArkTS语法相关的编译报错，DevEco Code会提供AI自动修复能力。

**Windows/macOS****版**

点击报错信息后方**Quick Fix**，DevEco Code将自动引用构建报错信息，自动修复代码源文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/oTBzuHiSQ7OGjBG_qvg_HA/zh-cn_image_0000002792863110.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=D71A6F2CDB6DB438407861A6BF2BDF2B74C11C74137F19204F90F764AC7C9B09 "单击放大")

如需关闭编译报错智能分析和自动修复，进入**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> AI****> General**页面，取消勾选**Enable AI auto-fix for build errors**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/y1mbxEpUQLS2JNsKgJJn2Q/zh-cn_image_0000002821823021.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD55AFA5BF2059DEBAF52D70C29949B5AC2F781968B9C701691FB3F6DFA111F6)

**鸿蒙电脑版**

选中需要分析的报错日志，鼠标右键选择**Add to DevEco Code**后，直接点击发，或鼠标右键选择**Add to DevEco Code**，并在对话框中补充需求描述后，点击发送，DevEco Code将分析构建报错信息，修复代码源文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/Yjj0-y5eSqizJpkidlxfhg/zh-cn_image_0000002793023070.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEEAF908918811F863DABFA932632A4A784010C8F7A754943D86375D5AFC9EBB "单击放大")
