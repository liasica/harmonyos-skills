---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer-history-reports
title: 管理体检报告
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 管理体检报告
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:48+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:acd15a0ed531885ff04e0e04385acf258b7fdd98b026680e074ccf986d27f615
---

AppAnalyzer支持查看、导出、导入体检报告，具体如下。

## 查看报告

### DevEco Studio 6.0.1 Beta1及以上版本

1. 在DevEco Studio中，点击菜单栏**Tools >** **AppAnalyzer**，弹出AppAnalyzer页面。
2. 点击底部**History**按钮，可查看体检报告卡片，点击卡片可跳转至详细的体检报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/_JesGN_hSHK_7nj-kJXUOg/zh-cn_image_0000002793023294.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0A27513120B0AC04848EA0E8D2CC10F168F5F22162A7500F7D9A24AF9148A9C)

### DevEco Studio 6.0.1 Beta1以下版本

1. 在DevEco Studio中，点击菜单栏**Tools >** **AppAnalyzer**，弹出AppAnalyzer页面。
2. 点击底部**历史记录**按钮，可查看最近15次的体检报告记录，点击时间戳可跳转至详细的体检报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/sTnT3VrsSfaLTA9p6iIamg/zh-cn_image_0000002792863324.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BA55ADD96632F81DDD84E689CF45BB1E665F70ADF48AE304958B0F412572D66)

## 导出报告

从DevEco Studio 6.1.0 Release版本开始，AppAnalyzer支持导出体检报告，以实现报告的共享。使用该功能，需要满足以下条件。

* 支持导出场景化体检、规则体检、上架前体检这三种体检方式的报告。
* 历史版本生成的体检报告不支持导出，仅DevEco Studio 6.1.0 Release及以上版本生成的体检报告才支持导出。

操作步骤如下：

1. 点击AppAnalyzer底部的**History**按钮，选择符合条件的报告卡片进入报告页面，点击右上角的**Export**按钮，选择需要保存的路径，点击**OK**后，等待报告导出。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/FNWw6qrITdqWq6h3QvesNw/zh-cn_image_0000002821743235.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=182D430C13827A4D97F4A9E6352AB4AA139CD94A2A1CB3607B29F3079D407F04)
2. 报告导出成功后，在DevEco Studio右下角会弹框提示，点击**View the report**可打开报告保存的路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/mB1GyI3AS3SvCQlhDhCuUQ/zh-cn_image_0000002792863328.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C160646570F09627C46AC3B822392FB6B690B45C204449DF476864F1B4547C3)

## 导入报告

从DevEco Studio 6.1.0 Release版本开始，如需查看他人的体检报告，可使用导入报告功能，需要满足以下条件。

* 支持导入场景化体检、规则体检、上架前体检这三种体检方式的报告。如需导入DevEco Testing的报告，请查看[导入DevEco Testing的检测报告进行诊断](ide-app-analyzer-testing.md)。
* 导入报告使用的DevEco Studio版本，要求不低于导出报告时使用的版本，仅校验版本号前两位，例如6.1.x.x导出的报告，可以在6.1.x.x及以上版本中导入。

操作步骤如下：

1. 点击AppAnalyzer底部的**History**按钮，点击右上角的**Import** **> Analyzer Report**，根据界面提示，确保即将导入的报告满足相关要求。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/iY8BGXunSGiLbO0guDj80w/zh-cn_image_0000002821743231.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=325259150FDE96278556D05452959DD60E077446CF9D276F7C6B230DCA275369)
2. 选择本地的体检报告zip文件，点击**OK**后，等待报告导入。导入成功后，AppAnalyzer会自动打开报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/GcIIR15tSSKgdMIPIB3gAg/zh-cn_image_0000002792863326.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF0B6E5053781859345ADFA77285E0642C0B59DBA1AB9AB101DEAB0F9A205360)
