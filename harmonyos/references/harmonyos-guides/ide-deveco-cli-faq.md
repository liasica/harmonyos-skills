---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-cli-faq
title: DevEco CLI常见问题
breadcrumb: 指南 > DevEco CLI > DevEco CLI常见问题
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:41+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:565f05c6e610f95d9885a874c59768523bf8b8fc80e64bca56633f1078f89a59
---

## 在鸿蒙电脑执行DevEco CLI命令时，提示"Signal 5（core dumped）"

**问题现象**

DevEco CLI命令执行错误，提示"Signal 5（core dumped）"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/_RLdt89bThOngfINdutPDA/zh-cn_image_0000002821822649.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8BFF8146891CCB96B2B9D4B49D0467EC7C4405A91166FF54C6328F340929F97 "单击放大")

**可能原因**

使用其他来源（如DevNode-OH）的node，未使用DevEco Studio或Command Line Tools中自带的node。

**解决措施**

重新配置环境变量，具体请参考[搭建环境（鸿蒙电脑）](ide-deveco-cli-install.md#section31836342457)。

## 在鸿蒙电脑执行DevEco CLI命令时，提示“Permission denied：node”

**问题现象**

执行安装命令或检验环境搭建等命令时，提示没有node权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/k_M-F56fQBmxTBXz-A7gbA/zh-cn_image_0000002793022708.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDF1E3C483921A4B45510DC9FD98696C842AF102F1B4569E6FEE0F469550073E)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/kaYW6sjvSxm9jDERc3u7Uw/zh-cn_image_0000002793022710.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAE2169E09542C8974037FC459D7E109C282A289DC87D5FF9D0D6CF4D6C49577)

**可能原因**

鸿蒙电脑版DevEco CLI只发布了尝鲜版，未发布稳定版。

**解决措施**

通过npm install -g @deveco/deveco-cli命令安装尝鲜版。
