---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-deployfunc
title: 部署函数
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 开发云侧工程 > 开发云函数 > 部署函数
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:06+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:e87db533887b3fc892c1573bfe74ddcebff1c121886a06bf7b060f1f1805f6a1
---

完成函数代码开发后，您可将函数部署到HarmonyOS 开发者中心，支持单个部署和批量部署。

单个部署仅部署选中的函数，批量部署则会将整个“cloudfunctions”目录下的所有函数同时部署到HarmonyOS 开发者中心。

下文以部署单个函数“my-cloud-function”为例，介绍如何部署函数。

1. 右击“my-cloud-function”函数目录，选择“Deploy 'my-cloud-function'”。

   **说明** 

   如需批量部署多个函数，右击“cloudfunctions”目录，选择“Deploy Cloud Functions”即可部署该目录下所有函数。如“cloudfunctions”目录下同时存在云函数和云对象，云函数和云对象将会被一起部署到HarmonyOS 开发者中心。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/B0bwn2ZSQi2wZeskPDcd5A/zh-cn_image_0000002179498368.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0B3AE5C95B13B00DD11DD128075DB6EB283FF4F2D79443F0EEF66BE701D9C04)
2. 您可在底部状态栏右侧查看函数打包与部署进度。

   请您耐心等待，直至出现“Deploy successfully”消息，表示当前函数已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/ygqAVWvSQ5C-BzrUCvuuFg/zh-cn_image_0000002179498360.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=47E0977067D65EA504B69728BA61FC590D699A86377805C18B9D38CE4464CA7C)
3. 在菜单栏选择“Tools > CloudDev”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/zQofPwLYQVyDMAa43aw7Uw/zh-cn_image_0000002214858997.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=C361B0716FBDC744E693B71B56B4CA09D0AB57FC6ABBF75758BEDBDC4687B83A)
4. 在打开的CloudDev面板中，点击“Serverless > Cloud Functions”下的“Go to console”，进入当前项目的云函数服务页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/CDQL-TIWSGylikiJ35Nztg/zh-cn_image_0000002214704617.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF4661A40B574782341653DA6A1132F8DB772BF937721AEA5FD67A72B5B91461)
5. 查看到“my-cloud-function”函数已成功部署至HarmonyOS 开发者中心，函数名称与本地工程的函数目录名相同。

   部署成功后，您便可以从端侧调用云函数了，具体请参见[在端侧调用云函数](agc-harmonyos-clouddev-invokecloudfunc.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/UkLYFcbrTeeVnZ0e3E_iFQ/zh-cn_image_0000002179338680.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CC6BD64A9814717271B335E0AFCE3B3EDE41A108F2A9C35597F601BB7FF4011)
