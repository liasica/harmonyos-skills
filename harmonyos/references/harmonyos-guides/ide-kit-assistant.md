---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-kit-assistant
title: 快速插入场景化代码片段
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 快速插入场景化代码片段
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:46+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:dc199d02e782c0c11062e6c2aa661a66bcedf50258556da4928c5d29c6b74c72
---

DevEco Studio提供Kit Assistant能力，支持通过拖拽方式将基础的场景化控件/代码片段插入ArkTS工程中，减少高频场景代码的编写时间。

1. 在菜单栏点击**View > Tool Windows > Kit Assistant**，或使用快捷键**Alt + K**（macOS为**O****ption + K**），进入Kit Assistant页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/U15L5UCcQOua0CFxRgvv0w/zh-cn_image_0000002821823355.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=10AC577B94C61D124437819BDB4654A6D312375E3B84A18B150AD626F5A767B9)
2. 在左侧目录中支持搜索、查看不同Kit提供的场景化控件或代码片段。Kit Assistant面板右侧展示该控件的使用约束、适用场景等详细信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/wErZdHiEQjCkfbRepGr17Q/zh-cn_image_0000002792863442.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=211E3DDE39AF1709FF30CA4F7EF7C7E9069BF3E3664DE84300F558EBB55404A2)
3. 在目录中点击选中需要的控件或功能代码，并拖拽至.ets文件中适当位置，即可在当前位置插入相应的代码片段。

   **说明** 

   若当前编辑器打开的文件或所在的模块，存在某些Kit能力不支持的设备类型/API版本/工程模型，或某些Kit能力或控件不支持在元服务工程中使用，则Kit Assistant目录中该Kit能力或控件将置灰并无法成功拖拽。
