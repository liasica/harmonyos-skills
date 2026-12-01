---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-kit-assistant
title: 快速插入场景化代码片段
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 快速插入场景化代码片段
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:15+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:2abb94999200340dbbba4453d9ab76ae447af71d9842d0d77c1b6db97c1c0c1b
---

DevEco Studio提供Kit Assistant能力，支持通过拖拽方式将基础的场景化控件/代码片段插入ArkTS工程中，减少高频场景代码的编写时间。

1. 在菜单栏点击**View > Tool Windows > Kit Assistant**，或使用快捷键**Alt + K**（macOS为**O****ption + K**），进入Kit Assistant页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/wOSmH8smSn2ivMNl6phMmg/zh-cn_image_0000002821823355.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=661895C4818C655F46352CFCEC41A5E82C357AEAAE77081590CBB1A5ADC2591B)
2. 在左侧目录中支持搜索、查看不同Kit提供的场景化控件或代码片段。Kit Assistant面板右侧展示该控件的使用约束、适用场景等详细信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/Jw0vrjYKTFuX94FaQi3UVA/zh-cn_image_0000002792863442.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3CD04F9F139993218BD50448F673875ADF98082D3EA1B5F6AAD7ED5BCD5B216)
3. 在目录中点击选中需要的控件或功能代码，并拖拽至.ets文件中适当位置，即可在当前位置插入相应的代码片段。

   **说明** 

   若当前编辑器打开的文件或所在的模块，存在某些Kit能力不支持的设备类型/API版本/工程模型，或某些Kit能力或控件不支持在元服务工程中使用，则Kit Assistant目录中该Kit能力或控件将置灰并无法成功拖拽。
