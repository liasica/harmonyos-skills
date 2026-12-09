---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-import-module
title: 导入和引用模块
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 导入和引用模块
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:06+08:00
doc_updated_at: 2026-06-24
content_hash: sha256:cd3f944d00f6f9fa64195063a19bb9d4e602f58097c1590a4a49739ccb28b814
---

DevEco Studio支持通过以下两种方式导入其他工程下的模块：

1. 通过[Import Module](ide-import-module.md#section14353041183813)功能，将其他HarmonyOS模块的功能代码复制到当前工程中；当前仅支持FA模型的模块导入到FA模型，Stage模型的模块导入到Stage模型。不支持FA模型的模块导入到Stage模型，或Stage模型的模块导入到FA模型。
2. 通过在[srcPath字段下配置相对路径](ide-import-module.md#section12737181153918)的方式引用其他工程下的模块，该方式仅引用模块相关信息，不会将模块代码完全复制至本地。当前支持引用其他工程下的HAR和HSP模块。

## 导入模块

1. 在菜单栏单击**File > New > Import... > Import Module。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/aIBcn_pqSjy6_v5uEGvPww/zh-cn_image_0000002821822977.png?HW-CC-KV=V1&HW-CC-Date=20261209T043906Z&HW-CC-Expire=31536000000&HW-CC-Sign=310E85B8D19C07A689761A9356C84DEDC7D5E80E24256BA16A4EE7CED0CDDD60)
2. 选择导入的模块。

   在指定路径下，选择导入的模块，单击**OK**。导入的模块可以为文件夹，也可以为zip格式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/c-j_NLRGQuKLcCdL7zZKtw/zh-cn_image_0000002793023030.png?HW-CC-KV=V1&HW-CC-Date=20261209T043906Z&HW-CC-Expire=31536000000&HW-CC-Sign=201A39EFC2828A75595B4F27633659E2C43C6903A0499655948D9283AFE2A336)

## 引用模块

在工程级build-profile.json5文件中，如下图所示在modules > srcPath字段下配置工程外模块的相对路径，即可引用模块相关信息，不会将模块代码完全复制至本工程中。当前支持引用其他工程下的HAR和HSP模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/Xsao30-jRrOayEB1ZyMesQ/zh-cn_image_0000002793023026.png?HW-CC-KV=V1&HW-CC-Date=20261209T043906Z&HW-CC-Expire=31536000000&HW-CC-Sign=431027AF5B2B865750ABF7C1CDB098B3145AA1A959ADB89C755FD0832B411D76)
