---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-previewer-arkui-inspector
title: 查看应用组件树
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 使用多设备预览器运行应用 > 查看应用组件树
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:51+08:00
doc_updated_at: 2026-12-17
content_hash: sha256:751ac0a1ae442d90ae380a991bde5825b7156a3085f5b3dcc11018fcb8de9c81
---

开发者可以在多设备预览器中从运行模式切换至预览模式，实时查看当前应用所对应的组件树，并支持跳转至对应代码，快速分析定位UI界面存在的问题。

预览模式支持的功能包括：

* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* UI组件源码跳转，选中UI组件后点击源码跳转按钮即可跳转至源码位置。

## 约束与限制

* 跳转代码需要启用源码行跳转功能，启用方法请参考[UI组件源码跳转](ide-hmos-arkui-inspector.md#section44774145517)。

## 操作步骤

1. 点击多设备预览器界面下方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/WTIR2U5sR6mA4eX5F1u5IA/zh-cn_image_0000002838446919.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C2CC114FFCA76AE82213D308023EEEACCB368B263D21BAFA17A4F7A19EC7132)图标进入预览模式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/adzLUKA0TP6tBb27rFPYHg/zh-cn_image_0000002838446921.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=17C4EC898CAB28F5E6019CDCD462FF4FDBEE5DD4C124749D7E3CA0EC885942D9)
2. 在预览界面中可以查看当前页面的组件树和各个属性，支持组件搜索，展开和折叠组件树。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/ng6eesUvTGO7Q18RocvBUQ/zh-cn_image_0000002838366911.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=31A3025514D76BF5B7D5A993CCCF27BEC93AD3611C1F0B6032FE50A344359152 "单击放大")
3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/b-perF8MSMOsAfi_pTY-Zg/zh-cn_image_0000002810326978.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=19F9986DB964DFDECFCA05B059E948811E634406FF35E555F5D21F668064B54E)图标，勾选**显示统计数据**，可显示组件树节点信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/hetZLCEKQIWfshBvxulaSA/zh-cn_image_0000002838446923.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB95AE086C22AE9439E55DB04E1FE89EE1E0118FF8C60D50E9E9D95BE7B055B4 "单击放大")
4. 选择要进行源码跳转的UI组件，在组件属性详情面板显示源码跳转链接，点击链接即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/k1HN70pQQIedA4xYfxTT1A/zh-cn_image_0000002838366909.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=5445A7713EA4545DC23CDC7CE951D575A96366081EE218C1145AFB8B215FB0F6 "单击放大")
