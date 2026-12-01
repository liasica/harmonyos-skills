---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-data-migration-faqs
title: 常见问题与异常处理
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 设备升级应用数据迁移适配指导 > 常见问题与异常处理
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:30+08:00
doc_updated_at: 2026-05-26
content_hash: sha256:b9d5388de4a3c32b5ee01ace018594e8dc917da049c65a44a0f94da8c4bf0ea8
---

## 应用数据迁移暂停

**问题现象1**

在数据加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/d_4daCGxS3SZee1ig4uO5w/zh-cn_image_0000002798151848.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E9A1789C843A97EA2558606324C2E38D324527FF6FD8D4F472BF0E9B8978BE7)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击“稍后连接WLAN加载”按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/HmHrGbAkRy2g3ENs2iS97A/zh-cn_image_0000002797991918.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AF94DB193DA19A5822B15B5F0DC65F4F4B668296113A1E72F7B3A29BBFD082C)

**问题现象2**

进入桌面之后，若应用数据迁移还未结束，可通过通知栏进入应用加载界面查看加载进度

在应用加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/iFZoJsobQvihZJ0ndZ2m_g/zh-cn_image_0000002826631789.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E805BC36F8DEDA585525664783727293F132810D8CBC1D5078E1960BCBFEF3C)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击“稍后连接WLAN加载”按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/ocmKj0Y5QXW3utlKr2OdkA/zh-cn_image_0000002826511847.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=11CD188517461B9BEA5CDBCFA7B45F6AAEDC15C758A9AEAC32840BC41B7423FF)

## 应用数据迁移执行十五分钟后失败

**问题现象**

应用数据迁移执行十五分钟后显示失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/15x_DoCJRLCiZlMV1O-i3w/zh-cn_image_0000002826631787.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5B91CBBE81B341D8AE706A614766FD5D2787415B26C72E75A1462E838C40FB6)

**可能原因**

单个应用数据迁移执行超过十五分钟，超过设定的单个应用最长数据迁移时间，任务执行失败。

**解决方法**

请优化应用BackupExtensionAbility的代码实现，在十五分钟内完成应用数据迁移。

**说明** 

已接入“数据迁移框架”的应用完成数据迁移后，才可以被消费者使用。尽可能快的完成应用数据迁移，可以带给消费者更好的体验。

## 启动迁移按钮无法点击

**问题现象**

在迁移调试界面，输入应用包名后启动迁移按钮无法点亮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/65lL3ddrRmWCOs2sVSElLw/zh-cn_image_0000002798151850.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=1487C51D68CD03CDFA259E733F87430588414EE9764137D4C42DB6685A8087AA)

**可能原因**

迁移调试工具版本过低（版本号低于6.0.0.190）。

**解决方法**

请参考[开发者自验证](adaptation-process.md#开发者自验证)下“迁移调试”工具获取方式，申请最新版迁移调试工具。
