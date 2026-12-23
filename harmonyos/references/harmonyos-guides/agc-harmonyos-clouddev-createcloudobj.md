---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-createcloudobj
title: 创建云对象
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 开发云侧工程 > 开发云对象 > 创建云对象
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:36+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:8630a05a96e4b4340ac552e530708eb8154a4e2aa79144841c2291069ae3d36c
---

首先您需要在云侧工程下创建云对象。

1. 右击“cloudfunctions”目录，选择“New > Cloud Function”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/dCPE5OFcRfeQ3JXYG72liA/zh-cn_image_0000002383015456.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADF026E41723DEBB4C348E470104128664E5FE9CBDC08AF2B4D780D86B89172E)
2. 在“Select the Cloud Function Type”栏选择“Cloud Object”，输入云对象名称（如“my-cloud-object”），点击“OK”。

   与云函数名一样，云对象名称长度2-63个字符，仅支持小写英文字母、数字、中划线（-），首字符必须为小写字母，结尾不能为中划线（-）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/M_iK66DBSa2LIG7qB4ZaNg/zh-cn_image_0000002179498304.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B4A5C725899BD4D58BDA4E4C13DC8FB01FB29164FEA1FE75DBA98830CA9A3F1)

   “cloudfunctions”目录下生成新建的云对象目录，目录下主要包含如下文件：
   * 云对象配置文件“function-config.json”：包含handler、触发器等信息。
     + handler: 云对象的入口模块及云对象导出的类，通过“.”连接。
     + functionType：表示函数类型，“0”表示云函数，“1”表示云对象。
     + triggers：定义了云对象使用的触发器类型，当前云对象仅支持HTTP触发器。

     **说明** 

     云对象的配置文件“function-config.json”不建议手动修改，否则将导致云对象部署失败或其它错误。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/QmHH6PavSVG-DUapW4H-wA/zh-cn_image_0000002214858949.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AEC14A7978EE0C7C648BDE9618843F1F60069C4854B5E80EF8859966BF9247E)
   * 云对象入口文件“*xxx*.ts”（如“myCloudObject.ts”）：在此文件中编写云对象代码。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/QKw5J9_PTWGigqGOeIFSTw/zh-cn_image_0000002214704565.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=87456544FD095E233C22D0FA4531F80A132DEACACAF83A8BE882DC47159694C4)
   * 云对象依赖配置文件“package.json”：在此文件中添加依赖。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/7nZktBnMTlC09JQCpQYNOg/zh-cn_image_0000002179338620.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F188E755F5B75B606183D8FE72D1668C462CD693A7507F04BC82DD9852EB1A2)
