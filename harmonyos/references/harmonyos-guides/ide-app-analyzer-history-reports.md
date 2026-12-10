---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer-history-reports
title: 管理体检报告
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 管理体检报告
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:49+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:b9508746bb9c058dfb0b7ae38b285248c8d14ed19dc922fe88d6104bbe01bda8
---

AppAnalyzer支持查看、导出、导入体检报告，具体如下。

## 查看报告

### DevEco Studio 6.0.1 Beta1及以上版本

1. 在DevEco Studio中，点击菜单栏**Tools >** **AppAnalyzer**，弹出AppAnalyzer页面。
2. 点击底部**History**按钮，可查看体检报告卡片，点击卡片可跳转至详细的体检报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/Aivco8KKQXCle8wWMRdPlw/zh-cn_image_0000002793023294.png?HW-CC-KV=V1&HW-CC-Date=20261210T084749Z&HW-CC-Expire=31536000000&HW-CC-Sign=0530DB28674DBE262D2517E0ABDD467E6E970B562282C9F16121E6907667A83F)

### DevEco Studio 6.0.1 Beta1以下版本

1. 在DevEco Studio中，点击菜单栏**Tools >** **AppAnalyzer**，弹出AppAnalyzer页面。
2. 点击底部**历史记录**按钮，可查看最近15次的体检报告记录，点击时间戳可跳转至详细的体检报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/6vPzJvvSSz6TE2qr9v7jkA/zh-cn_image_0000002792863324.png?HW-CC-KV=V1&HW-CC-Date=20261210T084749Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AFAF8DF2A5DB42B96339A665A41FE4656E06F10231C2B3B0562F55FFD354E27)

## 导出报告

从DevEco Studio 6.1.0 Release版本开始，AppAnalyzer支持导出体检报告，以实现报告的共享。使用该功能，需要满足以下条件。

* 支持导出场景化体检、规则体检、上架前体检这三种体检方式的报告。
* 历史版本生成的体检报告不支持导出，仅DevEco Studio 6.1.0 Release及以上版本生成的体检报告才支持导出。

操作步骤如下：

1. 点击AppAnalyzer底部的**History**按钮，选择符合条件的报告卡片进入报告页面，点击右上角的**Export**按钮，选择需要保存的路径，点击**OK**后，等待报告导出。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/-xNm2rQVTjGIU-YpC0M3ww/zh-cn_image_0000002821743235.png?HW-CC-KV=V1&HW-CC-Date=20261210T084749Z&HW-CC-Expire=31536000000&HW-CC-Sign=985E718F2B063CB235EDC15EDBA0F3D1EDB8C20D8F6436AD1B71BD16F9FCBD9D)
2. 报告导出成功后，在DevEco Studio右下角会弹框提示，点击**View the report**可打开报告保存的路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/txvIJq9bQ3Sxb5P5ZhbJ-g/zh-cn_image_0000002792863328.png?HW-CC-KV=V1&HW-CC-Date=20261210T084749Z&HW-CC-Expire=31536000000&HW-CC-Sign=50889C8F9973EBA94ED6A9CC13769A8D10FDC090C576A1151335BDE959C0F252)

## 导入报告

从DevEco Studio 6.1.0 Release版本开始，如需查看他人的体检报告，可使用导入报告功能，需要满足以下条件。

* 支持导入场景化体检、规则体检、上架前体检这三种体检方式的报告。如需导入DevEco Testing的报告，请查看[导入DevEco Testing的检测报告进行诊断](ide-app-analyzer-testing.md)。
* 导入报告使用的DevEco Studio版本，要求不低于导出报告时使用的版本，仅校验版本号前两位，例如6.1.x.x导出的报告，可以在6.1.x.x及以上版本中导入。

操作步骤如下：

1. 点击AppAnalyzer底部的**History**按钮，点击右上角的**Import** **> Analyzer Report**，根据界面提示，确保即将导入的报告满足相关要求。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/VKkXEU6SRqm03yY3iLPk8w/zh-cn_image_0000002821743231.png?HW-CC-KV=V1&HW-CC-Date=20261210T084749Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C8239390B733CC8F90E8C996A87F2CB4FABD557DDBE17E249E7A0ED4528960C)
2. 选择本地的体检报告zip文件，点击**OK**后，等待报告导入。导入成功后，AppAnalyzer会自动打开报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/mvjixURYRhS934hdN-Iujw/zh-cn_image_0000002792863326.png?HW-CC-KV=V1&HW-CC-Date=20261210T084749Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D63EBB2C8500A53CCB46566003B909010A425921E5FD2322A6E53BE6C992334)
