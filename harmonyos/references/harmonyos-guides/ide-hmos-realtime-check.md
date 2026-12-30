---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-realtime-check
title: 代码实时检查及快速修复
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码检查 > 代码实时检查及快速修复
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:46+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:d4a63cc9f05e3d4a80bcbc39bf2626f0a56b8a8869f98d5cc64ae56d36934f63
---

## 实时检查

编辑器会实时地进行代码分析，如果输入的语法不符合编码规范，或者出现语义或语法错误，将在代码中突出显示错误或警告，将鼠标移动到错误代码处，会提示详细的错误信息。

## 代码快速修复

鸿蒙电脑DevEco Studio支持快速修复能力，辅助开发者快速修复ArkTS、C++代码或资源文件问题。

**查看告警信息：**点击编辑器底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/Zalre-7lSpSUBWIKSH0KNg/zh-cn_image_0000002838366993.png?HW-CC-KV=V1&HW-CC-Date=20261230T011646Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F83EE5EE8D9F0CA72007629DE27CF2CB5E28F0DF011C687B28C15E38729FC2F)图标，打开问题工具面板。双击对应告警信息，可以查看警告的具体位置及原因。

**快速修复：**将光标放在错误警告的位置，可在弹出的悬浮窗中查看问题描述和对应修复方式。单击**更多操作**可查看更多修复方法，或是当页面出现灯泡图标时，点击图标并根据相应建议，实现代码快速修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/kyhCCrnVTVKPY8y_SmMtBw/zh-cn_image_0000002810167068.png?HW-CC-KV=V1&HW-CC-Date=20261230T011646Z&HW-CC-Expire=31536000000&HW-CC-Sign=1306DBF0BC0A94553799F1384E9CCDAC03F924BF26C91E56C4484093CA3C1649)

### ArkTS代码快速修复使用演示

下面通过示例展示ArkTS代码中快速修复功能的使用方法。

* 光标悬浮在未引入的变量处，点击灯泡图标，在下拉菜单中选择**Add import from XXX**，完成导入语句补充。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/THB3SOWaRaOl5hjXBf3wNQ/zh-cn_image_0000002810327058.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011646Z&HW-CC-Expire=31536000000&HW-CC-Sign=255860280A2ADC90190C665C30EDAEBE93130BD5D640D53B3445B6017F09C503)
* 光标悬浮在拼写错误的变量名处，点击灯泡图标，在下拉菜单中选择**Change spelling to XXX**，自动修复拼写错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/UdUqigCyTmGV1nsFOgeS6g/zh-cn_image_0000002838447001.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011646Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDB5ABE9D238C888D98A40049CC5FC9CDCF0FB26BFBE2BCDA136A1F915B20296)

### .json5文件快速修复使用演示

* 在模块级build-profile.json5文件中，当输入错误的**apiType**时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/i7Em4Q3yQb-wSJdw3z7PDg/zh-cn_image_0000002838446997.png?HW-CC-KV=V1&HW-CC-Date=20261230T011646Z&HW-CC-Expire=31536000000&HW-CC-Sign=85262C46C6C11837BBFB4D1CF91CA6EA556445319CF2CC148E5C4739905147CC)
* 在工程级build-profile.json5文件中，当输入错误的**compatibleSdkVersion**版本时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/V7OLjQi7SeSKH4JqciAFug/zh-cn_image_0000002838366987.png?HW-CC-KV=V1&HW-CC-Date=20261230T011646Z&HW-CC-Expire=31536000000&HW-CC-Sign=3162C7625F6EC07B44788726E9E667E70B948DDE9512934E65668C0D98B8D04F)
