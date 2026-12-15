---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-deploycloudobj
title: 部署云对象
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 开发云侧工程 > 开发云对象 > 部署云对象
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:37+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:912938a7082c72a77f3d4e8d68ca188ef454f26f92f937dc1fc4d43242a495e1
---

完成云对象代码开发后，您可将云对象部署到HarmonyOS 开发者中心，支持单个部署和批量部署。

单个部署仅部署选中的云对象，批量部署则会将整个“cloudfunctions”目录下的所有云对象同时部署到HarmonyOS 开发者中心。

下文以部署单个云对象“my-cloud-object”为例，介绍如何部署云对象。

1. 右击“my-cloud-object”云对象目录，选择“Deploy 'my-cloud-object'”。

   **说明** 

   如需批量部署多个云对象，右击“cloudfunctions”目录，选择“Deploy Cloud Functions”即可部署该目录下所有云对象。如“cloudfunctions”目录下同时存在云函数和云对象，云函数和云对象将会被一起部署到HarmonyOS 开发者中心。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/CHVi6V8YSxSyG8tmB3pStg/zh-cn_image_0000002179338528.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=29481B7F398EAC63AA2A9264D488B48A72867F7BC8C13AE647585112F4F34030)
2. 您可在底部状态栏右侧查看云对象打包与部署进度。

   请您耐心等待，直至出现“Deploy successfully”消息，表示当前云对象已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/07xyfgesRXCmapYl7nHmbg/zh-cn_image_0000002214704473.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=75477728632A0A98C61DFB1823884C1255DFA1DC83991F38DF2853FBC15347F6)
3. 在菜单栏选择“Tools > CloudDev”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/D8ZtIuWfQhyimX6XtmYmmA/zh-cn_image_0000002179498224.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A7CF5A1A96F67DDA158713BDF6C1EF71796CE6970D13ED5E6E6843A8152CAD0)
4. 在打开的CloudDev面板中，点击“Serverless > Cloud Functions”下的“Go to console”，进入当前项目的云函数服务页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/SOJeIE-rTke9L6XjSdEyFw/zh-cn_image_0000002214858857.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE13E83AF27F99A30665B69406523B14F0C8ABDA072526FAAAB9577F023B7E87)
5. 查看到“my-cloud-object”云对象已成功部署至HarmonyOS 开发者中心，云对象名称与本地工程的云对象目录名相同。

   部署成功后，您便可以从端侧调用云对象了，具体请参见[在端侧调用云对象](agc-harmonyos-clouddev-invokecloudobj.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/lV7t5tqaTOyzGTmvl8-P5A/zh-cn_image_0000002179338540.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=1797F282990511A15DAD826327877C7F2F154F03243201919932B8F3C3A1DB4A)
