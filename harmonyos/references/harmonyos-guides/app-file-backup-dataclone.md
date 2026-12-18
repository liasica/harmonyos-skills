---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-file-backup-dataclone
title: 应用数据备份恢复验证指导
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 应用数据备份恢复验证指导
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:28+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:6fc39ba29175c2fde72367a24d56dfd52e0825dbb5c278eb85c422523276f33d
---

为方便开发者验证[应用接入数据备份恢复](app-file-backup-extension.md)结果，此篇指南介绍了在鸿蒙设备上通过数据克隆应用触发数据备份恢复，以及常见问题说明。

## 环境准备

* 调试设备：两部鸿蒙设备，系统版本在HarmonyOS 6.0.0.115及以上，数据克隆版本在6.0.0.516及以上。
* 安装应用：两部设备都要安装待测试应用。

## 触发数据备份恢复

1. 打开数据克隆应用，一部设备选择“这是新设备”，作为数据恢复侧，另一部设备选择“这是旧设备”，作为数据备份侧，按照提示连接两部设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/qGP4qvE_Tnu4pITnKf5uPQ/zh-cn_image_0000002838523955.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=28E4972E2FC71479EF1202A3D44A56B5646E8E0AB440126E1BBDB22CAEA26B95)
2. 在选择数据页面，点击应用及数据，勾选待测试应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/BS0Fwh_0TmKCdJzFKhOOxA/zh-cn_image_0000002810524054.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D4D2A71FA73CCC34BCD60BA722395D2BECD89415739D93BFFE5F7F9FC1C28AD)
3. 等待备份恢复完成，根据备份恢复结果，并结合日志分析备份和恢复流程是否正常。

## 常见问题说明

### 在“应用及数据”页面没有找到待测试应用

**问题现象**

在“应用及数据”页面勾选应用时，找不到待测试应用。

**可能原因**

备份侧设备没有安装待测试应用。

**解决措施**

在备份侧设备安装待测试应用。

### 迁移结果显示“仅克隆应用，不迁移数据”

**问题现象**

克隆结束后，迁移结果显示“仅克隆应用，不迁移数据”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/YUX2A8yxRjywThO2AbSAnQ/zh-cn_image_0000002838483987.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1FC41392DD61976ACE8829D2536964F3CC54D424B55F461F5EAA2EDB9E05D91)

**可能原因**

onBackup/onBackupEx未按照规范实现。

**解决措施**

请排查是否符合[应用接入数据备份恢复](app-file-backup-extension.md)规范，并结合日志分析onBackup/onBackupEx执行流程。

### 迁移结果显示“应用数据恢复失败”

**问题现象**

克隆结束后，迁移结果显示“应用数据恢复失败”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/G_WYiixKRD-E88HsjTDHFA/zh-cn_image_0000002810364060.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E682D2C69237C2E9A0DE158FF3AB37FABBE551E7484B065F159B459F5147983)

**可能原因**

1. 恢复侧设备未安装待测试应用。
2. onRestore/onRestoreEx未按照规范实现。

**解决措施**

1. 在恢复侧设备安装待测试应用。
2. 请排查是否符合[应用接入数据备份恢复](app-file-backup-extension.md)规范，并结合日志分析onRestore/onRestoreEx执行流程。
