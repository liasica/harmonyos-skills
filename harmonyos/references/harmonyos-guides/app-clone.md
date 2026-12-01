---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-clone
title: 创建应用分身
breadcrumb: 指南 > 基础入门 > 开发基础知识 > 典型场景的开发指导 > 创建应用分身
category: harmonyos-guides
scraped_at: 2026-12-01T17:18:56+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:4af8afebd28a6a5d9b5e7b618da4d75b28ba499616bddcfb8afe73c91d4dbea9
---

应用分身能在一个设备上安装多个相同的应用，实现多个账号同时登录并独立运行。主要应用场景有社交账号双开、游戏大小号双开等，无需账号切换，从而省去频繁登录的繁琐。

创建应用分身之后，桌面上会出现多个相同图标的应用，其中带有下角标的应用图标表示分身应用。

主应用与分身应用之间的关系如下：

* 主应用和分身应用共享同一个应用。例如，当主应用更新/升级时，主应用与分身应用都会同步更新，包括应用的图标（icon）和名称（label）、应用的新特性等。
* 主应用和分身应用，其对应的使能和相关配置都是独立的，数据也是彼此隔离。
* 主应用被卸载时，所有分身应用也会同步卸载。卸载分身应用时，不会影响主应用。

以下图片展示了应用分身的效果：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/ktZtrxkzSTaIXmQCGta9Hw/zh-cn_image_0000002797990772.png?HW-CC-KV=V1&HW-CC-Date=20261201T091856Z&HW-CC-Expire=31536000000&HW-CC-Sign=B68C738BDF4A8374A2B79A26C223C5F08ACFF2715027FE646AD284509A674A66)

## 约束与限制

输入法应用配置分身无效，无法创建应用分身。

## 应用分身的开发步骤

1. 配置应用分身的方法。

   在工程项目中对AppScope/app.json5配置文件配置[multiAppMode](app-configuration-file.md#multiappmode标签)字段。具体配置如下：

   ```json5
   {
     "app": {
       // ...
       "multiAppMode": {
         "multiAppModeType": "appClone",
         "maxCount": 2
       }
     }
   }
   ```
2. 创建分身应用。

   * 首先将已配置好的工程编译打包安装到设备上。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/vu0EznUAQ8ekFenyb8zeXA/zh-cn_image_0000002826630645.png?HW-CC-KV=V1&HW-CC-Date=20261201T091856Z&HW-CC-Expire=31536000000&HW-CC-Sign=63BF945CCE95BAFD3F271F7E13EBC6A0900DEC98FFD3D300C20B6E947174A2E1)
   * 然后打开设置>系统>应用分身，点击“创建分身”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/FqWjmwPYSO-QKa7in4dsRg/zh-cn_image_0000002826510703.png?HW-CC-KV=V1&HW-CC-Date=20261201T091856Z&HW-CC-Expire=31536000000&HW-CC-Sign=D730BA7261206B861F9F62388E38040676DB593179CEC074DA0CB548AE0B6217)

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/fiZ4Hw03Ra6NXuwwd6QBzg/zh-cn_image_0000002798150704.png?HW-CC-KV=V1&HW-CC-Date=20261201T091856Z&HW-CC-Expire=31536000000&HW-CC-Sign=412718DEE9518C911A7A5DD0189F9641BC83676387602A1BA5C0CB6B56597F59)
   * 返回桌面，检查创建是否成功。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/ccljcOHbSEyfShpwZaNLyw/zh-cn_image_0000002797990772.png?HW-CC-KV=V1&HW-CC-Date=20261201T091856Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8F3CB00165A312CB8C3F21C1627C321C67A9196AC31BC8BCDDBCA1689472F66)

     图中的三个应用的进程、运行、数据、通知等，都是彼此独立的。
