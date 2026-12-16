---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-ark-exception-detection
title: 使用方舟异常信息增强检测
breadcrumb: 最佳实践 > 稳定性 > 稳定性检测 > 开发态稳定性检测 > 方舟类问题检测 > 使用方舟异常信息增强检测
category: best-practices
scraped_at: 2026-12-16T17:15:25+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:2cd5f53b985df2f1d34dd4985c92d40b3fdd324323124636739bfcbe7ea0f74d
---

## 概述

在进行ArkTS项目开发中可能存在需要加载native模块的场景，开启方舟native模块加载异常信息增强功能后，可以丰富ArkTS项目中因加载native模块导致的报错信息，以便更准确地进行native问题定位。

## 启用方舟native模块加载异常信息增强

可以通过以下两种方式启用方舟native模块加载异常信息增强：

* 方式一

  点击**Run > Edit Configurations >** **Diagnostics**，勾选**Enhanced Error Info**。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/cGy-UU71QcSGATC4NVkEfQ/zh-cn_image_0000002835662989.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=B70B3F99A3C224CE6948816208C3F6330256E2F325DB6BEC7A0C5B28A97B6FB6)
* 方式二

  通过命令行开启。

  ```screen
  aa start {abilityName} {bundleName} -E
  ```

## 启用方舟native模块加载异常信息增强后报错信息显示

1. 运行或调试当前应用。
2. 当程序出现因native模块加载导致的报错信息时，会显示更详细准确的错误信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/_jeMZiWmQ86a_3bREah3cQ/zh-cn_image_0000002835942991.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A7C08D12DC907DBCEA97C33D4F4040E7817C3AD94AB9856B47EF95848D416D0)
