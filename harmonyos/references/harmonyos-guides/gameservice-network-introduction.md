---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/gameservice-network-introduction
title: 网络游戏登录概述
breadcrumb: 指南 > 应用服务 > Game Service Kit（游戏服务） > 基础游戏服务（必选） > 游戏登录 > 网络游戏登录 > 网络游戏登录概述
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:28+08:00
doc_updated_at: 2026-07-03
content_hash: sha256:825006716bf1b83889dbf34310c5d62a883811c25ebf83e2167f2f3d93678bcf
---

网络游戏是指需要联网的游戏。

接入基础游戏服务后，网络游戏支持用户在联合登录面板选择华为账号登录或游戏官方账号登录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/kB7_3qy1RDC_U_qDkSpEHg/zh-cn_image_0000002840625861.png?HW-CC-KV=V1&HW-CC-Date=20261225T000028Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F982283F6AA0B24A276F9BAD1EC7585176AE2C3609BFF7766FDABF0B7685679)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/yW0kfeiGR2qeNnSykN8YSQ/zh-cn_image_0000002812586006.png?HW-CC-KV=V1&HW-CC-Date=20261225T000028Z&HW-CC-Expire=31536000000&HW-CC-Sign=22828C78081E0A8EB290A518266AFCD58638655A0CAB116CAADC9D11520D7EEF)

## 网络游戏登录场景介绍

### 接入华为账号登录

网络游戏必须接入华为账号登录。

接入后，华为平台会将HarmonyOS 4及以下游戏的玩家标识playerId/openId赋值给HarmonyOS 5.0及以上游戏的玩家标识gamePlayerId，为新老系统游戏的账号资产（角色、区服信息、游戏进度等）实现互通。互通前后，华为账号ID不会发生变化，也不涉及开发者服务器和数据库层面的变动。

华为账号的实名认证、未成年人防沉迷由基础游戏服务实现，华为账号的支付合规控制（例如未成年人支付限额）由IAP Kit（应用内支付服务）实现。

### 接入游戏官方账号登录

若游戏有官包且有官方账号体系，网络游戏还需要接入游戏官方账号登录，且游戏开发者需要正确实现HarmonyOS 5.0及以上系统游戏包与游戏官包之间账号资产的互通。

游戏官方账号的实名认证、未成年人防沉迷、支付合规控制需要游戏开发者自行实现。

**说明** 

用户使用游戏官方账号登录游戏时，设备上基础游戏服务也会基于设备上登录的华为账号实现实名认证、未成年人防沉迷，这属于HarmonyOS 5.0及以上设备的额外要求。游戏官方账号登录游戏时，开发者仍需要基于游戏官方账号实现实名认证、未成年人防沉迷、支付合规控制。

### 账号关系总览

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/FI41N0gqSESFETU_0c6WEQ/zh-cn_image_0000002812746010.png?HW-CC-KV=V1&HW-CC-Date=20261225T000028Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF6841FE546A9FB118BBD51086F3B8CECBCCAA4F4B035807E1AEAECC95773A82)

## 网络游戏用户体验

玩家侧的游戏登录体验。

### 首次登录

首次启动游戏时，向用户展示联合登录面板。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/lSRQ2O5WQnWRluzf5tVUQg/zh-cn_image_0000002812586006.png?HW-CC-KV=V1&HW-CC-Date=20261225T000028Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C2D5B2404D42019E945578BECB9BE3F891E16A8D55982B5A62190DA665FB396)

* 点击游戏官方账号，弹出游戏官方账号的登录界面，用户正确输入账号后进入游戏。
* 点击华为账号，用户使用华为账号进入游戏，顶部展示欢迎横幅。

### 非首次登录

用户非首次启动游戏时，游戏会沿用之前的登录账号。涉及切换账号再登录等特殊场景的接入方式请参见[游戏内切换账号](gameservice-gameplayer-official.md#游戏内切换账号)。
