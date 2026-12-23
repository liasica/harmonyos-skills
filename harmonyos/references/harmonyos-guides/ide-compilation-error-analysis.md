---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-compilation-error-analysis
title: 编译报错智能分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 编译报错智能分析
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:51+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:e84ed48f41e2ddf896fe8bff4cf6f3ed713bc09ebb7fb6572286742e51ec1dc8
---

当DevEco Studio构建ArkTS工程出现失败时，CodeGenie仅能够对ArkTS语法相关的错误进行智能分析，提供错误原因及修复方案，帮助开发者快速解决编译构建问题。

在DevEco Studio 6.0.2 Beta1版本，编译报错修复的交互过程进一步优化，支持编辑区显示修改前后的差异点，以及开启自动编译验证。

从DevEco Studio 6.0.2 Release版本开始，编译报错智能修复能力使用的是HarmonyOS Act智能体。

从DevEco Studio 6.1.0 Beta2开始，不支持在编辑区点击Accept/Reject来接受/拒绝AI提供的修复方案；支持使用和切换模型。

## 操作步骤

1. 如需开启编译报错智能分析和自动修复，进入**File > Settings**（macOS为****DevEco Studio > Preferences/Settings****） **> CodeGenie****> General**页面，勾选**Enable AI** **auto-fix for build errors**和**Allow AI to modify local files for auto-fix**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/S_rnmncASv2j14_7HqwMZg/zh-cn_image_0000002810432286.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC4776B4A18CB0631AA281560595D83C23F76CFF71D62CC9DA6D5F75825B9FF0)
2. 当ArkTS工程出现构建报错时，点击报错信息后方**Add To Chat**图标，CodeGenie将自动引用构建报错信息。

   开发者可在输入框中选择对当前报错修复任务进行补充指令，帮助开发者进行定制化修复，使修复更准确，如“当前工程为API 24工程，注意兼容性”等，点击或回车发送对话后，CodeGenie会分析该报错及开发者输入信息，并提供可能的错误原因，针对语法错误问题将参考开发者诉求，提供恰当的修复方案。

   若弹窗提醒"Please sign in to access DevEco CodeGenie"，请先登录CodeGenie后，再次点击**Add To Chat**图标查看解决方案。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/jzw03-G1RcOBz8GiDBanHQ/zh-cn_image_0000002838712217.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=78C2E4A86E63523B687E4CDD2C5AA4D0A4216F8BAEA8B4236345B914D250AC03 "单击放大")
3. CodeGenie提供的修复方案被自动应用到代码中。
   * DevEco Studio 6.1.0 Beta2之前版本：
     + 点击编辑区**Accept**（或使用快捷键**Ctrl+Shift+Y**），确认和接受AI提供的修复方案；点击**Reject**（或使用快捷键**Ctrl+Shift+N**）拒绝。
     + 点击右侧对话框中的**Accept All****/Reject All**按钮，接受或拒绝所有文件的修改；将鼠标悬浮在文件路径上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/L-F2MT3ET5CcR89_lHWSYQ/zh-cn_image_0000002810592282.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFBB28D1E0E3EA802DB88B4DBB53377CCE53E6A5BCFC94AB41EB7377E2E50799)可接受或拒绝该文件的修改。
   * DevEco Studio 6.1.0 Beta2及之后版本：
     + 点击右侧对话框中的**Accept All****/Reject All**按钮，接受或拒绝所有文件的修改；将鼠标悬浮在文件路径上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/oKLCFIZXTO-mJq8cq6NJMg/zh-cn_image_0000002838712215.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0F91332FF3A15E2608F118B310F7A840956E421A08953C505F6A752C6166948)可接受或拒绝该文件的修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/5YoGToj1Rk6TapffqulrUw/zh-cn_image_0000002838592199.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5C606004D8C7ADC0097EDCEFFAFA360D87861760D46919B1050E84A9ADFD09D "单击放大")
4. 点击**Run**编译验证，所需时间见提示，时间单位是秒。

   DevEco Studio 6.1.0 Beta2及之后版本，勾选对话问答结果中的**Auto Run**，或者Agent中**Auto Run**，开启自动编译验证开关。取消勾选Agent中**Auto Run**选项，关闭自动编译验证开关。

   DevEco Studio 6.1.0 Beta2之前版本，勾选对话问答结果中的**Automatically compile and verify without prompting**，或者**File** **>** **Settings****> CodeGenie >****General**中的**Allow AI to automatically run compilation verification during auto-fix**，开启自动编译验证开关。取消勾选**File** **>** **Settings****> CodeGenie >****Genera****l**中**Allow AI to automatically run compilation verification during auto-fix**选项，关闭自动编译验证开关。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/IZvQsQbDTm-rykgakVusaw/zh-cn_image_0000002810432288.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC91CBAC53DB338FA6C2938094E074CA493204881AA9B461853639827B426931)
