---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-ui-widget-process
title: ArkTS卡片进程模型
breadcrumb: 指南 > 应用框架 > Form Kit（卡片开发服务） > ArkTS卡片开发（推荐） > ArkTS卡片进程模型
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:15+08:00
doc_updated_at: 2026-06-12
content_hash: sha256:9a859b538d05d1afc1d40ed1f84b398fd4cfa6beade3b07a12edd25a25ddb948
---

本文主要介绍，卡片从创建到显示整个过程中各个进程的含义。具体请参考卡片进程模型。

**图1** 卡片进程模型

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/Wdlhc9yyTYqKZ9BEB66utQ/zh-cn_image_0000002806145550.png?HW-CC-KV=V1&HW-CC-Date=20261215T145715Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ACFB324DC524536805C1213A31A8C042B0EF0F87BC47F1E9173B9F4842D2A14)

* 卡片使用方进程：显示卡片的宿主进程，例如桌面进程。
* 卡片渲染服务进程：系统内统一加载渲染卡片UI的进程，所有卡片渲染在同一个进程内，不同的应用卡片通过虚拟机隔离。
* 卡片管理服务进程：系统内统一卡片生命周期的系统[SA](../lite-wearable-guides/serviceability-overview.md)服务。
* 卡片提供方进程：提供卡片的应用进程，包括应用自身UIAbility运行的主进程，以及卡片单独的[FormExtensionAbility](../harmonyos-references/js-apis-app-form-formextensionability.md)进程。两个进程之间内存隔离，但是共享相同的文件沙箱。
