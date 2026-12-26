---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-clone
title: 创建应用分身
breadcrumb: 指南 > 基础入门 > 开发基础知识 > 典型场景的开发指导 > 创建应用分身
category: harmonyos-guides
scraped_at: 2026-12-27T07:27:31+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:c6dcad88733fec72fdf8afb2cb07a4dc887bdce8b17ccc8b986ff1c29110774b
---

应用分身能在一个设备上安装多个相同的应用，实现多个账号同时登录并独立运行。主要应用场景有社交账号双开、游戏大小号双开等，无需账号切换，从而省去频繁登录的繁琐。

创建应用分身之后，桌面上会出现多个相同图标的应用，其中带有下角标的应用图标表示分身应用。

主应用与分身应用之间的关系如下：

* 主应用和分身应用共享同一个应用。例如，当主应用更新/升级时，主应用与分身应用都会同步更新，包括应用的图标（icon）和名称（label）、应用的新特性等。
* 主应用和分身应用，其对应的使能和相关配置都是独立的，数据也是彼此隔离。
* 主应用被卸载时，所有分身应用也会同步卸载。卸载分身应用时，不会影响主应用。

以下图片展示了应用分身的效果：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/pZccCD-vQliv8fDADcF8rQ/zh-cn_image_0000002843856805.png?HW-CC-KV=V1&HW-CC-Date=20261226T232730Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD047BA499BA394D500D867F4E603E29C886D3F6DF6EA4B1CF1FA4ED38F2BF22)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/dh3HqGh0R2amqprh7IoCEw/zh-cn_image_0000002843776825.png?HW-CC-KV=V1&HW-CC-Date=20261226T232730Z&HW-CC-Expire=31536000000&HW-CC-Sign=08618CDF3861DFF139DF96492A36DA033B8DE817C65EF736BCCF687CC56452B8)
   * 然后打开设置>系统>应用分身，点击“创建分身”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/NZ1tyf_oRg2r1v4wCgJ3xg/zh-cn_image_0000002815737036.png?HW-CC-KV=V1&HW-CC-Date=20261226T232730Z&HW-CC-Expire=31536000000&HW-CC-Sign=5614961916986CC2521296CF8BCBB459DC62E25E8FE224803EC84C66B9916706)

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/lYTJJLY8SKW5w89BqY5-_g/zh-cn_image_0000002815577066.png?HW-CC-KV=V1&HW-CC-Date=20261226T232730Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD7EA265E269E18835D965297729B11B7DD741782BB9690ACF91DA1BDAC6B2A4)
   * 返回桌面，检查创建是否成功。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/V_doUdTGSsG1YRSZmF9YuQ/zh-cn_image_0000002843856805.png?HW-CC-KV=V1&HW-CC-Date=20261226T232730Z&HW-CC-Expire=31536000000&HW-CC-Sign=D82DCA37DB42BA78B120F23E5BA265C7401C4749C92515CDCD3D5EA3140BD5BA)

     图中的三个应用的进程、运行、数据、通知等，都是彼此独立的。
