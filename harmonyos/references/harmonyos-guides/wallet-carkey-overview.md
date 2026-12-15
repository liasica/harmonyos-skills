---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-carkey-overview
title: 概述
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 数字车钥匙 > 概述
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:23+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:012f9ce7d572351941350f72c0f0a7231171baab473c611a5a0d57e6537ea427
---

华为数字车钥匙基于华为钱包"芯-端-云"一体化安全能力，集成SE、TEE等安全芯片能力，满足ICCE标准，支持NFC、蓝牙、星闪等多种连接方式，可将车钥匙功能数字化集成至移动终端，无需实体钥匙即可实现车辆开门、启动、无感解闭锁等功能。

## 系统架构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/8QvMphmMTyOXEugm8ao7ug/zh-cn_image_0000002834386415.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=5285BF9CEFC755A3EC23A1D519D441859B08A922E4B7EFEE13B38BCE25FCAB5E)

| 角色 | 说明 |
| --- | --- |
| 开发者服务器 | 负责车辆管理和车主身份认证的云侧实现。 |
| Wallet Kit服务器 | 提供服务器接口，用于开发者进行云云对接，推送车钥匙数据。 |
| 车云钥匙管理平台 | 负责车钥匙的管理和发卡。 |
| 车主App | 负责车辆管理和车主身份认证的端侧实现。 |
| 钱包App | 实现车钥匙业务能力，提供刷卡、车控、无感解闭锁等功能。 |
| Wallet Kit框架 | 提供Wallet Kit对外接口。 |
| ICCE Applet | 安全存储车钥匙数据，支持nfc刷卡和无感钥匙认证。 |
| 车辆 | 负责车钥匙系统的车端实现。 |

## UI设计

### 车钥匙开通

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/n4g-yMqASwKk6I9Voby9FQ/zh-cn_image_0000002805986726.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AF31402E39D876F44BA15D0CC9419CFC1C26B0D2470A95BFA61B93CD0BF2FD4)

### 车钥匙展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/gdJnj0BaRMGRIL8GNhIcDw/zh-cn_image_0000002834466409.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=7930B292FAF87C6980EFE5F6B50A1130BAA280CE2FCEF06665640AB7351C9398)

## 典型交互场景

**用户持手机在车主App申请开通车钥匙：**

DK服务器将钥匙卡片信息通过钱包服务器传递给华为钱包，同时写入到手机安全芯片的车钥匙 Applet实例。

**车辆和移动终端的通信方式：**

* 车辆NFC模块（通常位于主驾后视镜，主驾B柱）使用NFC通道和终端设备安全芯片通信。
* 车辆BLE模块通过蓝牙通道与终端设备的安全芯片通信。
* 车辆SLE模块通过星闪通道与终端设备的安全芯片通信。

## 接入流程

开发者可以参考以下接入流程，完成数字车钥匙业务相关准备及场景化能力开发。

| 序号 | 步骤 | 说明 |
| --- | --- | --- |
| 1 | 应用开发准备 | 请先参考[应用开发准备](application-dev-overview.md)完成**企业应用**基本准备工作和指纹配置，再继续以下开发活动。 |
| 2 | 准备信息 | 参考[开发准备](wallet-carkey-prepare.md)，准备相关图片素材及配置信息。 |
| 3 | 创建Wallet Kit服务 | 在AGC上[创建Wallet Kit服务](wallet-carkey-prepare.md#创建wallet-kit服务)。 |
| 4 | 开通车钥匙 | [开通](wallet-carkey-scene-open.md)数字车钥匙，包括添加前检查、申请车钥匙、激活车钥匙等。 |
| 5 | 查看车钥匙 | [查看](wallet-carkey-scene-view.md)本设备开通的数字车钥匙。 |
| 6 | 更新车钥匙 | [更新](wallet-carkey-scene-update.md)数字车钥匙实例。 |
| 7 | 使用车钥匙 | [使用](wallet-carkey-scene-control.md)数字车钥匙，包括查询连接状态、配对连接、发送车控指令等。 |
| 8 | 迁移车钥匙 | 数字车钥匙从旧设备[迁移](wallet-carkey-scene-migration.md)至新设备。 |
| 9 | 删除车钥匙 | [删除](wallet-carkey-scene-delete.md)本设备开通的数字车钥匙。 |
| 10 | 上传车端数据到DK服务器 | 通过钱包提供的通道[上传车端数据](wallet-carkey-scene-cloud.md)，实现车端与DK服务器之间的通信能力。 |
