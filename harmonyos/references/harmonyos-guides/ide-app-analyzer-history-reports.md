---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer-history-reports
title: 管理体检报告
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 管理体检报告
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:38+08:00
doc_updated_at: 2026-12-29
content_hash: sha256:462edcd79b8cd48d65878e953c92614264b49de16a85c03606b2b85f945e7c6f
---

AppAnalyzer支持查看、导出、导入体检报告，具体如下。

## 查看报告

### DevEco Studio 6.0.1 Beta1及以上版本

1. 在DevEco Studio中，点击菜单栏**Tools >** **AppAnalyzer**，弹出AppAnalyzer页面。
2. 点击底部**History**按钮，可查看体检报告卡片，点击卡片可跳转至详细的体检报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/Uy6sFo8SRZSKr7lvG1G_AA/zh-cn_image_0000002793023294.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8455A0B33F7E9B6ECD81F7290646111A68D159DA6CAB36E81B3F64E786BA0B6)

### DevEco Studio 6.0.1 Beta1以下版本

1. 在DevEco Studio中，点击菜单栏**Tools >** **AppAnalyzer**，弹出AppAnalyzer页面。
2. 点击底部**历史记录**按钮，可查看最近15次的体检报告记录，点击时间戳可跳转至详细的体检报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/SKLDf4NKRCu9Oybjft2Rgg/zh-cn_image_0000002792863324.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0C0D1D7BBB6125B0A383F798FB123CF1A8544488978870A4BD8AE610AD10741)

## 导出报告

从DevEco Studio 6.1.0 Release版本开始，AppAnalyzer支持导出体检报告，以实现报告的共享。使用该功能，需要满足以下条件。

* 支持导出场景化体检、规则体检、上架前体检这三种体检方式的报告。
* 历史版本生成的体检报告不支持导出，仅DevEco Studio 6.1.0 Release及以上版本生成的体检报告才支持导出。

操作步骤如下：

1. 点击AppAnalyzer底部的**History**按钮，选择符合条件的报告卡片进入报告页面，点击右上角的**Export**按钮，选择需要保存的路径，点击**OK**后，等待报告导出。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/lfkavlZcT0OIeYplj8GNKQ/zh-cn_image_0000002821743235.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E2258EE7BE0F3FE887C4CE1DD48F54F19DA7A7F4B9667E0D50879B90744D941)
2. 报告导出成功后，在DevEco Studio右下角会弹框提示，点击**View the report**可打开报告保存的路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/VNJkllqqQGGWEQcQoXyloA/zh-cn_image_0000002792863328.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=318D976F22EBD72A6771EEDDDA801684F87396257EAA122969D7D30AB8DD6C41)

## 导入报告

从DevEco Studio 6.1.0 Release版本开始，如需查看他人的体检报告，可使用导入报告功能，需要满足以下条件。

* 支持导入场景化体检、规则体检、上架前体检这三种体检方式的报告。如需导入DevEco Testing的报告，请查看[导入DevEco Testing的检测报告进行诊断](ide-app-analyzer-testing.md)。
* 导入报告使用的DevEco Studio版本，要求不低于导出报告时使用的版本，仅校验版本号前两位，例如6.1.x.x导出的报告，可以在6.1.x.x及以上版本中导入。

操作步骤如下：

1. 有两种方式导入报告：
   * 方式一：从26.0.1版本开始，点击菜单栏**Tools >** **AppAnalyzer**，打开AppAnalyzer页面，点击**Import Report**，选择**Analyzer Report**，根据界面提示，确保即将导入的报告满足相关要求。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/K047gWgXTVqJzsbuTAhXvA/zh-cn_image_0000002818797416.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAFA89F3FC3D95FA743F55B6F288AA0667D4127F4C13F163D7D3B4A18690CE70)
   * 方式二：点击AppAnalyzer底部的**History**按钮，点击右上角的**Import** **> Analyzer Report**，根据界面提示，确保即将导入的报告满足相关要求。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/9CCENw9iSQaYMxN6-NIHMA/zh-cn_image_0000002846997101.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=38F1CDB95CF9771A3C8F0F75052ABA1C3A62531269F7F44085C520CC4E7BB8D7)
2. 选择本地的体检报告zip文件，点击**OK**后，等待报告导入。导入成功后，AppAnalyzer会自动打开报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/pI0PWs5YR0C5BIhm-G6V3g/zh-cn_image_0000002792863326.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=1157656163F7D494FA55009758D0F0F873C61131988CA9392A90F002C4897627)
