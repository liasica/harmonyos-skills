---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/call-introduction
title: Call Service Kit简介
breadcrumb: 指南 > 应用服务 > Call Service Kit（通话服务） > Call Service Kit简介
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:31+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:04584e4e930fa75fc94b81f73868b8add93b0654fbdd258d47854d42ba466013
---

Call Service Kit（通话服务）是HarmonyOS为开发者提供的应用内通话管理服务。

开发者通过集成Call Service Kit，可以实现便捷的来电一键接听、横幅通知、静音与取消静音等功能，提升用户体验。

## 场景分类

应用内通话，主要分为来电场景、去电场景两类。

* 来电场景

  应用接收到来自网络的音/视频通话，称为来电场景。

  在来电场景中，应用需要将来电信息上报给Call Service Kit，系统会为用户展示来电横幅通知。用户可以在横幅上执行接听或拒接来电、静音与解除静音、挂断通话等操作。

  此外，Call Service Kit还支持锁屏来电通知、多路来电通知等。
* 去电场景

  应用主动发起音/视频通话，称为去电场景。去电场景与来电场景大部分功能相似，但有以下几点区别：

  + 去电时，由于应用在前台，不需要展示横幅通知，只在屏幕左上角展示通话胶囊。
  + 去电不支持多路共存，即同一时间，只能有1路去电存在。
* 外设VoIP通话控制场景

  用户在远端设备（如第三方穿戴设备）上控制本设备的VoIP通话，称为外设VoIP通话控制场景。在该场景中，应用可以接听、拒接当前来电，或挂断当前通话，详见[外设VoIP通话控制](remote-voip-call-control.md)。

## 与相关Kit的关系

1. 当应用在后台时，如果有来电，需要[Push Kit（推送服务）](push-kit-introduction.md)先拉起应用主进程，应用才能给Call Service Kit上报来电。

   业务流程如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/XNaxRTGfRa2IDUSZi3YolQ/zh-cn_image_0000002810364800.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232831Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF439B8F62223F3D85CE97D5B6C6C0E40A4903F54968259A2A7BA0F032300ED4)
2. 来去电时，通过对端手机号隐私查询对应的企业服务信息，依赖[Data Protection Kit](dlp-overview.md)提供的隐私查询能力，保证查询号码以及返回数据的隐私和安全。

## 约束和限制

### 设备限制

本示例仅支持标准系统上运行，不支持模拟器。

| 能力 | 支持设备 |
| --- | --- |
| 来电场景 | Phone、Tablet、PC/2in1、Car、Wearable。 |
| 去电场景 | Phone、Tablet、PC/2in1、Car、Wearable。 |
| 外设VoIP通话控制 | Phone、Tablet、PC/2in1、Car、Wearable。 |
| 企业联系人信息来去电页面显示 | Phone、Tablet、PC/2in1、Wearable。 |
| 企业服务信息来去电页面显示 | Phone、Tablet、PC/2in1、Wearable。 |
| 应用跳转陌生号码和信息识别页面 | Phone、Tablet、PC/2in1、Wearable。 |

### 通话数量

* 同一时间，最多支持3路应用内来电。
* 同一时间，最多支持1路应用内去电。

### 支持的国家/地区

Call Service Kit提供的能力当前只支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

### 相关Kit的约束和限制

由于Call Service Kit依赖Push Kit，还需要参考[Push Kit的约束和限制](push-kit-introduction.md#约束和限制)。

## 模拟器支持情况

本Kit暂不支持模拟器。
