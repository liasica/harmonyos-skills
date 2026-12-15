---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/notification-shortcut-settings
title: 应用内通知设置快捷入口开发指导
breadcrumb: 指南 > 应用服务 > Notification Kit（用户通知服务） > 应用内通知设置快捷入口开发指导
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:16+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:fa192c58c2f9742c091e0e8edbb9da7b44734d8f27a5a125af85d252732512ad
---

## 使用场景

应用的通知设置页面属于3层页面，用户查找难度较大，导致应用的通知关闭率上升。

为改善这一情况，我们在通知消息的左滑菜单和系统的应用通知设置页面中，添加了快速进入应用内通知设置功能页面的入口，直接引导用户跳转至应用内的通知分类管理页面，提升用户通知管理的体验，降低应用通知关闭率。

“设置 > 通知和状态栏 > XX应用”页面

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/W6R8h4mtRqef6cao3r2GzQ/zh-cn_image_0000002805986588.png?HW-CC-KV=V1&HW-CC-Date=20261215T145816Z&HW-CC-Expire=31536000000&HW-CC-Sign=10E57256660568E6D1FED6CB317653F63834A73997A0FB864BD177B05012E427)

通知中心页面

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/88RdSLXrSaeIFxt_OE50LQ/zh-cn_image_0000002834466271.png?HW-CC-KV=V1&HW-CC-Date=20261215T145816Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C1678C9A1090A8BF5760B91439D195F94705A13893D9F6D6E8F73D6A6905266)

## 开发准备

详情请参考[应用链接说明](app-uri-config.md)，其中[linkFeature](app-uri-config.md#linkfeature标签说明)使用AppNotificationMgmt即可。

## 功能验证

* 场景1

  1. 在手机的“设置 > 通知和状态栏”页面，选择当前应用，进入应用详情页。
  2. 点击“前往XX应用管理”的选项，即可跳转至应用内对应的通知设置页面。
* 场景2

  1. 在手机通知中心页面，左滑应用已发布的通知。
  2. 点击“前往XX应用管理”的选项，即可跳转至应用内对应的通知设置页面。
