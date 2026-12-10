---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-createcloudobj
title: 创建云对象
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 开发云侧工程 > 开发云对象 > 创建云对象
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:37+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:c6d5a0ebd8cea72fabf92c0a40fd5eeddb2d0f0cdb488a157c3589690e4c9ab0
---

首先您需要在云侧工程下创建云对象。

1. 右击“cloudfunctions”目录，选择“New > Cloud Function”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/TctR3JMLQmO3ROgFpNdd3A/zh-cn_image_0000002383015456.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A6587494B4AC9D6F9A612C6F708454E556BF0861B50AB90DC6EBA9E0EECE0D2)
2. 在“Select the Cloud Function Type”栏选择“Cloud Object”，输入云对象名称（如“my-cloud-object”），点击“OK”。

   与云函数名一样，云对象名称长度2-63个字符，仅支持小写英文字母、数字、中划线（-），首字符必须为小写字母，结尾不能为中划线（-）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/hFpsppp5RPeD5XOs6L_ADw/zh-cn_image_0000002179498304.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD792C1A931F5D637B9A514CCAE22708594AA7F8A1B76054E510500F878521AB)

   “cloudfunctions”目录下生成新建的云对象目录，目录下主要包含如下文件：
   * 云对象配置文件“function-config.json”：包含handler、触发器等信息。
     + handler: 云对象的入口模块及云对象导出的类，通过“.”连接。
     + functionType：表示函数类型，“0”表示云函数，“1”表示云对象。
     + triggers：定义了云对象使用的触发器类型，当前云对象仅支持HTTP触发器。

     **说明** 

     云对象的配置文件“function-config.json”不建议手动修改，否则将导致云对象部署失败或其它错误。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/v8msyjBiTmiXo-lPWI0vQQ/zh-cn_image_0000002214858949.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=50EF1C55E818ACF72675CBD320A1BDE08CC495CD01FFD9F6B287F004C2528EBE)
   * 云对象入口文件“*xxx*.ts”（如“myCloudObject.ts”）：在此文件中编写云对象代码。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/u0UYWxSkStyjUWqmcoWdsA/zh-cn_image_0000002214704565.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DCE6E64A898F31BBE15A400FFC4E9DD3568F37AA66BB587DE662651BE0477B6)
   * 云对象依赖配置文件“package.json”：在此文件中添加依赖。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/miRMuFdRRyeErq7qEl6j9g/zh-cn_image_0000002179338620.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C5D21C70AA13D9D5B05C70599DA49420959F019C69489C4BB06EDA8130B8724)
