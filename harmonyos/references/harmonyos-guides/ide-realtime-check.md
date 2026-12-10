---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-realtime-check
title: 代码实时检查及快速修复
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 代码检查 > 代码实时检查及快速修复
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:38+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:029be1af73c860d0fdffd80d745ca2fb0be4ee74e922fb13c3ad025d0d605697
---

## 实时检查

编辑器会实时地进行代码分析，如果输入的语法不符合编码规范，或者出现语义语法错误，将在代码中突出显示错误或警告，将鼠标放置在错误代码处，会提示详细的错误信息。

对于ArkTS代码，从DevEco Studio 4.0 Release版本开始，当compileSdkVersion≥10时，编辑器代码实时检查支持ArkTS性能语法规范检查。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/Q6DKjRxPTDSceVoOoG0OzA/zh-cn_image_0000002792863074.png?HW-CC-KV=V1&HW-CC-Date=20261210T084738Z&HW-CC-Expire=31536000000&HW-CC-Sign=55E1BF44372B27A515329F165968362715DECDBDEC23E2855F11326FE705EB56)

**说明** 

当前compileSdkVersion≥10且arkTSVersion≥1.1（默认）时，ArkTS严格类型检查支持实时检查。

对于C/C++代码，可通过内置的Clang-Tidy或自定义的Clang-Tidy对代码进行实时检查，实时检查前需完成选项配置，配置操作请参考[Clang-Tidy代码检查（C/C++）](ide-clang-tidy.md)。

## 代码快速修复

DevEco Studio支持代码快速修复能力，辅助开发者快速修复ArkTS或C++代码问题。

**查看告警信息：**使用双击**Shift**快捷键打开文件查询框，输入**problems**打开问题工具面板；双击对应告警信息，可以查看告警的具体位置及原因。

**快速修复：**将光标放在错误告警的位置，可在弹出的悬浮窗中查看问题描述和对应修复方式；单击**M****ore actions**可查看更多修复方法。或是在页面出现灯泡图标时，可点击图标并根据相应建议，实现代码快速修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/_BiCeoLaTd6CokE7y3BECQ/zh-cn_image_0000002821742983.png?HW-CC-KV=V1&HW-CC-Date=20261210T084738Z&HW-CC-Expire=31536000000&HW-CC-Sign=56360DD69CF51E42C2B831ACEC292E960BE79BB572DC842293038517EFF3D651)

**C++快速修复使用演示**

下面通过示例展示C++代码中快速修复功能的使用方法。

* 光标悬浮在switch表达式的条件变量处，点击灯泡图标，在下拉菜单中选择**Create missing switch cases**，完成缺失的case条件补充。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/-gP6YXI8THmtBeMO4ypAkA/zh-cn_image_0000002821822987.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084738Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD7BF97574614EE10E43AB755C73CD41EE0EDAF4753ED15259986C71A7F2A283)
* 点击构造函数名称，左侧出现红色灯泡后，点击灯泡图标选择**Create new constructor 'xxx'**生成构造函数。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/CnefEQ2LS0CZO_Fu5p-dBw/zh-cn_image_0000002793023036.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084738Z&HW-CC-Expire=31536000000&HW-CC-Sign=282861E5CE61B65820563B04D8F21A4D64B81FB4548E3AD116D6355BB90F16CF)
