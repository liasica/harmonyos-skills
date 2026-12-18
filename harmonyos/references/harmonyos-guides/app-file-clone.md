---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-file-clone
title: 应用克隆适配指导
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 应用克隆适配指导
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:28+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:a42f106a7d6280b68e005f3e410376a60948978315c48b35be862d79d8885616
---

## 简介

用户在日常换机过程中，需要将一台设备的数据备份并发送到另一台设备上进行恢复，以完成跨设备的数据迁移，此时需要使用克隆工具（"数据克隆"应用）。接入克隆工具时，应用需实现备份恢复接口[BackupExtensionAbility](../harmonyos-references/js-apis-application-backupextensionability.md#backupextensionability)，在onBackup中实现数据备份，在onRestore中实现数据恢复。若应用未实现BackupExtensionAbility，克隆过程将仅迁移旧设备上的应用，而不迁移应用数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/N16jkil_RVyE9x0Wm62DXQ/zh-cn_image_0000002838523957.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFBDC282236862F5B0B99D49947061309CB841C297C89A64CD7C8AB1265AD99D)

## 约束与限制

克隆调试应用时，新旧设备均需安装该应用。否则，系统将判定为恶意应用，导致克隆失败。

## 适配指导

API version 12开始，三方应用接入克隆只需要接入备份恢复能力即可，接入指导： **[应用接入数据备份恢复](app-file-backup-extension.md)**。
