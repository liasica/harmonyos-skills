---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-import-module
title: 导入和引用模块
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 导入和引用模块
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:04+08:00
doc_updated_at: 2026-06-24
content_hash: sha256:37345ec00736d494d17159298402402748e6e965113ebcd7aef3340263c10700
---

DevEco Studio支持通过以下两种方式导入其他工程下的模块：

1. 通过[Import Module](ide-import-module.md#section14353041183813)功能，将其他HarmonyOS模块的功能代码复制到当前工程中；当前仅支持FA模型的模块导入到FA模型，Stage模型的模块导入到Stage模型。不支持FA模型的模块导入到Stage模型，或Stage模型的模块导入到FA模型。
2. 通过在[srcPath字段下配置相对路径](ide-import-module.md#section12737181153918)的方式引用其他工程下的模块，该方式仅引用模块相关信息，不会将模块代码完全复制至本地。当前支持引用其他工程下的HAR和HSP模块。

## 导入模块

1. 在菜单栏单击**File > New > Import... > Import Module。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/372FyfY6Sw-xoEiSVdE7ww/zh-cn_image_0000002821822977.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B6397949E4AC834158179840994E338DB38C26F8E64748FF4A0204764CBAE76)
2. 选择导入的模块。

   在指定路径下，选择导入的模块，单击**OK**。导入的模块可以为文件夹，也可以为zip格式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/vCOl3ItvSGyFQftSJFydyw/zh-cn_image_0000002793023030.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECF663A4FB75037ABFE27769015E0662ABA396ADD51BD79F8DE1E50E3FCDC37A)

## 引用模块

在工程级build-profile.json5文件中，如下图所示在modules > srcPath字段下配置工程外模块的相对路径，即可引用模块相关信息，不会将模块代码完全复制至本工程中。当前支持引用其他工程下的HAR和HSP模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/ScnzfLWySTqRDatARGscnQ/zh-cn_image_0000002793023026.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAAC8DC90A4DC3676399741F2E28C163D22E0CB194F240C720972E7BE1217863)
