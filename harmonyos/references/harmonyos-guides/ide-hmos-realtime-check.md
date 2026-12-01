---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-realtime-check
title: 代码实时检查及快速修复
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码检查 > 代码实时检查及快速修复
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:30+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:9272e9cb14dccd053ce47f41032ea73f6a54c06b8dcb84ffff1f0f3d072a9ebd
---

## 实时检查

编辑器会实时地进行代码分析，如果输入的语法不符合编码规范，或者出现语义或语法错误，将在代码中突出显示错误或警告，将鼠标移动到错误代码处，会提示详细的错误信息。

## 代码快速修复

鸿蒙电脑DevEco Studio支持快速修复能力，辅助开发者快速修复ArkTS、C++代码或资源文件问题。

**查看告警信息：**点击编辑器底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/R-lcl46SRiqRmcnjcUDDUA/zh-cn_image_0000002820680979.png?HW-CC-KV=V1&HW-CC-Date=20261201T092130Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E4738E1B2AC530307CDD8409B3B2342D59C8C8B22018D758CC87F862388E481)图标，打开问题工具面板。双击对应告警信息，可以查看警告的具体位置及原因。

**快速修复：**将光标放在错误警告的位置，可在弹出的悬浮窗中查看问题描述和对应修复方式。单击**更多操作**可查看更多修复方法，或是当页面出现灯泡图标时，点击图标并根据相应建议，实现代码快速修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/_SR2INI4RpiCjWDWLGcl-Q/zh-cn_image_0000002820720983.png?HW-CC-KV=V1&HW-CC-Date=20261201T092130Z&HW-CC-Expire=31536000000&HW-CC-Sign=0860C4EAB3A566E58E0884FB7CBD6C943E815AE91E934E4E42DEC321F42B5357)

### ArkTS代码快速修复使用演示

下面通过示例展示ArkTS代码中快速修复功能的使用方法。

* 光标悬浮在未引入的变量处，点击灯泡图标，在下拉菜单中选择**Add import from XXX**，完成导入语句补充。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/u6jPcKbpSyiNa7r-jzb04w/zh-cn_image_0000002791841046.gif?HW-CC-KV=V1&HW-CC-Date=20261201T092130Z&HW-CC-Expire=31536000000&HW-CC-Sign=63D8350CF03CF5F7FA7B44516CA9319EDFD51062922C6CAD373EDFEB9A708938)
* 光标悬浮在拼写错误的变量名处，点击灯泡图标，在下拉菜单中选择**Change spelling to XXX**，自动修复拼写错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/xcZKY-4gQaG0W9c-yjuL_A/zh-cn_image_0000002820680981.gif?HW-CC-KV=V1&HW-CC-Date=20261201T092130Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC11B9F0FF1756E19F942A556815116E086C6CFB4679FCAD3ED29F2721D8CFA7)

### .json5文件快速修复使用演示

* 在模块级build-profile.json5文件中，当输入错误的**apiType**时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/sCaCORqsQsK3XqdMJ46_vw/zh-cn_image_0000002791841048.png?HW-CC-KV=V1&HW-CC-Date=20261201T092130Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1C09775099D00112C68BFACC6593897E07341AD01976C2EB5206B9D747D7A21)
* 在工程级build-profile.json5文件中，当输入错误的**compatibleSdkVersion**版本时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/7uUb91IfS8qzywV3LjHDHg/zh-cn_image_0000002791841044.png?HW-CC-KV=V1&HW-CC-Date=20261201T092130Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB94BBA708BBA17949D1C1BDBB72ACA55FCD53FE8FEF36E04BEB592E8E560FE4)
