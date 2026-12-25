---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-clone
title: 创建应用分身
breadcrumb: 指南 > 基础入门 > 开发基础知识 > 典型场景的开发指导 > 创建应用分身
category: harmonyos-guides
scraped_at: 2026-12-25T07:59:05+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:38951268cebd903e33db7cc82b128448a5d77ab5a99710411d2bab7f77637905
---

应用分身能在一个设备上安装多个相同的应用，实现多个账号同时登录并独立运行。主要应用场景有社交账号双开、游戏大小号双开等，无需账号切换，从而省去频繁登录的繁琐。

创建应用分身之后，桌面上会出现多个相同图标的应用，其中带有下角标的应用图标表示分身应用。

主应用与分身应用之间的关系如下：

* 主应用和分身应用共享同一个应用。例如，当主应用更新/升级时，主应用与分身应用都会同步更新，包括应用的图标（icon）和名称（label）、应用的新特性等。
* 主应用和分身应用，其对应的使能和相关配置都是独立的，数据也是彼此隔离。
* 主应用被卸载时，所有分身应用也会同步卸载。卸载分身应用时，不会影响主应用。

以下图片展示了应用分身的效果：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/n88ZWF_iTH69kotrvFvCWg/zh-cn_image_0000002812744084.png?HW-CC-KV=V1&HW-CC-Date=20261224T235905Z&HW-CC-Expire=31536000000&HW-CC-Sign=93E9632993967A9F7D05173E34C3228783DF1DF6D86AB28CD564AB26C516DA1F)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/y9p67x3TTMSBTAcf7f-k3Q/zh-cn_image_0000002840743927.png?HW-CC-KV=V1&HW-CC-Date=20261224T235905Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9522C0EB36E822FCB1259C12F86A296C38CA75254B8F7C90DD997B42EFA6600)
   * 然后打开设置>系统>应用分身，点击“创建分身”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/tNx-xQUoTQm-5ANxX8LxYw/zh-cn_image_0000002840623933.png?HW-CC-KV=V1&HW-CC-Date=20261224T235905Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C96A0CD604DB3C8051F51A7CAFC9A0EF32B9E831EACEA4B3C47393DF38BF4FE)

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/7IqmVbvHSSCje5ZAEVCV5Q/zh-cn_image_0000002812584084.png?HW-CC-KV=V1&HW-CC-Date=20261224T235905Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F6537DB1076E5A2663BA39FC6D9D345AD07B440ACBF4683A8CF1E2C698314CB)
   * 返回桌面，检查创建是否成功。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/XoBjeMSpRr-nk6FiJg8QGQ/zh-cn_image_0000002812744084.png?HW-CC-KV=V1&HW-CC-Date=20261224T235905Z&HW-CC-Expire=31536000000&HW-CC-Sign=30DC545B997B841C94E1674D82F2F45BD8F782B76E46318F44A58021699AC67B)

     图中的三个应用的进程、运行、数据、通知等，都是彼此独立的。
