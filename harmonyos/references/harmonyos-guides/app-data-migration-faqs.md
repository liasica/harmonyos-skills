---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-data-migration-faqs
title: 常见问题与异常处理
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 设备升级应用数据迁移适配指导 > 常见问题与异常处理
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:14+08:00
doc_updated_at: 2026-05-26
content_hash: sha256:95b3827f55c0e3067701bf8499e30a5b651e405a02bae9fe923f9dc5221776b0
---

## 应用数据迁移暂停

**问题现象1**

在数据加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/3R-hEhlMSNSSQBzMWVXbLg/zh-cn_image_0000002805985596.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CB4D1B86622860E981137651BE2FF92ED5E6BCA3B2566C102EC9DCF044FA235)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击“稍后连接WLAN加载”按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/cGrgk0cUSketB0xAWAPGzA/zh-cn_image_0000002834465279.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=61838A84149BD0957926D8BCEF8EFF741D8D9B9DC5869DFBABD1184C62166CF2)

**问题现象2**

进入桌面之后，若应用数据迁移还未结束，可通过通知栏进入应用加载界面查看加载进度

在应用加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/CItzHRDBRCu8eUy_8KbaCw/zh-cn_image_0000002806145530.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=669CC2B2B4BFBC8A4C646246F8A2BD242E9B4C8D58E3F81DB7BEBFA50ECDDEB6)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击“稍后连接WLAN加载”按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/ltlBMM2ORealN-mVahC_Ww/zh-cn_image_0000002834385287.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=736CF0667D8CF1B72DDBE38E10DFED08084CDC5DFE5406DA34068F73933997F4)

## 应用数据迁移执行十五分钟后失败

**问题现象**

应用数据迁移执行十五分钟后显示失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/_7EVeh3mRnaKsNhchtUcCg/zh-cn_image_0000002806145528.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=9276B3553FB9AD804A786A0B236903DD790CBFD0B5B07410DAD55113B53EFB2F)

**可能原因**

单个应用数据迁移执行超过十五分钟，超过设定的单个应用最长数据迁移时间，任务执行失败。

**解决方法**

请优化应用BackupExtensionAbility的代码实现，在十五分钟内完成应用数据迁移。

**说明** 

已接入“数据迁移框架”的应用完成数据迁移后，才可以被消费者使用。尽可能快的完成应用数据迁移，可以带给消费者更好的体验。

## 启动迁移按钮无法点击

**问题现象**

在迁移调试界面，输入应用包名后启动迁移按钮无法点亮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/lq0yy-xuQiu65JkzLK6j_A/zh-cn_image_0000002805985598.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BE5720013E96ACF751C60752D0D73857FBA67BB3C04364392123B398F861DF2)

**可能原因**

迁移调试工具版本过低（版本号低于6.0.0.190）。

**解决方法**

请参考[开发者自验证](adaptation-process.md#开发者自验证)下“迁移调试”工具获取方式，申请最新版迁移调试工具。
