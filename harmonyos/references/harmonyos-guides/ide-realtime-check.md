---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-realtime-check
title: 代码实时检查及快速修复
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 代码检查 > 代码实时检查及快速修复
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:38+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:ad2c587aa26cdb5c4c47b28cc796bceaa1efcda73209a43031bbbfa0b56163c8
---

## 实时检查

编辑器会实时地进行代码分析，如果输入的语法不符合编码规范，或者出现语义语法错误，将在代码中突出显示错误或警告，将鼠标放置在错误代码处，会提示详细的错误信息。

对于ArkTS代码，从DevEco Studio 4.0 Release版本开始，当compileSdkVersion≥10时，编辑器代码实时检查支持ArkTS性能语法规范检查。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/hX2qW0gZSqC1ItbDZAxXag/zh-cn_image_0000002792863074.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=00229EF6437B4C676046B73B138F624919AA9F8CF69E1EB261376315FB5F59DF)

**说明** 

当前compileSdkVersion≥10且arkTSVersion≥1.1（默认）时，ArkTS严格类型检查支持实时检查。

对于C/C++代码，可通过内置的Clang-Tidy或自定义的Clang-Tidy对代码进行实时检查，实时检查前需完成选项配置，配置操作请参考[Clang-Tidy代码检查（C/C++）](ide-clang-tidy.md)。

## 代码快速修复

DevEco Studio支持代码快速修复能力，辅助开发者快速修复ArkTS或C++代码问题。

**查看告警信息：**使用双击**Shift**快捷键打开文件查询框，输入**problems**打开问题工具面板；双击对应告警信息，可以查看告警的具体位置及原因。

**快速修复：**将光标放在错误告警的位置，可在弹出的悬浮窗中查看问题描述和对应修复方式；单击**M****ore actions**可查看更多修复方法。或是在页面出现灯泡图标时，可点击图标并根据相应建议，实现代码快速修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/Z6nEm43PT4OdPjdi5lSUvw/zh-cn_image_0000002821742983.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=86C9BBA9A592EF6376DC18CAFE458B30A194654DC3D5A5DE1D8B84FA38D54AF8)

**C++快速修复使用演示**

下面通过示例展示C++代码中快速修复功能的使用方法。

* 光标悬浮在switch表达式的条件变量处，点击灯泡图标，在下拉菜单中选择**Create missing switch cases**，完成缺失的case条件补充。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/vK-YiJqETOSTiLRZT4nLfA/zh-cn_image_0000002821822987.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=E688F060099F60D580ADDAD2004A7B439833DAD8C82B58F60B94AD1E3B99278C)
* 点击构造函数名称，左侧出现红色灯泡后，点击灯泡图标选择**Create new constructor 'xxx'**生成构造函数。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/jLvceSJGTra2ferhPqrVcA/zh-cn_image_0000002793023036.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=E631D994ED2AE51FF08429AD46A40001C4ECAA157CD5D35C85F31C14BBF309A1)
