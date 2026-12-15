---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-previewer-arkui-inspector
title: 查看应用组件树
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 使用多设备预览器运行应用 > 查看应用组件树
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:02+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:f66e75039fd51e7af03143a1cc6d667c43a09498ef14f4452b3475ec8e3f40cf
---

开发者可以在多设备预览器中从运行模式切换至预览模式，实时查看当前应用所对应的组件树，并支持跳转至对应代码，快速分析定位UI界面存在的问题。

预览模式支持的功能包括：

* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* UI组件源码跳转，选中UI组件后点击源码跳转按钮即可跳转至源码位置。

## 使用约束

* 跳转代码需要启用源码行跳转功能，启用方法请参考[UI组件源码跳转](ide-hmos-arkui-inspector.md#section44774145517)。

## 操作步骤

1. 点击多设备预览器界面下方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/iTYug2ekTnm4Z77sDqNEuQ/zh-cn_image_0000002827190973.png?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FF32FB6965281E41FC941E6FE7C70DC471D7CFC3AB649182AAA8915EB45F819)图标进入预览模式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/GgqpNhlCRI29NJxrJEo45A/zh-cn_image_0000002827190975.png?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=27E33AF63B187A5681BE0C903C034ED61AFE02BF95F786289FB3D1A9E81C6C21)
2. 在预览界面中可以查看当前页面的组件树和各个属性，支持组件搜索，展开和折叠组件树。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/g9dCbKqUSIqnSwCr-QxD6Q/zh-cn_image_0000002798751046.png?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=19C0CD156A7024B13DAD3870D95AFB4EED2876750CFD5585CFF72C93A1C53330 "单击放大")
3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/al-5U9uURJOPRsXkUONnQw/zh-cn_image_0000002798751048.png?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=984B3E036BB304607B3825E42BFE2C2B73B3837552AF09528ADBF9DA7D36FDC3)图标，勾选**显示统计数据**，可显示组件树节点信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/OmIHC0bcREeH-XO4WWYMFw/zh-cn_image_0000002798751044.png?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=9866A665799B04B9D365F8BF5B80AB74DEEB78473D4DD45DB242A48A4330825E "单击放大")
4. 选择要进行源码跳转的UI组件，在组件属性详情面板显示源码跳转链接，点击链接即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/LIbh7IG0TsmQLy-ftWGeZQ/zh-cn_image_0000002827190969.png?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=A31F4DE8D8E6527F31D05935DBB8C8C283F4203E5E3709FEE5DD41177E46BB4A "单击放大")
