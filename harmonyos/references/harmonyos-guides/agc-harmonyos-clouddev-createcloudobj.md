---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-createcloudobj
title: 创建云对象
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 开发云侧工程 > 开发云对象 > 创建云对象
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:25+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:df56c3ca9afb2a6e97f1a1304536a97dfdafb6b23a5a02e5b97f72b707b38c73
---

首先您需要在云侧工程下创建云对象。

1. 右击“cloudfunctions”目录，选择“New > Cloud Function”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/yfOqAJXmQxOICLF1zKle6w/zh-cn_image_0000002383015456.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=15AB4B8623F8528517D27CD776B315C01899C5E71B4AF1EAABCB3EE3A231A517)
2. 在“Select the Cloud Function Type”栏选择“Cloud Object”，输入云对象名称（如“my-cloud-object”），点击“OK”。

   与云函数名一样，云对象名称长度2-63个字符，仅支持小写英文字母、数字、中划线（-），首字符必须为小写字母，结尾不能为中划线（-）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/JT-k1mhaS0qRxI-VUF_ECw/zh-cn_image_0000002179498304.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A9DDE30231A0310DB2D5DFF535EF0EC4537E9FABB6E299E42CA85B7D4C608BA)

   “cloudfunctions”目录下生成新建的云对象目录，目录下主要包含如下文件：
   * 云对象配置文件“function-config.json”：包含handler、触发器等信息。
     + handler: 云对象的入口模块及云对象导出的类，通过“.”连接。
     + functionType：表示函数类型，“0”表示云函数，“1”表示云对象。
     + triggers：定义了云对象使用的触发器类型，当前云对象仅支持HTTP触发器。

     **说明** 

     云对象的配置文件“function-config.json”不建议手动修改，否则将导致云对象部署失败或其它错误。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/T-rkG18AQp2foKjffngbXg/zh-cn_image_0000002214858949.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=6700B63BBD9B62E36EB70A7F1DDF204C1FD095973DBD2751447DF77FD77E4759)
   * 云对象入口文件“*xxx*.ts”（如“myCloudObject.ts”）：在此文件中编写云对象代码。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/gmKEZp23TRGjrJnBMVRClA/zh-cn_image_0000002214704565.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF386AF17853497DE9596226F5152D80DD367D585E472ED013BFA4E5E2E01A67)
   * 云对象依赖配置文件“package.json”：在此文件中添加依赖。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/W9IUovZxS7qs9ucMbMtUVw/zh-cn_image_0000002179338620.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=42B5A9AA81A98776D6E1D6A3F1C22DD37E67FA6FBE0098C7D08E7B740E877D0C)
