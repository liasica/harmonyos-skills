---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-previewer-arkui-inspector
title: 查看应用组件树
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 使用多设备预览器运行应用 > 查看应用组件树
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:03+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:960f6297317b34d9ce096d86ed951102c9ea0860a182301d794307a24eed9880
---

开发者可以在多设备预览器中从运行模式切换至预览模式，实时查看当前应用所对应的组件树，并支持跳转至对应代码，快速分析定位UI界面存在的问题。

预览模式支持的功能包括：

* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* UI组件源码跳转，选中UI组件后点击源码跳转按钮即可跳转至源码位置。

## 使用约束

* 跳转代码需要启用源码行跳转功能，启用方法请参考[UI组件源码跳转](ide-hmos-arkui-inspector.md#section44774145517)。

## 操作步骤

1. 点击多设备预览器界面下方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/Y4FP7hMiRDOFppHuBcThqQ/zh-cn_image_0000002827190973.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=843D3FCAC8899579C1A2B52A422439144055CDFB494E86BFDCC43589C2835B90)图标进入预览模式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/1e9dNgf1Q3WW4eP0sLrK8A/zh-cn_image_0000002827190975.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1DC2ACDD82730D3ADA6A459B2ED6D85FA5A7989A7C54B2A08C17C04B898F407)
2. 在预览界面中可以查看当前页面的组件树和各个属性，支持组件搜索，展开和折叠组件树。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/q-Y4E0UuSj2NZdnFmCVqEg/zh-cn_image_0000002798751046.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=FACAB8A20D598469ABFE80862259E947CAE8A98965065200454DD9B75AE233F3 "单击放大")
3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/xPMTgZ_0Sa-KUBhvTAfyOw/zh-cn_image_0000002798751048.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CD7A16F36EC159CE34224AECDE5ACD8F457C2A534612652705AC59AC2A40D5A)图标，勾选**显示统计数据**，可显示组件树节点信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/UV5ISELlRmubiGXNNVMtHA/zh-cn_image_0000002798751044.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=7455975C68D3D0B05234A0F7FE1CE6EBC67238AE79C51B7EA26539A94E692E71 "单击放大")
4. 选择要进行源码跳转的UI组件，在组件属性详情面板显示源码跳转链接，点击链接即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/ZNhs0U7VTAC6SylbtzB6CQ/zh-cn_image_0000002827190969.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D4452A13FDA6F5E4070B8DCBF8A43BC282845A979879342BF838A57F96E6193 "单击放大")
