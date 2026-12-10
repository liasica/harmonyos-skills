---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-realtime-check
title: 代码实时检查及快速修复
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码检查 > 代码实时检查及快速修复
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:58+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:9d4c9e3cb641136d0fb7429d4e1cfb0c8e6c5ee98ea35bb9ca1a8135f94831d6
---

## 实时检查

编辑器会实时地进行代码分析，如果输入的语法不符合编码规范，或者出现语义或语法错误，将在代码中突出显示错误或警告，将鼠标移动到错误代码处，会提示详细的错误信息。

## 代码快速修复

鸿蒙电脑DevEco Studio支持快速修复能力，辅助开发者快速修复ArkTS、C++代码或资源文件问题。

**查看告警信息：**点击编辑器底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/yKbu8sM3ThKwrRNY8t1PEg/zh-cn_image_0000002827191033.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FB9134CBA4AA19AF4915E0E44B284EEFBA0D3189824D62B425BC084168C31FA)图标，打开问题工具面板。双击对应告警信息，可以查看警告的具体位置及原因。

**快速修复：**将光标放在错误警告的位置，可在弹出的悬浮窗中查看问题描述和对应修复方式。单击**更多操作**可查看更多修复方法，或是当页面出现灯泡图标时，点击图标并根据相应建议，实现代码快速修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/do5qxKZiTMeKovvOmdge2A/zh-cn_image_0000002827031079.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=235C2E297B7065C6E2E4A2F4D947F0A5CEA0085A9EA4D5E0AD6C88E31BF54A90)

### ArkTS代码快速修复使用演示

下面通过示例展示ArkTS代码中快速修复功能的使用方法。

* 光标悬浮在未引入的变量处，点击灯泡图标，在下拉菜单中选择**Add import from XXX**，完成导入语句补充。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/VoYl256uTuGhMIQulY_JqQ/zh-cn_image_0000002798591192.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=D20C616FC7908133932ADFC9B262A6F69542A8E2FA7721528D4CC1F5DEB2FB83)
* 光标悬浮在拼写错误的变量名处，点击灯泡图标，在下拉菜单中选择**Change spelling to XXX**，自动修复拼写错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/B474-z9pRxqcHAp07UDWWA/zh-cn_image_0000002827191035.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F0AD1B081041CB8FE103CEC7F1B26E06504A69AD37E6766F7B797129B3949BE)

### .json5文件快速修复使用演示

* 在模块级build-profile.json5文件中，当输入错误的**apiType**时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/dP8sBPGKQCmNN_u60Grzzg/zh-cn_image_0000002798751106.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=B92A4852C293418B38DF173E3ED2842EF34935E3FD2DFC351F1E49419DC3BF7B)
* 在工程级build-profile.json5文件中，当输入错误的**compatibleSdkVersion**版本时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/VLKSj4aBRR-z6ppEG-1AFw/zh-cn_image_0000002798751108.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CAC129B65429441035DF27466B9E400F274743B6C9785E104598CA731D3D485)
