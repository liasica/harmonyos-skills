---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-file-backup-dataclone
title: 应用数据备份恢复验证指导
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 应用数据备份恢复验证指导
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:14+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:552635e4af0b405d7c545507939424b08a13d71a217f2a7a54b4b1b53d03aec1
---

为方便开发者验证[应用接入数据备份恢复](app-file-backup-extension.md)结果，此篇指南介绍了在鸿蒙设备上通过数据克隆应用触发数据备份恢复，以及常见问题说明。

## 环境准备

* 调试设备：两部鸿蒙设备，系统版本在HarmonyOS 6.0.0.115及以上，数据克隆版本在6.0.0.516及以上。
* 安装应用：两部设备都要安装待测试应用。

## 触发数据备份恢复

1. 打开数据克隆应用，一部设备选择“这是新设备”，作为数据恢复侧，另一部设备选择“这是旧设备”，作为数据备份侧，按照提示连接两部设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/Pfggi6xGRXCoZyU3d9L2dw/zh-cn_image_0000002805985582.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BFB994C45A9D8FFF25117BA4E82B5077D977F2DF64CF05529FDC473B4C87B6F)
2. 在选择数据页面，点击应用及数据，勾选待测试应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/0dwqpP54Tt6RK_kDQpmTVg/zh-cn_image_0000002834465265.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=B813B02EC1428C72CD4E73B2C734579A20E8421D971C9F48D4B03A4B3F2BFD2B)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/uZypI_kKROq2tbrJUkG1OA/zh-cn_image_0000002806145516.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=01564A3DD1343132A49C6261B7CDF85A949DEFC7ADCA977E1A67A7AEA6A0E28C)

**可能原因**

onBackup/onBackupEx未按照规范实现。

**解决措施**

请排查是否符合[应用接入数据备份恢复](app-file-backup-extension.md)规范，并结合日志分析onBackup/onBackupEx执行流程。

### 迁移结果显示“应用数据恢复失败”

**问题现象**

克隆结束后，迁移结果显示“应用数据恢复失败”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/LjX34oj2RqiNPpKIPCvxtw/zh-cn_image_0000002834385273.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFDD8C0CBF7BCFE539292517E159F40E44767A57CBED7DBFC58FC22C7E61C2D2)

**可能原因**

1. 恢复侧设备未安装待测试应用。
2. onRestore/onRestoreEx未按照规范实现。

**解决措施**

1. 在恢复侧设备安装待测试应用。
2. 请排查是否符合[应用接入数据备份恢复](app-file-backup-extension.md)规范，并结合日志分析onRestore/onRestoreEx执行流程。
