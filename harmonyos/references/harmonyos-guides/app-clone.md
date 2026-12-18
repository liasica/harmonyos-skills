---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-clone
title: 创建应用分身
breadcrumb: 指南 > 基础入门 > 开发基础知识 > 典型场景的开发指导 > 创建应用分身
category: harmonyos-guides
scraped_at: 2026-12-19T07:26:54+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:8b6de7bed1fd109e3294a7b216ed9bb6ebb7bc84400fdba262272cc7694a309f
---

应用分身能在一个设备上安装多个相同的应用，实现多个账号同时登录并独立运行。主要应用场景有社交账号双开、游戏大小号双开等，无需账号切换，从而省去频繁登录的繁琐。

创建应用分身之后，桌面上会出现多个相同图标的应用，其中带有下角标的应用图标表示分身应用。

主应用与分身应用之间的关系如下：

* 主应用和分身应用共享同一个应用。例如，当主应用更新/升级时，主应用与分身应用都会同步更新，包括应用的图标（icon）和名称（label）、应用的新特性等。
* 主应用和分身应用，其对应的使能和相关配置都是独立的，数据也是彼此隔离。
* 主应用被卸载时，所有分身应用也会同步卸载。卸载分身应用时，不会影响主应用。

以下图片展示了应用分身的效果：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/d7NBn7nyR7K5Z0I8J0TJkw/zh-cn_image_0000002810522926.png?HW-CC-KV=V1&HW-CC-Date=20261218T232654Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF750577F303162665BE33539BBCEDD6BA89ED3AAA6A53D60844488770B68BB2)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/sO7HrVvXRTetW56sYQkYdQ/zh-cn_image_0000002838482861.png?HW-CC-KV=V1&HW-CC-Date=20261218T232654Z&HW-CC-Expire=31536000000&HW-CC-Sign=306C3EAF5749C286D0D1CC1558F64505473674DA098E4F57165E29B04F81739C)
   * 然后打开设置>系统>应用分身，点击“创建分身”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/tNndUACHSRu7ZilP6E-1rg/zh-cn_image_0000002810362934.png?HW-CC-KV=V1&HW-CC-Date=20261218T232654Z&HW-CC-Expire=31536000000&HW-CC-Sign=B812CC63D378FDF589CAEA834D56AC13CB4221B52AE6D4658A75DE34D95883F1)

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/7aJ9hL4cQqeD-bTYazu-nw/zh-cn_image_0000002838522833.png?HW-CC-KV=V1&HW-CC-Date=20261218T232654Z&HW-CC-Expire=31536000000&HW-CC-Sign=8293F12964994FFF777E6DEB7D05A9862A2D121397FF874FF648D06A22BFCCAB)
   * 返回桌面，检查创建是否成功。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/KqKTppoKSbqtOulxkytMCw/zh-cn_image_0000002810522926.png?HW-CC-KV=V1&HW-CC-Date=20261218T232654Z&HW-CC-Expire=31536000000&HW-CC-Sign=65A9758C35AB7E7734E06433E442428D100C80D790FC4378AE319165266D858F)

     图中的三个应用的进程、运行、数据、通知等，都是彼此独立的。
