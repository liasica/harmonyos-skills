---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-package-install-uninstall
title: 应用安装卸载与更新开发指导
breadcrumb: 指南 > 基础入门 > 开发基础知识 > 应用程序包基础知识 > 应用程序包安装卸载与更新 > 应用安装卸载与更新开发指导
category: harmonyos-guides
scraped_at: 2026-12-25T07:59:05+08:00
doc_updated_at: 2026-04-29
content_hash: sha256:b105d3606a7b7fff944f311dce977574b78187baaa1239831db14196f01bec48
---

本章节介绍应用程序包的安装卸载流程和两种更新方式。

## 应用程序包的安装卸载

开发者可以通过调试命令安装和卸载应用，安装应用命令参考bm工具中的[install](bm-tool.md#安装命令install)，卸载应用命令参考bm工具中的[uninstall](bm-tool.md#卸载命令uninstall)，详情参见[编译发布与上架部署流程图](application-package-structure-stage.md#发布态包结构)。

**图1** 应用程序包安装和卸载流程（开发者）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/XcLUSB6WQmixDkedxbwnmw/zh-cn_image_0000002840743925.png?HW-CC-KV=V1&HW-CC-Date=20261224T235905Z&HW-CC-Expire=31536000000&HW-CC-Sign=93C5655C0EE2829F4C8FC2AD7B2E9DE3EA12ABBC01FB9F8F8A80EE62B606B822)

应用上架应用市场后，终端设备用户可在设备上通过应用市场安装应用。

**图2** 应用程序包安装和卸载流程（终端设备用户）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/TokLZZzvSr6jGBhajb8Y-Q/zh-cn_image_0000002840623931.png?HW-CC-KV=V1&HW-CC-Date=20261224T235905Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC7C558924EF741323C159D9C2567E06EA7D6F5E682FB5CE7DD1C7CD9EB37173)

## 应用程序包的更新

对于开发者，应用程序包的更新，首先需要更新[app.json5配置文件](app-configuration-file.md)中的versionCode版本号字段，通过DevEco Studio打包后在应用市场发布，发布流程与首次发布一致。对于终端设备用户，新版本发布后，可以通过以下两种方式更新应用程序包。

* 应用市场内更新：应用市场通知用户该应用有新版本，用户根据通知到应用市场（客户端）进行升级。
* 应用内检测升级：开发者根据[检测应用新版本](store-update.md#检测应用新版本)实现版本更新提醒功能，应用启动完成或用户在应用中主动检查新版本时，会弹出升级对话框，用户根据对话框提示升级。
