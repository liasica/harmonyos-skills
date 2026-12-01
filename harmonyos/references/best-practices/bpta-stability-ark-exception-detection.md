---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-ark-exception-detection
title: 使用方舟异常信息增强检测
breadcrumb: 最佳实践 > 稳定性 > 稳定性检测 > 开发态稳定性检测 > 方舟类问题检测 > 使用方舟异常信息增强检测
category: best-practices
scraped_at: 2026-12-01T17:27:11+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:51a65f051c0cb61ee72be28fd9fc0ecbe6e6e7a922e41179e360c0452a2cacfe
---

## 概述

在进行ArkTS项目开发中可能存在需要加载native模块的场景，开启方舟native模块加载异常信息增强功能后，可以丰富ArkTS项目中因加载native模块导致的报错信息，以便更准确地进行native问题定位。

## 启用方舟native模块加载异常信息增强

可以通过以下两种方式启用方舟native模块加载异常信息增强：

* 方式一

  点击**Run > Edit Configurations >** **Diagnostics**，勾选**Enhanced Error Info**。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/MKKBHxvYSyW3dGu_oQFJWg/zh-cn_image_0000002404125161.png?HW-CC-KV=V1&HW-CC-Date=20261201T092710Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6F869A35C92DEC093664AAA9E78C45534245FFCB859AD7C441A4A63BB1C879D)

* 方式二

  通过命令行开启。

  ```screen
  aa start {abilityName} {bundleName} -E
  ```

## 启用方舟native模块加载异常信息增强后报错信息显示

1. 运行或调试当前应用。
2. 当程序出现因native模块加载导致的报错信息时，会显示更详细准确的错误信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/7BMfHPQKT4yEzXxrxr-hLw/zh-cn_image_0000002370405608.png?HW-CC-KV=V1&HW-CC-Date=20261201T092710Z&HW-CC-Expire=31536000000&HW-CC-Sign=54760C531A337DE8A91ED08C59941A2EB1967DCA0930EF883DADC4CF1F84EFEB)
