---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-realtime-check
title: 代码实时检查及快速修复
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码检查 > 代码实时检查及快速修复
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:52+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:fe9e87b21e517c1c700e51062b69e11811d411f165d6c912b3c113214471a91b
---

## 实时检查

编辑器会实时地进行代码分析，如果输入的语法不符合编码规范，或者出现语义或语法错误，将在代码中突出显示错误或警告，将鼠标移动到错误代码处，会提示详细的错误信息。

## 代码快速修复

鸿蒙电脑DevEco Studio支持快速修复能力，辅助开发者快速修复ArkTS、C++代码或资源文件问题。

**查看告警信息：**点击编辑器底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/LrTVJi4pSKykMRVNe2H-MQ/zh-cn_image_0000002838366993.png?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=163A55BFAFAA1D0625FE6DB03A9FF4B13A392D33A9274E8FCE7A22B0330E32CF)图标，打开问题工具面板。双击对应告警信息，可以查看警告的具体位置及原因。

**快速修复：**将光标放在错误警告的位置，可在弹出的悬浮窗中查看问题描述和对应修复方式。单击**更多操作**可查看更多修复方法，或是当页面出现灯泡图标时，点击图标并根据相应建议，实现代码快速修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/nj2MVMqPR4eNg7ksGZ1Ksg/zh-cn_image_0000002810167068.png?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=78F0719696F0884EA7E371965E2738228310CBA57E6A6DB1D5413CD228B4D36E)

### ArkTS代码快速修复使用演示

下面通过示例展示ArkTS代码中快速修复功能的使用方法。

* 光标悬浮在未引入的变量处，点击灯泡图标，在下拉菜单中选择**Add import from XXX**，完成导入语句补充。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/J9hexBACT4egpJ6ADdJKPQ/zh-cn_image_0000002810327058.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=36B7FD30444369391F77223858328A717D6B54F623BCF39551DC259DB48A3CEE)
* 光标悬浮在拼写错误的变量名处，点击灯泡图标，在下拉菜单中选择**Change spelling to XXX**，自动修复拼写错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/SeoC1z3FQs6bpGuISbmB9A/zh-cn_image_0000002838447001.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBB746090F09115FE8D3F96F29A9C4F8BDECC819FF099D4AE62BF05A2F4D78E0)

### .json5文件快速修复使用演示

* 在模块级build-profile.json5文件中，当输入错误的**apiType**时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/ssOyp3vwSb2IaDCzCSwsrw/zh-cn_image_0000002838446997.png?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FA93425D86F96B36B9E9C37173DFDC4D3C5A86F15D26630A088D77B8A1696D9)
* 在工程级build-profile.json5文件中，当输入错误的**compatibleSdkVersion**版本时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/D486q9iFQt6Hl8PlZPZQVA/zh-cn_image_0000002838366987.png?HW-CC-KV=V1&HW-CC-Date=20261223T001552Z&HW-CC-Expire=31536000000&HW-CC-Sign=087D92223C0AC8EE0478A9CEEE5735F6DBA721E7E4ADC1675BBCACFD9C4E1F73)
