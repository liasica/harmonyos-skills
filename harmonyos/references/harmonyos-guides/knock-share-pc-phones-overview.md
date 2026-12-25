---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/knock-share-pc-phones-overview
title: 概述
breadcrumb: 指南 > 应用服务 > Share Kit（分享服务） > 碰一碰分享 > 手机与PC/2in1碰一碰分享 > 概述
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:43+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:a946f6d2a005dea082a6ec9280bee8e7d32939a470776f0bd9f05079764e753a
---

## 场景介绍

Share Kit支持Phone和PC/2in1之间的碰一碰分享。利用PC/2in1设备的屏幕感知能力，识别Phone轻碰屏幕的动作及位置，实现PC/2in1窗口级的交互。

**从6.1.0(23)版本开始，支持Phone与Tablet设备之间的碰一碰分享。支持机型的产品型号也可以参考[社区问答贴](https://developer.huawei.com/consumer/cn/forum/topic/0204230812498813456?fid=0104164651529951067)。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/H7ixfFBlQXSrSmKwatpDDg/zh-cn_image_0000002812746324.gif?HW-CC-KV=V1&HW-CC-Date=20261225T000043Z&HW-CC-Expire=31536000000&HW-CC-Sign=58D30112198133B79B6E899B66E6ABC0D9AA751556A1925AA4214C301BA0F63C)

## 业务流程

* PC/2in1设备作为数据接收端

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/7NCmjvD_QKmihDVlsA_q4Q/zh-cn_image_0000002840746179.png?HW-CC-KV=V1&HW-CC-Date=20261225T000043Z&HW-CC-Expire=31536000000&HW-CC-Sign=21E4D977D30E8AC9F060686EB82E84A16EFB158940FC388B0160FEB3D071E07C)
* PC/2in1设备作为数据发送端

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/V1NWcRf2SuSJrp0bzD1mBg/zh-cn_image_0000002840626189.png?HW-CC-KV=V1&HW-CC-Date=20261225T000043Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4EF8F0AA959DCD7CF87BE46436300C1EAD8E6A13B20E7ED811683D77C64093B)

## 双向分享限制

从6.0.0(20) Beta5版本开始，手机与PC/2in1设备之间不支持双向分享。遵循以下机制：

* 当手机前台有可分享内容时，无论PC/2in1设备前台窗口是否有可分享内容，优先将手机作为发送端，PC/2in1设备作为接收端。
* 当手机前台无可分享内容且PC/2in1设备前台窗口有可分享内容时，PC/2in1设备作为发送端，手机作为接收端。
* 当手机前台和PC/2in1设备前台窗口均无可分享内容时，遵循无内容分享逻辑。

对于6.0.0(20) Beta3及之前的版本，当手机前台和PC/2in1设备前台窗口均有可分享内容时，支持双向分享（发送分享内容的同时也可接收到分享内容）。

## 使用约束

* 手机与PC/2in1设备间碰一碰分享需登录相同的华为账号。
* 仅支持直板手机或折叠手机直板态与PC/2in1屏幕碰一碰分享。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/HM2j6VqBRXOhJxO9oZeqZw/zh-cn_image_0000002812586334.png?HW-CC-KV=V1&HW-CC-Date=20261225T000043Z&HW-CC-Expire=31536000000&HW-CC-Sign=72A1749DEA084FA764CCF966966384EB96C228484A4C80E0EA4B744EFC0D3921)
* 轻碰屏幕交互约束：

  + 手机与PC/2in1屏幕俯视夹角应≤5°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/dUdu1sVGQCqrkluNa9hajg/zh-cn_image_0000002812746338.png?HW-CC-KV=V1&HW-CC-Date=20261225T000043Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6FC2BE8455C08D278B8C1DFF6E0349A747F383543152174815F7602121A6D0A)
  + 手机与PC/2in1屏幕侧视夹角应＞35°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/7hmdUItkSSOzjEg31EVehw/zh-cn_image_0000002840746181.png?HW-CC-KV=V1&HW-CC-Date=20261225T000043Z&HW-CC-Expire=31536000000&HW-CC-Sign=F52A70BA37C65E75985F2DFE7763885934B4430B38A1D70F172E0549A08A3752)
  + 手机与PC/2in1屏幕正视夹角应≤25°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/lS97Q_iETvWUgMV_Fyy_HQ/zh-cn_image_0000002840626191.png?HW-CC-KV=V1&HW-CC-Date=20261225T000043Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C6F29FFBDF6F4A0E7407062E44B0F71360C2E2B5CC0910DD8B9B7642B3772AF)
  + 手机不能超出PC/2in1设备屏幕。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/xiUZvOaZRYyHY-loKQ2JPw/zh-cn_image_0000002812586336.png?HW-CC-KV=V1&HW-CC-Date=20261225T000043Z&HW-CC-Expire=31536000000&HW-CC-Sign=82BE9B0A62D93CC9D8154EFA3BB59917E376A4AF0F7D008827179DE927B136E7)
* 支持官方手机保护壳，不支持过厚的手机外壳。

## 环境要求

* 支持的PC/2in1系统：[HarmonyOS 6.0.0 Beta1](../harmonyos-releases/overview-600.md#section1836613212578)及以上版本。
* 集成开发环境：[DevEco Studio 6.0.0 Beta1](../harmonyos-releases/overview-600.md#section1836613212578)及以上版本。

## 代码示例

* PC/2in1作为发送端接入参考：[发送分享数据](knock-share-between-phones-content.md#发送分享数据)
* PC/2in1作为接收端接入参考：[分享内容直达应用界面](knock-share-pc-phones-sandbox.md)
