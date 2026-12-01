---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-plugin-smart-fix
title: 修复编译报错
breadcrumb: 指南 > DevEco Code > DevEco Code Plugin > 操作指南 > 修复编译报错
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:42+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:0c22af8f71c6dd4635a2579df77fc703ef5e0108c5cfa7d8fef25e3c9654f372
---

应用工程构建过程中，如果出现ArkTS语法相关的编译报错，DevEco Code会提供AI自动修复能力。

**Windows/macOS****版**

点击报错信息后方**Quick Fix**，DevEco Code将自动引用构建报错信息，自动修复代码源文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/M7HMKWuHSUeNZP_2mVo5xQ/zh-cn_image_0000002792863110.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=E931751EC547F4EBD8F872B1B45C9E651C029A3C484B848EBF7BE227BFA99C38 "点击放大")

如需关闭编译报错智能分析和自动修复，进入**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> AI****> General**页面，取消勾选**Enable AI auto-fix for build errors**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/suW2VXXWSMSoF6zQJsBnbA/zh-cn_image_0000002821823021.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=99AC37629C8B34AB65ADD61CA2F3F5547CEE2E2DF32D45E518EA20BE956C37F7)

**鸿蒙电脑版**

选中需要分析的报错日志，鼠标右键选择**Add to DevEco Code**后，直接点击发，或鼠标右键选择**Add to DevEco Code**，并在对话框中补充需求描述后，点击发送，DevEco Code将分析构建报错信息，修复代码源文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/TkphYoojQRuuR35cjbR04Q/zh-cn_image_0000002793023070.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=50626340F58FB5E23C4390089C5E27E18C3CC03025B80496B8E6C3B4EBFC0A62 "点击放大")
