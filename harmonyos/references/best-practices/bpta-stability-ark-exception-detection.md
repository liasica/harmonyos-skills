---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-ark-exception-detection
title: 使用方舟异常信息增强检测
breadcrumb: 最佳实践 > 稳定性 > 稳定性检测 > 开发态稳定性检测 > 方舟类问题检测 > 使用方舟异常信息增强检测
category: best-practices
scraped_at: 2026-12-19T07:35:37+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:0d2dd76ace866781f0854bad865e14d125d3e4dde165d0b4630aa6db90dea0f8
---

## 概述

在进行ArkTS项目开发中可能存在需要加载native模块的场景，开启方舟native模块加载异常信息增强功能后，可以丰富ArkTS项目中因加载native模块导致的报错信息，以便更准确地进行native问题定位。

## 启用方舟native模块加载异常信息增强

可以通过以下两种方式启用方舟native模块加载异常信息增强：

* 方式一

  点击**Run > Edit Configurations >** **Diagnostics**，勾选**Enhanced Error Info**。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/D6jIJiz_QBeWbq2UmMLT3A/zh-cn_image_0000002838671559.png?HW-CC-KV=V1&HW-CC-Date=20261218T233536Z&HW-CC-Expire=31536000000&HW-CC-Sign=04B7C68FB82F5665DB4D0335C9F9AF83A9A4E887DAC14CC4DEB48F9D2C5DEC4A)
* 方式二

  通过命令行开启。

  ```screen
  aa start {abilityName} {bundleName} -E
  ```

## 启用方舟native模块加载异常信息增强后报错信息显示

1. 运行或调试当前应用。
2. 当程序出现因native模块加载导致的报错信息时，会显示更详细准确的错误信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/LpC3b4LNQqWKFeR27ONOXw/zh-cn_image_0000002810551628.png?HW-CC-KV=V1&HW-CC-Date=20261218T233536Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DD2AE40B6D14C3032C232C5672A410B173C074335CA13CE163B6DC0FFFEAEB6)
