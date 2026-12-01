---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-previewer-arkui-inspector
title: 查看应用组件树
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 使用多设备预览器运行应用 > 查看应用组件树
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:35+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:73703fbf04d5a5d3976417cc64d77fccf2df8b743bd665e0c51654a5866ac2b7
---

开发者可以在多设备预览器中从运行模式切换至预览模式，实时查看当前应用所对应的组件树，并支持跳转至对应代码，快速分析定位UI界面存在的问题。

预览模式支持的功能包括：

* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* UI组件源码跳转，选中UI组件后点击源码跳转按钮即可跳转至源码位置。

## 使用约束

* 跳转代码需要启用源码行跳转功能，启用方法请参考[UI组件源码跳转](ide-hmos-arkui-inspector.md#section44774145517)。

## 操作步骤

1. 点击多设备预览器界面下方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/TW-SlQywT7mnPvFPEWHQuQ/zh-cn_image_0000002791840982.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F18908C9CA37BD8E33AF71428E7381D838B12812B0BA76FFEC955AE9431A8EE)图标进入预览模式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/0nGcFC74S3uRrs2H9KzI_g/zh-cn_image_0000002792000952.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD3D0583C1B120BA31B7936DBCDE4985119C2EC9D1BAA5E1A8992F49FC0E605C)
2. 在预览界面中可以查看当前页面的组件树和各个属性，支持组件搜索，展开和折叠组件树。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/0M--Up0nQGGkSLTpXlMIIA/zh-cn_image_0000002820680917.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BAED7AC5C3F1FCB252156ED8451458EAF115C6288D5123E6869CD235BD31575 "点击放大")
3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/RFT8ABqdSrOxkJ3xkH7LBw/zh-cn_image_0000002791840986.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA460EFF50F75FB8CBD0FE5AB44CE5EBC828B51CB51F825F82525508716240F5)图标，勾选**显示统计数据**，可显示组件树节点信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/HaumKJLwSt-8aYb1eIHtGA/zh-cn_image_0000002820720921.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=4347E3108813331DE90E8413DCEC7170E65F26B9D53804E8F41B1A26F90A0A31 "点击放大")
4. 选择要进行源码跳转的UI组件，在组件属性详情面板显示源码跳转链接，点击链接即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/GofWhssAT9ePqZgYpdgWaQ/zh-cn_image_0000002820720919.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9A3FF68C98F4D346C043793616D3FCF57FE208CF02BA22A0D4C88885D1FFB70 "点击放大")
