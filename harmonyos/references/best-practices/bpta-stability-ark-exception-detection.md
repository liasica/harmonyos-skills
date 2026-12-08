---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-ark-exception-detection
title: 使用方舟异常信息增强检测
breadcrumb: 最佳实践 > 稳定性 > 稳定性检测 > 开发态稳定性检测 > 方舟类问题检测 > 使用方舟异常信息增强检测
category: best-practices
scraped_at: 2026-12-08T14:48:51+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:417fc98a06dd52ca7a5645d6a6ee54c2b9f9557998d50ea956768562d5d36cd4
---

## 概述

在进行ArkTS项目开发中可能存在需要加载native模块的场景，开启方舟native模块加载异常信息增强功能后，可以丰富ArkTS项目中因加载native模块导致的报错信息，以便更准确地进行native问题定位。

## 启用方舟native模块加载异常信息增强

可以通过以下两种方式启用方舟native模块加载异常信息增强：

* 方式一

  点击**Run > Edit Configurations >** **Diagnostics**，勾选**Enhanced Error Info**。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/-5f-SUG8SAaAp_P-UD_b8A/zh-cn_image_0000002829086095.png?HW-CC-KV=V1&HW-CC-Date=20261208T064851Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CADA4E8C0A347E05543EBA1C080B40710BC66936F66EB17E7486135D3D1137E)

* 方式二

  通过命令行开启。

  ```screen
  aa start {abilityName} {bundleName} -E
  ```

## 启用方舟native模块加载异常信息增强后报错信息显示

1. 运行或调试当前应用。
2. 当程序出现因native模块加载导致的报错信息时，会显示更详细准确的错误信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/dn1fp37hRLOcqv2n0dF1ag/zh-cn_image_0000002800526230.png?HW-CC-KV=V1&HW-CC-Date=20261208T064851Z&HW-CC-Expire=31536000000&HW-CC-Sign=5920DB52D67C43B5151794C86EAE32DC2FF193B4A3A2839BA8F1BF8306760E2E)
