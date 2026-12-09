---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-clone
title: 创建应用分身
breadcrumb: 指南 > 基础入门 > 开发基础知识 > 典型场景的开发指导 > 创建应用分身
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:15+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:90985a109f25b8249bbafc943e6feab3382637ce7cf1bf118bd4fa51cb5d9dc7
---

应用分身能在一个设备上安装多个相同的应用，实现多个账号同时登录并独立运行。主要应用场景有社交账号双开、游戏大小号双开等，无需账号切换，从而省去频繁登录的繁琐。

创建应用分身之后，桌面上会出现多个相同图标的应用，其中带有下角标的应用图标表示分身应用。

主应用与分身应用之间的关系如下：

* 主应用和分身应用共享同一个应用。例如，当主应用更新/升级时，主应用与分身应用都会同步更新，包括应用的图标（icon）和名称（label）、应用的新特性等。
* 主应用和分身应用，其对应的使能和相关配置都是独立的，数据也是彼此隔离。
* 主应用被卸载时，所有分身应用也会同步卸载。卸载分身应用时，不会影响主应用。

以下图片展示了应用分身的效果：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/b6EpiU0YSbiXriIKVF9vJA/zh-cn_image_0000002829706035.png?HW-CC-KV=V1&HW-CC-Date=20261209T043715Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C3B22FBA30DD79CEF8A99F3ABB6832632685FB5F13334128295FE3F5A703D24)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/dpMblMJDSqSXMhZJMOP0CQ/zh-cn_image_0000002829745979.png?HW-CC-KV=V1&HW-CC-Date=20261209T043715Z&HW-CC-Expire=31536000000&HW-CC-Sign=1735B60CCC04283BA004231DD2F09A7D7CA024BBD2429640318E4A87B90E4EFB)
   * 然后打开设置>系统>应用分身，点击“创建分身”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/tEgOK__2TgOkSl0u5ZJ1hg/zh-cn_image_0000002801306124.png?HW-CC-KV=V1&HW-CC-Date=20261209T043715Z&HW-CC-Expire=31536000000&HW-CC-Sign=3351473F92647F7CC9D33273AB7F5EA6135E0B8E6D1AC29869F23D7EBFB1526F)

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/TgRcAUSmSdy8DOZf_PA_tQ/zh-cn_image_0000002801146178.png?HW-CC-KV=V1&HW-CC-Date=20261209T043715Z&HW-CC-Expire=31536000000&HW-CC-Sign=34BB441F9A382708F7A248AA82B5CEAD7538A5E942111B153269B3AC2D8861A9)
   * 返回桌面，检查创建是否成功。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/UcyuUUoET9SbLrEtzszujQ/zh-cn_image_0000002829706035.png?HW-CC-KV=V1&HW-CC-Date=20261209T043715Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8DA6FDABA5A4BD9E6A6FE0E2B03A41D785CC71258761E61A73211F78C2B15BE)

     图中的三个应用的进程、运行、数据、通知等，都是彼此独立的。
