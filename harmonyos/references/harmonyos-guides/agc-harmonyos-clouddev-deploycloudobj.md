---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-deploycloudobj
title: 部署云对象
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 开发云侧工程 > 开发云对象 > 部署云对象
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:27+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:7c42bb21b49c212660a2e32a5d91614d0431030c904355d66a64ff3fcbcfcedf
---

完成云对象代码开发后，您可将云对象部署到HarmonyOS 开发者中心，支持单个部署和批量部署。

单个部署仅部署选中的云对象，批量部署则会将整个“cloudfunctions”目录下的所有云对象同时部署到HarmonyOS 开发者中心。

下文以部署单个云对象“my-cloud-object”为例，介绍如何部署云对象。

1. 右击“my-cloud-object”云对象目录，选择“Deploy 'my-cloud-object'”。

   **说明** 

   如需批量部署多个云对象，右击“cloudfunctions”目录，选择“Deploy Cloud Functions”即可部署该目录下所有云对象。如“cloudfunctions”目录下同时存在云函数和云对象，云函数和云对象将会被一起部署到HarmonyOS 开发者中心。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/Dku6yg2zSq26Sp24aAaTKA/zh-cn_image_0000002179338528.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D247F508B93038BC24E18EA87AB3D7F769B5FC86A558B8233FD4E7DB85619E6)
2. 您可在底部状态栏右侧查看云对象打包与部署进度。

   请您耐心等待，直至出现“Deploy successfully”消息，表示当前云对象已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/vwlHtDU5S5K38xJk7_MIEA/zh-cn_image_0000002214704473.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=B37A0432276B03F3171B8BE88EA9C056E3B2DD3DC0F693FCB6F78E3BE1403DF8)
3. 在菜单栏选择“Tools > CloudDev”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/4fc1gPVmRqeBpzHZDXWtVg/zh-cn_image_0000002179498224.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA7CA21EB67C190A18331BAE0E2201E95A56ABDDA4692637316DDDA0FE521529)
4. 在打开的CloudDev面板中，点击“Serverless > Cloud Functions”下的“Go to console”，进入当前项目的云函数服务页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/Zy3MscwjTeWZMhK1yzdH-g/zh-cn_image_0000002214858857.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=F94B3EBC35A0E554720D3A922AC401AB6119F64DE8785C0FEB4E72F715DD10A1)
5. 查看到“my-cloud-object”云对象已成功部署至HarmonyOS 开发者中心，云对象名称与本地工程的云对象目录名相同。

   部署成功后，您便可以从端侧调用云对象了，具体请参见[在端侧调用云对象](agc-harmonyos-clouddev-invokecloudobj.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/CdJjeg99T7yL9GcXWaN3-w/zh-cn_image_0000002179338540.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6D5387A2EB1B368A53ED6E15F201D536114AF556640EC668DC318E5CFA81C6B)
