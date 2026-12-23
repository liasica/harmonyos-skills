---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-previewer-arkui-inspector
title: 查看应用组件树
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 使用多设备预览器运行应用 > 查看应用组件树
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:56+08:00
doc_updated_at: 2026-12-17
content_hash: sha256:3404741e14e5909d5a228e80452f8e06bf189a355231fd54f4a58cf053d0fb83
---

开发者可以在多设备预览器中从运行模式切换至预览模式，实时查看当前应用所对应的组件树，并支持跳转至对应代码，快速分析定位UI界面存在的问题。

预览模式支持的功能包括：

* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* UI组件源码跳转，选中UI组件后点击源码跳转按钮即可跳转至源码位置。

## 约束与限制

* 跳转代码需要启用源码行跳转功能，启用方法请参考[UI组件源码跳转](ide-hmos-arkui-inspector.md#section44774145517)。

## 操作步骤

1. 点击多设备预览器界面下方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/Tmwy83UDQiOVenSAVUukcQ/zh-cn_image_0000002838446919.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=379D677296BD2416FABB7CF7E2058271D6FC3ACC353F433802CC343AA99C77F3)图标进入预览模式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/RTxSeryUSIqjQ1alJStP1w/zh-cn_image_0000002838446921.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=F49F55D43E6D734B6028470E34B78BA271043649C9EE6814F20E1D908F676BFF)
2. 在预览界面中可以查看当前页面的组件树和各个属性，支持组件搜索，展开和折叠组件树。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/V6QWTKY3Qe65gyTQzDGfhA/zh-cn_image_0000002838366911.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A3F3C48640629721CBE14E294EADE805BFD0A54A3E509E289B707CD3E980D15 "单击放大")
3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/s5YruUfMQIyVCy5gUOs9Ww/zh-cn_image_0000002810326978.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6DBAAA78CD3E3B669CC5969B1CE2369AEC014D16FA6AFC06BD4420F3F2A8860)图标，勾选**显示统计数据**，可显示组件树节点信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/s7AT6ZqqSreQHLj1flP5sg/zh-cn_image_0000002838446923.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7740068CCA5C6F0054FEDEB41BBD597819DF88FA9CE58BC7928C3F93FC45D16 "单击放大")
4. 选择要进行源码跳转的UI组件，在组件属性详情面板显示源码跳转链接，点击链接即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/3QaVhRbOQri2rTlK6brIpA/zh-cn_image_0000002838366909.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=A91F9B0C7C77F5CFEDCB12F7DE424B1E68AC55C6D003956A5AEA62255FC87B86 "单击放大")
