---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-realtime-check
title: 代码实时检查及快速修复
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码检查 > 代码实时检查及快速修复
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:58+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:eec49460c40888bf910c6d81d1a2bb51647736b0ff4455b7ca73947e195b8bd3
---

## 实时检查

编辑器会实时地进行代码分析，如果输入的语法不符合编码规范，或者出现语义或语法错误，将在代码中突出显示错误或警告，将鼠标移动到错误代码处，会提示详细的错误信息。

## 代码快速修复

鸿蒙电脑DevEco Studio支持快速修复能力，辅助开发者快速修复ArkTS、C++代码或资源文件问题。

**查看告警信息：**点击编辑器底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/7mlYET0ZQIuYmmx8GhefBQ/zh-cn_image_0000002827191033.png?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF5896B7A278284FDC1ED3D6AF5871858CC607C9A1957F9C1DFC83E27CB54B5E)图标，打开问题工具面板。双击对应告警信息，可以查看警告的具体位置及原因。

**快速修复：**将光标放在错误警告的位置，可在弹出的悬浮窗中查看问题描述和对应修复方式。单击**更多操作**可查看更多修复方法，或是当页面出现灯泡图标时，点击图标并根据相应建议，实现代码快速修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/XzX9Q6y2Rceh3YwHMEYruA/zh-cn_image_0000002827031079.png?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D44672E162B99B17CA6286242A77180B93AAA4E9BD2C1574FAEB330E7F261D6)

### ArkTS代码快速修复使用演示

下面通过示例展示ArkTS代码中快速修复功能的使用方法。

* 光标悬浮在未引入的变量处，点击灯泡图标，在下拉菜单中选择**Add import from XXX**，完成导入语句补充。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/5XJ_VjV_QOy2vnXz8MFWQA/zh-cn_image_0000002798591192.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=F98BDA2A73FCBA0480F1EB03E9B494DB8C5BF0F2D417D7BB9369D25882E7A2DF)
* 光标悬浮在拼写错误的变量名处，点击灯泡图标，在下拉菜单中选择**Change spelling to XXX**，自动修复拼写错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/ly-fayEJQnWv3T1VOOqtag/zh-cn_image_0000002827191035.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FD99E00357C0990403B65ADC2268E7EFC6DE1F1F589707C0C666A43762A7B6D)

### .json5文件快速修复使用演示

* 在模块级build-profile.json5文件中，当输入错误的**apiType**时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/Kq7pDEoZSxWAaQ6fU0xP2w/zh-cn_image_0000002798751106.png?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FBB821E547A201EA741292F425D52FD15D38B6DBC45E0EA0387918C8BC3C0DE)
* 在工程级build-profile.json5文件中，当输入错误的**compatibleSdkVersion**版本时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/qRIMJQQqSHmwY4bIuVjhrQ/zh-cn_image_0000002798751108.png?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=26759FF604DE708B736D035C6837F323D8DDD25FD5201ADA9092C52E054663C0)
