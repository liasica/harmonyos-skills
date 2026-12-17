---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-cli-faq
title: DevEco CLI常见问题
breadcrumb: 指南 > DevEco CLI > DevEco CLI常见问题
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:51+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:78bddaad405c7c7402d592ccab7fca61d1675f5abc6539ba126814373b4623b3
---

## 在鸿蒙电脑执行DevEco CLI命令时，提示"Signal 5（core dumped）"

**问题现象**

DevEco CLI命令执行错误，提示"Signal 5（core dumped）"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/UJl3kz8jQs-o3uac-Q4Zqw/zh-cn_image_0000002821822649.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=6310133639BB7979579E14D2DEBA0E3BF02BA47A227320FD814E69C51EC0B376 "单击放大")

**可能原因**

使用其他来源（如DevNode-OH）的node，未使用DevEco Studio或Command Line Tools中自带的node。

**解决措施**

重新配置环境变量，具体请参考[搭建环境（鸿蒙电脑）](ide-deveco-cli-install.md#section31836342457)。

## 在鸿蒙电脑执行DevEco CLI命令时，提示“Permission denied：node”

**问题现象**

执行安装命令或检验环境搭建等命令时，提示没有node权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/LFsry0tXQIq1l9LkYBZ5Qg/zh-cn_image_0000002793022708.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2255437A38954BB14834405DE0BD8276D8154D08E53B3E75DFB399F342E3AE1)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/di_ilruUR0iiKixdOhKgvA/zh-cn_image_0000002793022710.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EDB1BCDEC42EBD9DE0BA7B305AE3FC5E1E6AC5FFA1148390116ED9F339C070D)

**可能原因**

鸿蒙电脑版DevEco CLI只发布了尝鲜版，未发布稳定版。

**解决措施**

通过npm install -g @deveco/deveco-cli命令安装尝鲜版。
