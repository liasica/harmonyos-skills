---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/notification-shortcut-settings
title: 应用内通知设置快捷入口开发指导
breadcrumb: 指南 > 应用服务 > Notification Kit（用户通知服务） > 应用内通知设置快捷入口开发指导
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:45+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:87e30b0bc96a068a6f8a2525069b34e8a910123e961c0aa91ab1c2b12d688ec9
---

## 使用场景

应用的通知设置页面属于3层页面，用户查找难度较大，导致应用的通知关闭率上升。

为改善这一情况，我们在通知消息的左滑菜单和系统的应用通知设置页面中，添加了快速进入应用内通知设置功能页面的入口，直接引导用户跳转至应用内的通知分类管理页面，提升用户通知管理的体验，降低应用通知关闭率。

“设置 > 通知和状态栏 > XX应用”页面

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/PFkAuSpiTUC-ynowRy768g/zh-cn_image_0000002838524955.png?HW-CC-KV=V1&HW-CC-Date=20261218T232845Z&HW-CC-Expire=31536000000&HW-CC-Sign=6251175371B53EB005D49D84AB93759EBEE949B1BBFF9620E7CF28CC837E9DC5)

通知中心页面

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/Br2e_knARmS21NuBr4Bvbg/zh-cn_image_0000002810525052.png?HW-CC-KV=V1&HW-CC-Date=20261218T232845Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DE26CD2ED47E3D3A9F7991436878AB7F93F8BA7C9FAF8E328ADD69141643BF3)

## 开发准备

详情请参考[应用链接说明](app-uri-config.md)，其中[linkFeature](app-uri-config.md#linkfeature标签说明)使用AppNotificationMgmt即可。

## 功能验证

* 场景1

  1. 在手机的“设置 > 通知和状态栏”页面，选择当前应用，进入应用详情页。
  2. 点击“前往XX应用管理”的选项，即可跳转至应用内对应的通知设置页面。
* 场景2

  1. 在手机通知中心页面，左滑应用已发布的通知。
  2. 点击“前往XX应用管理”的选项，即可跳转至应用内对应的通知设置页面。
