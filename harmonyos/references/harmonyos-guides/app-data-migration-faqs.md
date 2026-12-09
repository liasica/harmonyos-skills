---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-data-migration-faqs
title: 常见问题与异常处理
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 设备升级应用数据迁移适配指导 > 常见问题与异常处理
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:43+08:00
doc_updated_at: 2026-05-26
content_hash: sha256:e3eac40d142d3a725966c537c1ef42d63949acb5235f2bdbe21ea64e57b4fe4d
---

## 应用数据迁移暂停

**问题现象1**

在数据加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/wYMgMy9yTT6ori2M6aQFSg/zh-cn_image_0000002801307262.png?HW-CC-KV=V1&HW-CC-Date=20261209T043743Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED3F7507C63B939F46346AF1C7B1202308F74A4530CBEDD8582737E9C057AADB)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击“稍后连接WLAN加载”按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/TvBnz5caSreUSYjib2d9Gg/zh-cn_image_0000002801147316.png?HW-CC-KV=V1&HW-CC-Date=20261209T043743Z&HW-CC-Expire=31536000000&HW-CC-Sign=FADC51E5F41287E5877EBD0B6A40E71558F8BB018E128C5802B603318200CDB7)

**问题现象2**

进入桌面之后，若应用数据迁移还未结束，可通过通知栏进入应用加载界面查看加载进度

在应用加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/IkbWw-3sRyGUjhsdbvUVCQ/zh-cn_image_0000002829707175.png?HW-CC-KV=V1&HW-CC-Date=20261209T043743Z&HW-CC-Expire=31536000000&HW-CC-Sign=1403EDD072E29A7F7F353E24A4A62B304D48D1FA1F4FBAEFFE1A957C3BC2CCCB)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击“稍后连接WLAN加载”按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/HTWSai37TvWgWpcJoyy7sg/zh-cn_image_0000002829747115.png?HW-CC-KV=V1&HW-CC-Date=20261209T043743Z&HW-CC-Expire=31536000000&HW-CC-Sign=5ECFD64507371FB1D8D79DC4DFC628AB25635FBB7F759FE1B4D9473ADF6E83F6)

## 应用数据迁移执行十五分钟后失败

**问题现象**

应用数据迁移执行十五分钟后显示失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/KXAf3vpBQ0-D619TtPqzCA/zh-cn_image_0000002829707173.png?HW-CC-KV=V1&HW-CC-Date=20261209T043743Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1FE623587A61408A5C56FFC003DF03067E4526E2D9A9158442D1203BD9960C6)

**可能原因**

单个应用数据迁移执行超过十五分钟，超过设定的单个应用最长数据迁移时间，任务执行失败。

**解决方法**

请优化应用BackupExtensionAbility的代码实现，在十五分钟内完成应用数据迁移。

**说明** 

已接入“数据迁移框架”的应用完成数据迁移后，才可以被消费者使用。尽可能快的完成应用数据迁移，可以带给消费者更好的体验。

## 启动迁移按钮无法点击

**问题现象**

在迁移调试界面，输入应用包名后启动迁移按钮无法点亮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/HUMHPKs2QHG-pHle4upS5w/zh-cn_image_0000002801307264.png?HW-CC-KV=V1&HW-CC-Date=20261209T043743Z&HW-CC-Expire=31536000000&HW-CC-Sign=B48180566500AF7ED00C8B5BA3B5539899E4669EBC8989935C2D89531B9B5002)

**可能原因**

迁移调试工具版本过低（版本号低于6.0.0.190）。

**解决方法**

请参考[开发者自验证](adaptation-process.md#开发者自验证)下“迁移调试”工具获取方式，申请最新版迁移调试工具。
