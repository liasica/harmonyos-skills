---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-data-migration-faqs
title: 常见问题与异常处理
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 设备升级应用数据迁移适配指导 > 常见问题与异常处理
category: harmonyos-guides
scraped_at: 2026-12-25T07:59:34+08:00
doc_updated_at: 2026-05-26
content_hash: sha256:180b936f823ef0db034bf6333a14130ba9b40803d1616834f7067a76e1e715bf
---

## 应用数据迁移暂停

**问题现象1**

在数据加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/LtitpJ1dTmSUetyy6q-G2w/zh-cn_image_0000002812585216.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC0092208D63D07C5AFAA54BCEC8930C5C5669DE9FC59D0CB0532047304F8C47)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击“稍后连接WLAN加载”按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/QV-CaeVQSjSwu7GOiRbYBQ/zh-cn_image_0000002812745218.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2E0C398CD2AABFF77C7200B6B7B31C089D4B5803CDA2229506CBBDD094154A9)

**问题现象2**

进入桌面之后，若应用数据迁移还未结束，可通过通知栏进入应用加载界面查看加载进度

在应用加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/UkuEkDN2TI28ES_hoVRj3A/zh-cn_image_0000002840745063.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=E893712A8C07571D80DCD4B4A7A20FBDC96CD472C819EB9B370ED750C3FF3272)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击“稍后连接WLAN加载”按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/fRY2JimmT4egqoQSToZHqw/zh-cn_image_0000002840625071.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B89F54DDD14439BB99A8FABC0B6505790807EACB95E8A15616171891AD3869B)

## 应用数据迁移执行十五分钟后失败

**问题现象**

应用数据迁移执行十五分钟后显示失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/gqR3pGHjTsqGQYq8CikAKw/zh-cn_image_0000002840745061.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=88D76D98021BCCBE885247C5C180FE4AF34F66607DD0BCE0866C53BA967DB518)

**可能原因**

单个应用数据迁移执行超过十五分钟，超过设定的单个应用最长数据迁移时间，任务执行失败。

**解决方法**

请优化应用BackupExtensionAbility的代码实现，在十五分钟内完成应用数据迁移。

**说明** 

已接入“数据迁移框架”的应用完成数据迁移后，才可以被消费者使用。尽可能快的完成应用数据迁移，可以带给消费者更好的体验。

## 启动迁移按钮无法点击

**问题现象**

在迁移调试界面，输入应用包名后启动迁移按钮无法点亮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/0ZGj_D8jSTy03Mel4Ag-BQ/zh-cn_image_0000002812585218.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=726339B737C42EADA27E573937BBDF53EA8F506D566DCFEF1F9DBDECDE5589E7)

**可能原因**

迁移调试工具版本过低（版本号低于6.0.0.190）。

**解决方法**

请参考[开发者自验证](adaptation-process.md#开发者自验证)下“迁移调试”工具获取方式，申请最新版迁移调试工具。
