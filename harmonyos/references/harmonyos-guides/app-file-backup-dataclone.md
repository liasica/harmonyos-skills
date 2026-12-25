---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-file-backup-dataclone
title: 应用数据备份恢复验证指导
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 应用数据备份恢复验证指导
category: harmonyos-guides
scraped_at: 2026-12-25T07:59:33+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:e9b3b9f2d7ac48eecd34afcc29d4640f7069a2552346304e6ace7febca108a30
---

为方便开发者验证[应用接入数据备份恢复](app-file-backup-extension.md)结果，此篇指南介绍了在鸿蒙设备上通过数据克隆应用触发数据备份恢复，以及常见问题说明。

## 环境准备

* 调试设备：两部鸿蒙设备，系统版本在HarmonyOS 6.0.0.115及以上，数据克隆版本在6.0.0.516及以上。
* 安装应用：两部设备都要安装待测试应用。

## 触发数据备份恢复

1. 打开数据克隆应用，一部设备选择“这是新设备”，作为数据恢复侧，另一部设备选择“这是旧设备”，作为数据备份侧，按照提示连接两部设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/XahkjSsYQIiazZ23gWC7kw/zh-cn_image_0000002812585202.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=08F147F0B8BDB8845FF270E02A45A77E334E439D435DA000FA6285AEC39B920E)
2. 在选择数据页面，点击应用及数据，勾选待测试应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/bFzVTzOCQcWDHbtkPG-NAA/zh-cn_image_0000002812745204.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FB2AAC4CD2B939D61890643B182D38C88F1FB5ADB06BC6089E3B2C40E3DCE41)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/-yWuIfOrS6yGAxcwEuL8DA/zh-cn_image_0000002840745049.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=B97BDB912D7016AD6F69790CCBA6B81DDC36F729BF0FB23FFEF49CC58D5E4E40)

**可能原因**

onBackup/onBackupEx未按照规范实现。

**解决措施**

请排查是否符合[应用接入数据备份恢复](app-file-backup-extension.md)规范，并结合日志分析onBackup/onBackupEx执行流程。

### 迁移结果显示“应用数据恢复失败”

**问题现象**

克隆结束后，迁移结果显示“应用数据恢复失败”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/gf-1P6wzQVu_0hXv82FLdA/zh-cn_image_0000002840625057.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BB671E3423F8EA57DC00B3F7E5F7E6B7A43C44875635C92C3F7CFCDA09C07EA)

**可能原因**

1. 恢复侧设备未安装待测试应用。
2. onRestore/onRestoreEx未按照规范实现。

**解决措施**

1. 在恢复侧设备安装待测试应用。
2. 请排查是否符合[应用接入数据备份恢复](app-file-backup-extension.md)规范，并结合日志分析onRestore/onRestoreEx执行流程。
