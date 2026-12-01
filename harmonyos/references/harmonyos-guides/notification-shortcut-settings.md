---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/notification-shortcut-settings
title: 应用内通知设置快捷入口开发指导
breadcrumb: 指南 > 应用服务 > Notification Kit（用户通知服务） > 应用内通知设置快捷入口开发指导
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:42+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:479ed03fa8caa12f5ebd329a7e1c336b0a2fb2f9e1d66e59e2de82731d55a3b3
---

## 使用场景

应用的通知设置页面属于3层页面，用户查找难度较大，导致应用的通知关闭率上升。

为改善这一情况，我们在通知消息的左滑菜单和系统的应用通知设置页面中，添加了快速进入应用内通知设置功能页面的入口，直接引导用户跳转至应用内的通知分类管理页面，提升用户通知管理的体验，降低应用通知关闭率。

“设置 > 通知和状态栏 > XX应用”页面

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/FG0HRATfQHmyTzJwA1Mdrg/zh-cn_image_0000002826512823.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C67F2DDA63B2E631766A9C046BCF507C8B9AA1B70B9BCA104DA82BA7CF78728)

通知中心页面

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/XNro_MNKQvOcCgwE_o9JGQ/zh-cn_image_0000002798152828.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2DD99422D36A1D91171DF7DAEFA49969CCBDCF365309293B47DF655708C5C33)

## 开发准备

详情请参考[应用链接说明](app-uri-config.md)，其中[linkFeature](app-uri-config.md#linkfeature标签说明)使用AppNotificationMgmt即可。

## 功能验证

* 场景1

  1. 在手机的“设置 > 通知和状态栏”页面，选择当前应用，进入应用详情页。
  2. 点击“前往XX应用管理”的选项，即可跳转至应用内对应的通知设置页面。
* 场景2

  1. 在手机通知中心页面，左滑应用已发布的通知。
  2. 点击“前往XX应用管理”的选项，即可跳转至应用内对应的通知设置页面。
