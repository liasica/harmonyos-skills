---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-cli-faq
title: DevEco CLI常见问题
breadcrumb: 指南 > DevEco CLI > DevEco CLI常见问题
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:57+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:a870312dd4a0e3cf187b9e7509c8bb1b23b78de75950c701bc778fc282e5fbdf
---

## 在鸿蒙电脑执行DevEco CLI命令时，提示"Signal 5（core dumped）"

**问题现象**

DevEco CLI命令执行错误，提示"Signal 5（core dumped）"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/odLSxoWvS1G6qcvzVj7Cag/zh-cn_image_0000002821822649.png?HW-CC-KV=V1&HW-CC-Date=20261230T011657Z&HW-CC-Expire=31536000000&HW-CC-Sign=40CD42194C9F4D5E77866E736B13FCDD2C795D40CA30EE2FB3AE1C7CF8B3F16B "单击放大")

**可能原因**

使用其他来源（如DevNode-OH）的node，未使用DevEco Studio或Command Line Tools中自带的node。

**解决措施**

重新配置环境变量，具体请参考[搭建环境（鸿蒙电脑）](ide-deveco-cli-install.md#section31836342457)。

## 在鸿蒙电脑执行DevEco CLI命令时，提示“Permission denied：node”

**问题现象**

执行安装命令或检验环境搭建等命令时，提示没有node权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/JYPKpXwhSayu6pH22A7AsQ/zh-cn_image_0000002793022708.png?HW-CC-KV=V1&HW-CC-Date=20261230T011657Z&HW-CC-Expire=31536000000&HW-CC-Sign=32D9B091C75DFCBE2C72A69721A6E363B6CC8403244F2E63CBF46241284D2A0D)

**可能原因**

配置环境变量时，未使用命令行解压命令行工具commandline-tools-harmonyos-xxx.tar.gz，直接鼠标右键解压，导致压缩包中的文件执行权限和软链接丢失。

**解决措施**

在终端中执行以下命令，对命令行工具解压。更多请参考[搭建环境（鸿蒙电脑）](ide-deveco-cli-install.md#section31836342457)。

```shell
tar -zxvf commandline-tools-harmonyos-xxx.tar.gz
```

## 在鸿蒙电脑执行npm install -g @deveco/deveco-cli@stable命令报错

**问题现象**

在鸿蒙电脑上执行npm install -g @deveco/deveco-cli@stable命令安装DevEco CLI时，有报错提示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/NXl5AIK5QNCrUPbgI6vLSA/zh-cn_image_0000002793022710.png?HW-CC-KV=V1&HW-CC-Date=20261230T011657Z&HW-CC-Expire=31536000000&HW-CC-Sign=B18CEBEA090208D990A95786760BD8374D17CCB100C8443CF8017F4901E88A72)

**可能原因**

鸿蒙电脑版DevEco CLI只发布了尝鲜版，未发布稳定版。

**解决措施**

通过npm install -g @deveco/deveco-cli命令安装尝鲜版。
