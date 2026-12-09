---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-realtime-check
title: 代码实时检查及快速修复
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码检查 > 代码实时检查及快速修复
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:30+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:6f5c5036022c04bcf96df5560781f67cad1d39fcdea2c0ad35e1b257ecdb4b6c
---

## 实时检查

编辑器会实时地进行代码分析，如果输入的语法不符合编码规范，或者出现语义或语法错误，将在代码中突出显示错误或警告，将鼠标移动到错误代码处，会提示详细的错误信息。

## 代码快速修复

鸿蒙电脑DevEco Studio支持快速修复能力，辅助开发者快速修复ArkTS、C++代码或资源文件问题。

**查看告警信息：**点击编辑器底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/dM7-6W9KR7yr1_AQXxSsEQ/zh-cn_image_0000002827191033.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=704CA274963FC46136EC245999877A3EC15E498059FF665CE0B8FCAC0285EAC5)图标，打开问题工具面板。双击对应告警信息，可以查看警告的具体位置及原因。

**快速修复：**将光标放在错误警告的位置，可在弹出的悬浮窗中查看问题描述和对应修复方式。单击**更多操作**可查看更多修复方法，或是当页面出现灯泡图标时，点击图标并根据相应建议，实现代码快速修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/WYt1Glm7S_SWPoaBYEG1iw/zh-cn_image_0000002827031079.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A82DA775027E69A56811C9C666D1B05F002EC74EECEEE3FA7A3DB5AAB7FC9A7)

### ArkTS代码快速修复使用演示

下面通过示例展示ArkTS代码中快速修复功能的使用方法。

* 光标悬浮在未引入的变量处，点击灯泡图标，在下拉菜单中选择**Add import from XXX**，完成导入语句补充。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/4JnlysBmRQuIDfrKwcU4EA/zh-cn_image_0000002798591192.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=36ABB50CF8BE9ED0BA99A4D4A2A47007878065ECDA042FA0655FDFCEBFED0B99)
* 光标悬浮在拼写错误的变量名处，点击灯泡图标，在下拉菜单中选择**Change spelling to XXX**，自动修复拼写错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/5lvSxXZqQp-pNu0Dmg5khA/zh-cn_image_0000002827191035.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AFBD1098845DDA0CFA4EA68F324161C163942655F38B4EB17B89326713F39F9)

### .json5文件快速修复使用演示

* 在模块级build-profile.json5文件中，当输入错误的**apiType**时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/oLsrIas1QbuIyR4maTe9hA/zh-cn_image_0000002798751106.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=49B8F549B31D47FE5467999C508ECD6130DB4226939EE96389857AEA045796E3)
* 在工程级build-profile.json5文件中，当输入错误的**compatibleSdkVersion**版本时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/obe8QaJFQey8B6y-ZoSy6Q/zh-cn_image_0000002798751108.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AAD4C8F0689F0CD82E9AF74EAF7C4C5A8B656899D2437405E4DBED7B2EE123C)
