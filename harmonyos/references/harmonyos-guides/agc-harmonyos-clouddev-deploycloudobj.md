---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-deploycloudobj
title: 部署云对象
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 开发云侧工程 > 开发云对象 > 部署云对象
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:09+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:6f7f048822390627039ee401c80092b5d063a9d29c83e652910f72520bdd59dd
---

完成云对象代码开发后，您可将云对象部署到HarmonyOS 开发者中心，支持单个部署和批量部署。

单个部署仅部署选中的云对象，批量部署则会将整个“cloudfunctions”目录下的所有云对象同时部署到HarmonyOS 开发者中心。

下文以部署单个云对象“my-cloud-object”为例，介绍如何部署云对象。

1. 右击“my-cloud-object”云对象目录，选择“Deploy 'my-cloud-object'”。

   **说明** 

   如需批量部署多个云对象，右击“cloudfunctions”目录，选择“Deploy Cloud Functions”即可部署该目录下所有云对象。如“cloudfunctions”目录下同时存在云函数和云对象，云函数和云对象将会被一起部署到HarmonyOS 开发者中心。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/_gHKEahoRrKZB-dd_g2SRw/zh-cn_image_0000002179338528.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D9CB0B886E6F5D1D3748E05D15398CACED5AC9E22EAD08E97CA005D9D07372D)
2. 您可在底部状态栏右侧查看云对象打包与部署进度。

   请您耐心等待，直至出现“Deploy successfully”消息，表示当前云对象已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/VuKncRpoTkC3zA6WNFiIdg/zh-cn_image_0000002214704473.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE597D9C06591D91991B659C001F6D35833182235034F5334447B623758E4FFC)
3. 在菜单栏选择“Tools > CloudDev”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/7FPGuLpwR9SBgFOkbBx48w/zh-cn_image_0000002179498224.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=24A6AEC8365CBAE2314E6A0DDA0641857EF3897EE1FD0C1DA19C4F23090470B8)
4. 在打开的CloudDev面板中，点击“Serverless > Cloud Functions”下的“Go to console”，进入当前项目的云函数服务页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/Of04ObzXQCWmMspTw1lPeg/zh-cn_image_0000002214858857.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=71D81FC84E6CC6D3E91771052D2B10E27FE825563BAD7E20EB2C6662F963BC2A)
5. 查看到“my-cloud-object”云对象已成功部署至HarmonyOS 开发者中心，云对象名称与本地工程的云对象目录名相同。

   部署成功后，您便可以从端侧调用云对象了，具体请参见[在端侧调用云对象](agc-harmonyos-clouddev-invokecloudobj.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/uliyAxMsSFSzgViMuqE8HQ/zh-cn_image_0000002179338540.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=C496D4966634AA3E927D4E96D568F72A46F4FB82051386F7C0EAF2D0FCD0BB9C)
