---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-file-backup-dataclone
title: 应用数据备份恢复验证指导
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 应用数据备份恢复验证指导
category: harmonyos-guides
scraped_at: 2026-12-27T07:27:58+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:3abebaa954723920bbc7ed8db07e0b291b78907882ce04f9525fda387cb79b0c
---

为方便开发者验证[应用接入数据备份恢复](app-file-backup-extension.md)结果，此篇指南介绍了在鸿蒙设备上通过数据克隆应用触发数据备份恢复，以及常见问题说明。

## 环境准备

* 调试设备：两部鸿蒙设备，系统版本在HarmonyOS 6.0.0.115及以上，数据克隆版本在6.0.0.516及以上。
* 安装应用：两部设备都要安装待测试应用。

## 触发数据备份恢复

1. 打开数据克隆应用，一部设备选择“这是新设备”，作为数据恢复侧，另一部设备选择“这是旧设备”，作为数据备份侧，按照提示连接两部设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/ReWFaPJ4Qm22GxUPVO4Bcg/zh-cn_image_0000002843777945.png?HW-CC-KV=V1&HW-CC-Date=20261226T232758Z&HW-CC-Expire=31536000000&HW-CC-Sign=FED13E1EDD5671F40446E64E4052BEF0074458E16210F4AE032CE24D7A552FF3)
2. 在选择数据页面，点击应用及数据，勾选待测试应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/NMxI0Kr4Tla2YWId2CzxmQ/zh-cn_image_0000002815738156.png?HW-CC-KV=V1&HW-CC-Date=20261226T232758Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC42C586940EF0FD2B771551124DF13588A5D5AE524F78751857E649F38DE5E0)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/Is2KcgIlTUCsNiO_0pztGw/zh-cn_image_0000002815578186.png?HW-CC-KV=V1&HW-CC-Date=20261226T232758Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A76EC7D4AEE9ACE3B2FC926CB66DA0CB5275AC1520A62D9D7223A08554498DB)

**可能原因**

onBackup/onBackupEx未按照规范实现。

**解决措施**

请排查是否符合[应用接入数据备份恢复](app-file-backup-extension.md)规范，并结合日志分析onBackup/onBackupEx执行流程。

### 迁移结果显示“应用数据恢复失败”

**问题现象**

克隆结束后，迁移结果显示“应用数据恢复失败”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/ezm0VriETiCtCaKLOSZikw/zh-cn_image_0000002843857929.png?HW-CC-KV=V1&HW-CC-Date=20261226T232758Z&HW-CC-Expire=31536000000&HW-CC-Sign=891DC08C24C3622B4507801715569A4013A834050224CC06473B1B1B05E6202C)

**可能原因**

1. 恢复侧设备未安装待测试应用。
2. onRestore/onRestoreEx未按照规范实现。

**解决措施**

1. 在恢复侧设备安装待测试应用。
2. 请排查是否符合[应用接入数据备份恢复](app-file-backup-extension.md)规范，并结合日志分析onRestore/onRestoreEx执行流程。
