---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-cli-faq
title: DevEco CLI常见问题
breadcrumb: 指南 > DevEco CLI > DevEco CLI常见问题
category: harmonyos-guides
scraped_at: 2026-12-23T08:16:01+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:00185cbbf56735d6b7bee4392e2f9935f9abf67592ac408ea151d4a903095224
---

## 在鸿蒙电脑执行DevEco CLI命令时，提示"Signal 5（core dumped）"

**问题现象**

DevEco CLI命令执行错误，提示"Signal 5（core dumped）"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/b-gN6igiRUuvSPa1s4Pk2Q/zh-cn_image_0000002838711207.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9507F1E9508A3783596D7B542A98C294800E7C313935B0ED3186E2AB6E4906D "单击放大")

**可能原因**

使用其他来源（如DevNode-OH）的node，未使用DevEco Studio或Command Line Tools中自带的node。

**解决措施**

重新配置环境变量，具体请参考[搭建环境（鸿蒙电脑）](ide-deveco-cli-install.md#section31836342457)。

## 在鸿蒙电脑执行DevEco CLI命令时，提示“Permission denied：node”

**问题现象**

执行安装命令或检验环境搭建等命令时，提示没有node权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/HgOZWk1aRw6MkBPmEnKDWw/zh-cn_image_0000002810591280.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDC5F13B4F98A7133F77A09F48D80ECE8FA46D889B831C1860DBC8CEA2ED3176)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/_JhKmQdlT0i1NoJDoxUj9Q/zh-cn_image_0000002810431284.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D406ED074707C91C6CE22900CCB1515A6688B1305F5F970E3D481F7278ABC0F)

**可能原因**

鸿蒙电脑版DevEco CLI只发布了尝鲜版，未发布稳定版。

**解决措施**

通过npm install -g @deveco/deveco-cli命令安装尝鲜版。
