---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-clone
title: 创建应用分身
breadcrumb: 指南 > 基础入门 > 开发基础知识 > 典型场景的开发指导 > 创建应用分身
category: harmonyos-guides
scraped_at: 2026-12-15T22:56:46+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:ff1f73478773b51cab198cbf76624b4f339aff85237f6fa86664063d42ec83c7
---

应用分身能在一个设备上安装多个相同的应用，实现多个账号同时登录并独立运行。主要应用场景有社交账号双开、游戏大小号双开等，无需账号切换，从而省去频繁登录的繁琐。

创建应用分身之后，桌面上会出现多个相同图标的应用，其中带有下角标的应用图标表示分身应用。

主应用与分身应用之间的关系如下：

* 主应用和分身应用共享同一个应用。例如，当主应用更新/升级时，主应用与分身应用都会同步更新，包括应用的图标（icon）和名称（label）、应用的新特性等。
* 主应用和分身应用，其对应的使能和相关配置都是独立的，数据也是彼此隔离。
* 主应用被卸载时，所有分身应用也会同步卸载。卸载分身应用时，不会影响主应用。

以下图片展示了应用分身的效果：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/_MskQf7_Qv-aTc3xaOJxXA/zh-cn_image_0000002806144392.png?HW-CC-KV=V1&HW-CC-Date=20261215T145646Z&HW-CC-Expire=31536000000&HW-CC-Sign=4359F14708022B4CB771DE01EE09CC349754BB10543D80B13176652452C53E4A)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/_yp-J9VCRveRHLoalLvU1Q/zh-cn_image_0000002834384151.png?HW-CC-KV=V1&HW-CC-Date=20261215T145646Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD27AB2168219AE0C47440AD07533AA5133A4C08F06E138AA4AC7973C1CE6199)
   * 然后打开设置>系统>应用分身，点击“创建分身”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/4UJdZCPXRAW2Opf0n60K6Q/zh-cn_image_0000002805984460.png?HW-CC-KV=V1&HW-CC-Date=20261215T145646Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1E1EFD44EF05259CDE78465BBC5942780ECE4C0813E96412C278FA8B0E87A5D)

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/HWUoO81gTgK7OxW1WhUuzQ/zh-cn_image_0000002834464147.png?HW-CC-KV=V1&HW-CC-Date=20261215T145646Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B67AF4279456BBABF6A723558DD9BB92C6AEC265B7208986AAD8E662831EBE1)
   * 返回桌面，检查创建是否成功。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/RwXHtSXmSVqk5z5IntPpRw/zh-cn_image_0000002806144392.png?HW-CC-KV=V1&HW-CC-Date=20261215T145646Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA45C10E8492ABBD5D6BD9767751CD06EA6B1E013C5FDE95CB692B26B5541DB5)

     图中的三个应用的进程、运行、数据、通知等，都是彼此独立的。
