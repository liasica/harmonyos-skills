---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-repo-encrypt_password
title: ohpm-repo encrypt_password
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 相关命令 > ohpm-repo encrypt_password
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:35+08:00
doc_updated_at: 2026-01-15
content_hash: sha256:e50eb310d8cdc6b8177800075ea02ad108772a55154f818f02b9657928e2d30d
---

对键入的密码类型字符串进行加密。

## 命令格式

```screen
ohpm-repo encrypt_password [options]
```

## 功能描述

使用指定的加密组件加密从标准输入读取的数据，并在标准输出中输出密文。

## 选项

### crypto\_path

* 类型：String
* 必填参数

必须在encrypt\_password命令后面配置--crypto\_path <string>参数，指定加密组件的路径。如果是完整组件，将用该组件对键入的密码内容进行加密。如果是一个空目录，则命令将生成新的加密组件并对键入的密码内容进行加密。

## 示例

执行以下命令：

```screen
ohpm-repo encrypt_password --crypto_path D:\encryptPath
```

结果示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/Nhu6a22eRhCqAlXspmTMIA/zh-cn_image_0000002792863564.png?HW-CC-KV=V1&HW-CC-Date=20261210T084735Z&HW-CC-Expire=31536000000&HW-CC-Sign=09E4A226C88C9526458219CB552D33ABDF9A7647F43D0140B8AC2B06078D6076 "单击放大")
