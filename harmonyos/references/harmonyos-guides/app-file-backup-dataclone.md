---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-file-backup-dataclone
title: 应用数据备份恢复验证指导
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 应用数据备份恢复验证指导
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:43+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:161b7560c7ed8a248f3c64eb0cb3d4c43db5e9071bf94d862675e42a512db50f
---

为方便开发者验证[应用接入数据备份恢复](app-file-backup-extension.md)结果，此篇指南介绍了在鸿蒙设备上通过数据克隆应用触发数据备份恢复，以及常见问题说明。

## 环境准备

* 调试设备：两部鸿蒙设备，系统版本在HarmonyOS 6.0.0.115及以上，数据克隆版本在6.0.0.516及以上。
* 安装应用：两部设备都要安装待测试应用。

## 触发数据备份恢复

1. 打开数据克隆应用，一部设备选择“这是新设备”，作为数据恢复侧，另一部设备选择“这是旧设备”，作为数据备份侧，按照提示连接两部设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/IL_6ABHXSsuFfjJQeL91zg/zh-cn_image_0000002801307248.png?HW-CC-KV=V1&HW-CC-Date=20261209T043743Z&HW-CC-Expire=31536000000&HW-CC-Sign=A895BD0A02F968BBFB3C28E566F8488C1D4CD913E8BCBD57B5499205F1DC1BBD)
2. 在选择数据页面，点击应用及数据，勾选待测试应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/wd4LDkdyQzyKfKr-04qVvg/zh-cn_image_0000002801147302.png?HW-CC-KV=V1&HW-CC-Date=20261209T043743Z&HW-CC-Expire=31536000000&HW-CC-Sign=96E87EF39A9E7E886DC32C51F7B75F88A964D64D849F90A8ECC0EDE9DA15A0F4)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/srOVstjaTduFthnGw_iQdQ/zh-cn_image_0000002829707161.png?HW-CC-KV=V1&HW-CC-Date=20261209T043743Z&HW-CC-Expire=31536000000&HW-CC-Sign=E15E4AF067CEBB6409025F92B92AA4A958970D061CD3D87186D515AFE6CA9579)

**可能原因**

onBackup/onBackupEx未按照规范实现。

**解决措施**

请排查是否符合[应用接入数据备份恢复](app-file-backup-extension.md)规范，并结合日志分析onBackup/onBackupEx执行流程。

### 迁移结果显示“应用数据恢复失败”

**问题现象**

克隆结束后，迁移结果显示“应用数据恢复失败”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/knFSi_nKSGqffYqo1br_pA/zh-cn_image_0000002829747101.png?HW-CC-KV=V1&HW-CC-Date=20261209T043743Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BC99562DA7FA5D622AF44A8864A8D6D0EE99C2729A92917E9F71915581B3A34)

**可能原因**

1. 恢复侧设备未安装待测试应用。
2. onRestore/onRestoreEx未按照规范实现。

**解决措施**

1. 在恢复侧设备安装待测试应用。
2. 请排查是否符合[应用接入数据备份恢复](app-file-backup-extension.md)规范，并结合日志分析onRestore/onRestoreEx执行流程。
