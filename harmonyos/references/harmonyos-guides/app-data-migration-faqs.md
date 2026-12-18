---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-data-migration-faqs
title: 常见问题与异常处理
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 设备升级应用数据迁移适配指导 > 常见问题与异常处理
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:28+08:00
doc_updated_at: 2026-05-26
content_hash: sha256:2345eee9f90392ca91abf7c95e499dfc144c325e00e4d86969888fbf0689d070
---

## 应用数据迁移暂停

**问题现象1**

在数据加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/-6Wy7UGFQeWRNy_6horWtQ/zh-cn_image_0000002838523969.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=7760D3CBE87D0B24E3DDD996A9F5E8146782F5B12A6A31774FCA9CE4253137A8)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击“稍后连接WLAN加载”按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/8G-KjRKgSDiANIvRJz7WYw/zh-cn_image_0000002810524068.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE2675624D546F38BB8C8DCD9A65B89BC1BC61B8A60A38662BD64201AD033949)

**问题现象2**

进入桌面之后，若应用数据迁移还未结束，可通过通知栏进入应用加载界面查看加载进度

在应用加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/mLPaWYWsTVqEbH9SHAXNLw/zh-cn_image_0000002838484001.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8AEFF31270306D4720A5E5350EBFAF816E910D005C7552F4B43F31DAA86CD70)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击“稍后连接WLAN加载”按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/3d-c06OURDipZqIhVrgrZA/zh-cn_image_0000002810364074.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF832FA21A28A4677B77F09AA013B1DE8DE955F0E7AC67C1E24F5F1D77466993)

## 应用数据迁移执行十五分钟后失败

**问题现象**

应用数据迁移执行十五分钟后显示失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/Vhut4sOCQGaNmucN5tvFCQ/zh-cn_image_0000002838483999.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C597EF020141B479775ECDFD48D7F4587CDE9FF42DDA9F201457447FF8FB95C)

**可能原因**

单个应用数据迁移执行超过十五分钟，超过设定的单个应用最长数据迁移时间，任务执行失败。

**解决方法**

请优化应用BackupExtensionAbility的代码实现，在十五分钟内完成应用数据迁移。

**说明** 

已接入“数据迁移框架”的应用完成数据迁移后，才可以被消费者使用。尽可能快的完成应用数据迁移，可以带给消费者更好的体验。

## 启动迁移按钮无法点击

**问题现象**

在迁移调试界面，输入应用包名后启动迁移按钮无法点亮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/YnB_XS8OSXuHO4UdcesaAw/zh-cn_image_0000002838523971.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=77C20F015D43AE8FC518FAADE1B6482504E167E1446FCCAE4FAF9472D679527C)

**可能原因**

迁移调试工具版本过低（版本号低于6.0.0.190）。

**解决方法**

请参考[开发者自验证](adaptation-process.md#开发者自验证)下“迁移调试”工具获取方式，申请最新版迁移调试工具。
