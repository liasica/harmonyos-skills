---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer-history-reports
title: 管理体检报告
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 管理体检报告
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:19+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:7b8f8f34cf1824362025da9c640532b16a1c9266d01cc2fc347fab6ca4637fd9
---

AppAnalyzer支持查看、导出、导入体检报告，具体如下。

## 查看报告

### DevEco Studio 6.0.1 Beta1及以上版本

1. 在DevEco Studio中，点击菜单栏**Tools >** **AppAnalyzer**，弹出AppAnalyzer页面。
2. 点击底部**History**按钮，可查看体检报告卡片，点击卡片可跳转至详细的体检报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/vVx7XVfJQ3-sx9jTt9xkAg/zh-cn_image_0000002793023294.png?HW-CC-KV=V1&HW-CC-Date=20261201T092119Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C8B582579B4321C26DB056B7D8380BC7D97DCA8F1AABDDBCAE886B9C0AA3BDC)

### DevEco Studio 6.0.1 Beta1以下版本

1. 在DevEco Studio中，点击菜单栏**Tools >** **AppAnalyzer**，弹出AppAnalyzer页面。
2. 点击底部**历史记录**按钮，可查看最近15次的体检报告记录，点击时间戳可跳转至详细的体检报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/b2J7PAQlQcq8zdV4g2a2Hw/zh-cn_image_0000002792863324.png?HW-CC-KV=V1&HW-CC-Date=20261201T092119Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD8D65AEBC9A26C130A9464AA0F0F3A6AF738A3AA7F297056572D6C0391CAEB4)

## 导出报告

从DevEco Studio 6.1.0 Release版本开始，AppAnalyzer支持导出体检报告，以实现报告的共享。使用该功能，需要满足以下条件。

* 支持导出场景化体检、规则体检、上架前体检这三种体检方式的报告。
* 历史版本生成的体检报告不支持导出，仅DevEco Studio 6.1.0 Release及以上版本生成的体检报告才支持导出。

操作步骤如下：

1. 点击AppAnalyzer底部的**History**按钮，选择符合条件的报告卡片进入报告页面，点击右上角的**Export**按钮，选择需要保存的路径，点击**OK**后，等待报告导出。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/11ar73bGRN6-ZqUA4Uhs4w/zh-cn_image_0000002821743235.png?HW-CC-KV=V1&HW-CC-Date=20261201T092119Z&HW-CC-Expire=31536000000&HW-CC-Sign=761F8C15EE23946F4B9076C05C5DE2997F1E8BAD638FD44A852C63199FA30E26)
2. 报告导出成功后，在DevEco Studio右下角会弹框提示，点击**View the report**可打开报告保存的路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/RaLppmKYS0WPJYJmS1_8BQ/zh-cn_image_0000002792863328.png?HW-CC-KV=V1&HW-CC-Date=20261201T092119Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E8E6FFA56E88211772D51CADAA798EDB378FCFF9C0D4F9E5A9F3BC659A16EFC)

## 导入报告

从DevEco Studio 6.1.0 Release版本开始，如需查看他人的体检报告，可使用导入报告功能，需要满足以下条件。

* 支持导入场景化体检、规则体检、上架前体检这三种体检方式的报告。如需导入DevEco Testing的报告，请查看[导入DevEco Testing的检测报告进行诊断](ide-app-analyzer-testing.md)。
* 导入报告使用的DevEco Studio版本，要求不低于导出报告时使用的版本，仅校验版本号前两位，例如6.1.x.x导出的报告，可以在6.1.x.x及以上版本中导入。

操作步骤如下：

1. 点击AppAnalyzer底部的**History**按钮，点击右上角的**Import** **> Analyzer Report**，根据界面提示，确保即将导入的报告满足相关要求。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/vhoHZesrSg-uCMfiLwyrUg/zh-cn_image_0000002821743231.png?HW-CC-KV=V1&HW-CC-Date=20261201T092119Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCEF644204CB754D36F0617BA0C662CEE8C4CBEFFA7D3E832317E38897CB832D)
2. 选择本地的体检报告zip文件，点击**OK**后，等待报告导入。导入成功后，AppAnalyzer会自动打开报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/lFi-5z7bT2KDDVLVut7Q_w/zh-cn_image_0000002792863326.png?HW-CC-KV=V1&HW-CC-Date=20261201T092119Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC38653E4784C6CB03BD47EDB73BD1FD562269DC0E179014657246DB49A02AF0)
