---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/password-shared-apps-web-pages
title: 应用与网页共用账号密码
breadcrumb: 指南 > 系统 > 安全 > 密码自动填充服务 > 应用与网页共用账号密码
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:37+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:184d973f1079d00d6517e261791bb9cbdf03d81296ea82e241afab7b36ac2169
---

## 简介

密码保险箱支持在应用和网页中保存和填充账号密码，为了提供更好的密码管理体验，提供了应用和网页共用账号数据的能力。

当接入本能力后，触发填充能力将优先推荐当前应用/网页的保存的账号，如当前应用/网页没有保存的账号时，则会推荐关联网页/应用的账号。

同时，选择密码时也会将关联网站/应用的密码展示为推荐密码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/vj6ix9nKS8ObiO1M_mZ3xQ/zh-cn_image_0000002826631931.png?HW-CC-KV=V1&HW-CC-Date=20261201T091937Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5DBF2E33A5B4E90630D1B0F06C4C09E930D7FC12E4BC57D9BFC7E9A2ACD96C4)

## 适用场景

当应用和网页均存在账号密码登录场景，且已经接入密码保险箱能力的情况下，期望其中一方保存密码之后，能够直接在另一方进行使用时，可以通过本能力进行实现。

## 接入方式

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/QcPFeBRqTvuXkIxMEJc76g/zh-cn_image_0000002826511991.png?HW-CC-KV=V1&HW-CC-Date=20261201T091937Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7EBA67EC862DC4A59785C890A18B1AF660C4E719743C8DD595AE7807D601000)

应用及网页接入App Linking后绑定关联关系，密码保险箱将基于这个关系完成识别。

完成如下配置，即可实现共用密码的能力：

1. 应用和网页均已接入密码保险箱自动填充能力。

   接入参考：[应用接入密码保险箱](passwordvault-quick-adaptation.md)、[网页接入密码保险箱](arkweb-access-password-safe.md)
2. 应用和网页通过App Linking完成关联关系的绑定。

   接入需完成三步：[开通App Linking服务](applinking-enable-applinking.md) > [建立域名与应用关联关系](app-linking-startupapp.md#建立域名与应用关联关系) > [在HarmonyOS 开发者中心为应用创建关联的网址域名](app-linking-startupapp.md#在harmonyos-开发者中心为应用创建关联的网址域名)
