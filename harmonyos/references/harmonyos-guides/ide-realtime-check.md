---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-realtime-check
title: 代码实时检查及快速修复
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 代码检查 > 代码实时检查及快速修复
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:28+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:3bb8ddfcefb6881199be296e5cc9047e1f47f074c0029f28c8ffae56e9a49e32
---

## 实时检查

编辑器会实时地进行代码分析，如果输入的语法不符合编码规范，或者出现语义语法错误，将在代码中突出显示错误或警告，将鼠标放置在错误代码处，会提示详细的错误信息。

对于ArkTS代码，从DevEco Studio 4.0 Release版本开始，当compileSdkVersion≥10时，编辑器代码实时检查支持ArkTS性能语法规范检查。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/AUfbP0axTIq4Pf938MjZrg/zh-cn_image_0000002792863074.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F597E88EFD2C08D7BAF140EA58D4C31CA7FAB37DC5D2A9ABDEDCBF9B8D9E5C9)

**说明** 

当前compileSdkVersion≥10且arkTSVersion≥1.1（默认）时，ArkTS严格类型检查支持实时检查。

对于C/C++代码，可通过内置的Clang-Tidy或自定义的Clang-Tidy对代码进行实时检查，实时检查前需完成选项配置，配置操作请参考[Clang-Tidy代码检查（C/C++）](ide-clang-tidy.md)。

## 代码快速修复

DevEco Studio支持代码快速修复能力，辅助开发者快速修复ArkTS或C++代码问题。

**查看告警信息：**使用双击**Shift**快捷键打开文件查询框，输入**problems**打开问题工具面板；双击对应告警信息，可以查看告警的具体位置及原因。

**快速修复：**将光标放在错误告警的位置，可在弹出的悬浮窗中查看问题描述和对应修复方式；单击**M****ore actions**可查看更多修复方法。或是在页面出现灯泡图标时，可点击图标并根据相应建议，实现代码快速修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/ck4dIjVoQA20FGOyr-UcgQ/zh-cn_image_0000002821742983.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=696D53E6CFCAFECF7C5D0C9BFEBCCCD451A6DFF0D1C6FDA990C2E53D028DA9E0)

**C++快速修复使用演示**

下面通过示例展示C++代码中快速修复功能的使用方法。

* 光标悬浮在switch表达式的条件变量处，点击灯泡图标，在下拉菜单中选择**Create missing switch cases**，完成缺失的case条件补充。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/3zNxangcQWm65VSXduY12w/zh-cn_image_0000002821822987.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AB08A8D4AFE0DE3529F848572EFD3B67535FFE266BA4824D929940A3FD452E4)
* 点击构造函数名称，左侧出现红色灯泡后，点击灯泡图标选择**Create new constructor 'xxx'**生成构造函数。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/QuXQwfbtT_6ImCgNI_rhLg/zh-cn_image_0000002793023036.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEB62F470FDCCC6866765027F00A254763D38BAC80A348D9C82425482C603710)
