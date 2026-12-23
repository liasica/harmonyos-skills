---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-realtime-check
title: 代码实时检查及快速修复
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 代码检查 > 代码实时检查及快速修复
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:37+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:be1c059e50380dc9932afdc5193c45d2ad02d591caf08a3cbd5001f795d4182d
---

## 实时检查

编辑器会实时地进行代码分析，如果输入的语法不符合编码规范，或者出现语义语法错误，将在代码中突出显示错误或警告，将鼠标放置在错误代码处，会提示详细的错误信息。

对于ArkTS代码，从DevEco Studio 4.0 Release版本开始，当compileSdkVersion≥10时，编辑器代码实时检查支持ArkTS性能语法规范检查。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/kxCiD2PRRX6itzzs12gotQ/zh-cn_image_0000002838712133.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=40291782EB7904B1C0161D494B6126C3A90EF076FC83963545AAFD9E13580F5C)

**说明** 

当前compileSdkVersion≥10且arkTSVersion≥1.1（默认）时，ArkTS严格类型检查支持实时检查。

对于C/C++代码，可通过内置的Clang-Tidy或自定义的Clang-Tidy对代码进行实时检查，实时检查前需完成选项配置，配置操作请参考[Clang-Tidy代码检查（C/C++）](ide-clang-tidy.md)。

## 代码快速修复

DevEco Studio支持代码快速修复能力，辅助开发者快速修复ArkTS或C++代码问题。

**查看告警信息：**使用双击**Shift**快捷键打开文件查询框，输入**problems**打开问题工具面板；双击对应告警信息，可以查看告警的具体位置及原因。

**快速修复：**将光标放在错误告警的位置，可在弹出的悬浮窗中查看问题描述和对应修复方式；单击**M****ore actions**可查看更多修复方法。或是在页面出现灯泡图标时，可点击图标并根据相应建议，实现代码快速修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/wTnUFT8eQmW_RZrpK6P2ig/zh-cn_image_0000002810592198.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1EAC43813EEACD1C81B4129C0A8B8C726043A1E2E27E68B04C6CFFED157CA30)

**C++快速修复使用演示**

下面通过示例展示C++代码中快速修复功能的使用方法。

* 光标悬浮在switch表达式的条件变量处，点击灯泡图标，在下拉菜单中选择**Create missing switch cases**，完成缺失的case条件补充。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/UWRYoHe9SRq85F3b-E1DlA/zh-cn_image_0000002810432204.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6FFB070E61431EB24107705148F0453E84973A873E3B4433F25E45E82B989DA)
* 点击构造函数名称，左侧出现红色灯泡后，点击灯泡图标选择**Create new constructor 'xxx'**生成构造函数。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/4ZeMw3VzS-e7DXtlJo8eKg/zh-cn_image_0000002838592115.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6C6726D6EAD9523D597D2F2EDE8763A2049C49DA19CAA5F5485D279870475DD)
