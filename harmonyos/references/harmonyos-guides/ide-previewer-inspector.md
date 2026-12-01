---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-previewer-inspector
title: Inspector双向预览
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 界面预览 > Inspector双向预览
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:15+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:96a9bc65476ac32bf798ef14f46241e09875668f7cdf51223b6a360a07cabcbb
---

DevEco Studio提供HarmonyOS应用/元服务的UI预览界面与源代码文件间的双向预览功能，支持ets文件与预览器界面的双向预览。使用双向预览功能时，需要在预览器界面单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/ZKsa7f8zTUuGT19mQo4woA/zh-cn_image_0000002821822895.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=55DED55960BA4C51D89E2E543A05EF0C232883EC22D53B02A710BE466B27C293)图标打开双向预览功能。

**说明** 

不支持服务卡片的双向预览功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/lOAtD0o8R9yJqCasbvIcoA/zh-cn_image_0000002821822893.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0BFD4D4562B7E853AE528E9922F64752253749E54236B70942FAFFF27CB8BF2 "点击放大")

开启双向预览功能后，支持代码编辑器、UI界面和组件树三者之间的联动：

* 选中预览器UI界面中的组件，则组件树上对应的组件将被选中，同时代码编辑器中的布局文件中对应的代码块高亮显示。
* 选中布局文件中的代码块，则在UI界面会高亮显示，组件树上的组件节点也会呈现被选中的状态。
* 选中组件树中的组件，则对应的代码块和UI界面也会高亮显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/qcdMuE-0R7q0OvJSi2Tr_Q/zh-cn_image_0000002821822891.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D289B5DDEB64D899FFACAE989FFC1683829C49A120FFA74BFAAC774D6953CCC "点击放大")

在预览界面还可以通过组件的属性面板修改属性或样式，修改后，预览器会自动同步到代码编辑器中修改源码，并实时刷新UI界面；同样的，在代码编辑器中修改源码，也会实时刷新UI界面，并更新组件树信息及组件属性。

**说明** 

* 如果组件有做数据绑定，则其属性不支持在属性面板修改。
* 如果界面有使用动画效果或者带动画效果组件，则其属性不支持在属性面板修改。
* 多设备预览时，不支持双向预览。
