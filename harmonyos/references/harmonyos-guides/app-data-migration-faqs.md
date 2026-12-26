---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-data-migration-faqs
title: 常见问题与异常处理
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 设备升级应用数据迁移适配指导 > 常见问题与异常处理
category: harmonyos-guides
scraped_at: 2026-12-27T07:27:58+08:00
doc_updated_at: 2026-05-26
content_hash: sha256:5f79bd182b1f00126f7da3f356b6535106f5698f03d89e9f145b4f6a63f38a9f
---

## 应用数据迁移暂停

**问题现象1**

在数据加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/VC8rSNSnQ5qRPD4m_mq1KA/zh-cn_image_0000002843777959.png?HW-CC-KV=V1&HW-CC-Date=20261226T232758Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FEBF24E7278508D8A375872491FDBFFA8AD9A9ABC058E94B9671767B412628D)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击“稍后连接WLAN加载”按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/fpLoGmNnRLO4QoUeHJxCpQ/zh-cn_image_0000002815738170.png?HW-CC-KV=V1&HW-CC-Date=20261226T232758Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C6B858B32FA9D190E9B799907EA8A321E08CFB43E3821161B714AB97344C559)

**问题现象2**

进入桌面之后，若应用数据迁移还未结束，可通过通知栏进入应用加载界面查看加载进度

在应用加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/v-owpIBeRguiD_URs8WuUw/zh-cn_image_0000002815578200.png?HW-CC-KV=V1&HW-CC-Date=20261226T232758Z&HW-CC-Expire=31536000000&HW-CC-Sign=071250725D17FFC9E7417347F1E7868DB25F4EBD13D609AC70B7C8FDBAF6DE2A)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击“稍后连接WLAN加载”按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/WAtfnPULQ3WAlVRBSu9c5w/zh-cn_image_0000002843857943.png?HW-CC-KV=V1&HW-CC-Date=20261226T232758Z&HW-CC-Expire=31536000000&HW-CC-Sign=67D3007D4FB3D7F99B2CFF654A125C4F877C5C2376E8767EE4E76CF9345ECEF5)

## 应用数据迁移执行十五分钟后失败

**问题现象**

应用数据迁移执行十五分钟后显示失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/FGr0FWClRC2y2vsYx9Y_sA/zh-cn_image_0000002815578198.png?HW-CC-KV=V1&HW-CC-Date=20261226T232758Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB18896B90C82360CA4CD6E772B8534D99EA0CFBA21B73838C651E1A47F00421)

**可能原因**

单个应用数据迁移执行超过十五分钟，超过设定的单个应用最长数据迁移时间，任务执行失败。

**解决方法**

请优化应用BackupExtensionAbility的代码实现，在十五分钟内完成应用数据迁移。

**说明** 

已接入“数据迁移框架”的应用完成数据迁移后，才可以被消费者使用。尽可能快的完成应用数据迁移，可以带给消费者更好的体验。

## 启动迁移按钮无法点击

**问题现象**

在迁移调试界面，输入应用包名后启动迁移按钮无法点亮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/rUxhWwtnQvStgJrgWE8BiQ/zh-cn_image_0000002843777961.png?HW-CC-KV=V1&HW-CC-Date=20261226T232758Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9BE4FF8FE688FC98E2CAC00ED60F4D8C1E1DF7BA66F4352895A80D194FDC10E)

**可能原因**

迁移调试工具版本过低（版本号低于6.0.0.190）。

**解决方法**

请参考[开发者自验证](adaptation-process.md#开发者自验证)下“迁移调试”工具获取方式，申请最新版迁移调试工具。
