---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-package-install-uninstall
title: 应用安装卸载与更新开发指导
breadcrumb: 指南 > 基础入门 > 开发基础知识 > 应用程序包基础知识 > 应用程序包安装卸载与更新 > 应用安装卸载与更新开发指导
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:15+08:00
doc_updated_at: 2026-04-29
content_hash: sha256:e16a51b7ad5793afd05ee616171f7cf83b39caa65979bcb372e67d9b7c1b750c
---

本章节介绍应用程序包的安装卸载流程和两种更新方式。

## 应用程序包的安装卸载

开发者可以通过调试命令安装和卸载应用，安装应用命令参考bm工具中的[install](bm-tool.md#安装命令install)，卸载应用命令参考bm工具中的[uninstall](bm-tool.md#卸载命令uninstall)，详情参见[编译发布与上架部署流程图](application-package-structure-stage.md#发布态包结构)。

**图1** 应用程序包安装和卸载流程（开发者）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/WpS84sm3T0aFZrMvDj-bNA/zh-cn_image_0000002829745977.png?HW-CC-KV=V1&HW-CC-Date=20261209T043715Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4441A70BB7FA8492F454663B28BC98658B09BF75B777D8FBFD00352493B4AA9)

应用上架应用市场后，终端设备用户可在设备上通过应用市场安装应用。

**图2** 应用程序包安装和卸载流程（终端设备用户）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/tRxw0EINQfefxaOToAQZFA/zh-cn_image_0000002801306122.png?HW-CC-KV=V1&HW-CC-Date=20261209T043715Z&HW-CC-Expire=31536000000&HW-CC-Sign=44B1DB23378D9A6E1B42F58260D217A0108D4D12AE81A24174F57B41A9BFAB52)

## 应用程序包的更新

对于开发者，应用程序包的更新，首先需要更新[app.json5配置文件](app-configuration-file.md)中的versionCode版本号字段，通过DevEco Studio打包后在应用市场发布，发布流程与首次发布一致。对于终端设备用户，新版本发布后，可以通过以下两种方式更新应用程序包。

* 应用市场内更新：应用市场通知用户该应用有新版本，用户根据通知到应用市场（客户端）进行升级。
* 应用内检测升级：开发者根据[检测应用新版本](store-update.md#检测应用新版本)实现版本更新提醒功能，应用启动完成或用户在应用中主动检查新版本时，会弹出升级对话框，用户根据对话框提示升级。
