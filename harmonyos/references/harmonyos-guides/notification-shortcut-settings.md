---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/notification-shortcut-settings
title: 应用内通知设置快捷入口开发指导
breadcrumb: 指南 > 应用服务 > Notification Kit（用户通知服务） > 应用内通知设置快捷入口开发指导
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:48+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:26521e9b3fe429a724b9e44f5e6e7e6966311663130f459ff420614654474aee
---

## 使用场景

应用的通知设置页面属于3层页面，用户查找难度较大，导致应用的通知关闭率上升。

为改善这一情况，我们在通知消息的左滑菜单和系统的应用通知设置页面中，添加了快速进入应用内通知设置功能页面的入口，直接引导用户跳转至应用内的通知分类管理页面，提升用户通知管理的体验，降低应用通知关闭率。

“设置 > 通知和状态栏 > XX应用”页面

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/AFo3xkmDQ5abIN9L_uIKYQ/zh-cn_image_0000002829748113.png?HW-CC-KV=V1&HW-CC-Date=20261209T043847Z&HW-CC-Expire=31536000000&HW-CC-Sign=338F451DDD1A693CC29F66547326AEC4563C86601BA197EA65760315492A4401)

通知中心页面

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/wnOO7KwwTAqrYRlvGy-OFA/zh-cn_image_0000002801308258.png?HW-CC-KV=V1&HW-CC-Date=20261209T043847Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C7873D9C88A64A66D043CD4652D89AF7ED6946C8CD877FC6244CA1C1603D96A)

## 开发准备

详情请参考[应用链接说明](app-uri-config.md)，其中[linkFeature](app-uri-config.md#linkfeature标签说明)使用AppNotificationMgmt即可。

## 功能验证

* 场景1

  1. 在手机的“设置 > 通知和状态栏”页面，选择当前应用，进入应用详情页。
  2. 点击“前往XX应用管理”的选项，即可跳转至应用内对应的通知设置页面。
* 场景2

  1. 在手机通知中心页面，左滑应用已发布的通知。
  2. 点击“前往XX应用管理”的选项，即可跳转至应用内对应的通知设置页面。
