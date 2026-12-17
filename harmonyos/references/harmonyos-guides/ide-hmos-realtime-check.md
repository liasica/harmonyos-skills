---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-realtime-check
title: 代码实时检查及快速修复
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码检查 > 代码实时检查及快速修复
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:42+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:26e3ec52f7766c663ec8035813f5a5f1478f7ced448c0a491d9e30d78e130b5a
---

## 实时检查

编辑器会实时地进行代码分析，如果输入的语法不符合编码规范，或者出现语义或语法错误，将在代码中突出显示错误或警告，将鼠标移动到错误代码处，会提示详细的错误信息。

## 代码快速修复

鸿蒙电脑DevEco Studio支持快速修复能力，辅助开发者快速修复ArkTS、C++代码或资源文件问题。

**查看告警信息：**点击编辑器底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/ssEBqe3gQ4OajklTIpQAdA/zh-cn_image_0000002838366993.png?HW-CC-KV=V1&HW-CC-Date=20261217T232742Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C078E167F65B78388255F79EEB66B56A75240FD4864957E665994C619EA177F)图标，打开问题工具面板。双击对应告警信息，可以查看警告的具体位置及原因。

**快速修复：**将光标放在错误警告的位置，可在弹出的悬浮窗中查看问题描述和对应修复方式。单击**更多操作**可查看更多修复方法，或是当页面出现灯泡图标时，点击图标并根据相应建议，实现代码快速修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/vSIBa5vbQw-sJocP_imUHQ/zh-cn_image_0000002810167068.png?HW-CC-KV=V1&HW-CC-Date=20261217T232742Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A2BAA6CAD502E531204A2B8CD53F35CAE52E44BB04294C293750623670B6C1D)

### ArkTS代码快速修复使用演示

下面通过示例展示ArkTS代码中快速修复功能的使用方法。

* 光标悬浮在未引入的变量处，点击灯泡图标，在下拉菜单中选择**Add import from XXX**，完成导入语句补充。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/LV-cvoEXSJ69WRe2OIhdvg/zh-cn_image_0000002810327058.gif?HW-CC-KV=V1&HW-CC-Date=20261217T232742Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7B97CA60A8944F9AB4DC9EE6B2310421A1745E5964F402C9AF26C3B79912DED)
* 光标悬浮在拼写错误的变量名处，点击灯泡图标，在下拉菜单中选择**Change spelling to XXX**，自动修复拼写错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/femjRnbESR63ptYWgKLLGQ/zh-cn_image_0000002838447001.gif?HW-CC-KV=V1&HW-CC-Date=20261217T232742Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B8B42A734AE1025BA86ADDA1A66EDB75241E1126E9172D4E0F79439D1D30D03)

### .json5文件快速修复使用演示

* 在模块级build-profile.json5文件中，当输入错误的**apiType**时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/q0wRmBjQTD6aBHeqAftBQA/zh-cn_image_0000002838446997.png?HW-CC-KV=V1&HW-CC-Date=20261217T232742Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE6E88D92CCCA0F7D3021DDCAA723C1C93DC733CCEE953FAEE19BB60E5AE7D25)
* 在工程级build-profile.json5文件中，当输入错误的**compatibleSdkVersion**版本时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/f7lHqPUVQkaHr3CYjlgt0g/zh-cn_image_0000002838366987.png?HW-CC-KV=V1&HW-CC-Date=20261217T232742Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF790F0E02EFC90A6A7B0E11AAD29371E9E3DFF82951AE23A3B0E7C6456759F5)
