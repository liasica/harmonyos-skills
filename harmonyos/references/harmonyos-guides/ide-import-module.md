---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-import-module
title: 导入和引用模块
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 导入和引用模块
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:34+08:00
doc_updated_at: 2026-06-24
content_hash: sha256:2cb67f403b2d29e23b75c16eae078531167d1287ce2de0c6e2621d205627bc67
---

DevEco Studio支持通过以下两种方式导入其他工程下的模块：

1. 通过[Import Module](ide-import-module.md#section14353041183813)功能，将其他HarmonyOS模块的功能代码复制到当前工程中；当前仅支持FA模型的模块导入到FA模型，Stage模型的模块导入到Stage模型。不支持FA模型的模块导入到Stage模型，或Stage模型的模块导入到FA模型。
2. 通过在[srcPath字段下配置相对路径](ide-import-module.md#section12737181153918)的方式引用其他工程下的模块，该方式仅引用模块相关信息，不会将模块代码完全复制至本地。当前支持引用其他工程下的HAR和HSP模块。

## 导入模块

1. 在菜单栏单击**File > New > Import... > Import Module。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/vkK3AU-aQJ6bzSNOrieuqw/zh-cn_image_0000002838712175.png?HW-CC-KV=V1&HW-CC-Date=20261223T001534Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDD0992278127C4D830DE6901C6C745CAE01262E3A585C68032E36F33E424048)
2. 选择导入的模块。

   在指定路径下，选择导入的模块，单击**OK**。导入的模块可以为文件夹，也可以为zip格式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/MTNSb9AvR36KKSmNkJilPg/zh-cn_image_0000002838592157.png?HW-CC-KV=V1&HW-CC-Date=20261223T001534Z&HW-CC-Expire=31536000000&HW-CC-Sign=900D563F0D1D6E3305B9D3E58A23FAB53887A54F81E2B62BBD71767A4322B9D1)

## 引用模块

在工程级build-profile.json5文件中，如下图所示在modules > srcPath字段下配置工程外模块的相对路径，即可引用模块相关信息，不会将模块代码完全复制至本工程中。当前支持引用其他工程下的HAR和HSP模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/S7g9ImQqQDOvSR-ZtwqV0w/zh-cn_image_0000002810592240.png?HW-CC-KV=V1&HW-CC-Date=20261223T001534Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB17537D8145C6DE9616419DDF3A2AD3971A126C95E9C83046B9F245411D9EF2)
