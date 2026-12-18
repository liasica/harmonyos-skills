---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/knock-share-pc-phones-overview
title: 概述
breadcrumb: 指南 > 应用服务 > Share Kit（分享服务） > 碰一碰分享 > 手机与PC/2in1碰一碰分享 > 概述
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:52+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:1c13afc7eb0baf33d6a81e0fb4c95fbc7994c7214b20699f3073445d8cb4a120
---

## 场景介绍

Share Kit支持Phone和PC/2in1之间的碰一碰分享。利用PC/2in1设备的屏幕感知能力，识别Phone轻碰屏幕的动作及位置，实现PC/2in1窗口级的交互。

**从6.1.0(23)版本开始，支持Phone与Tablet设备之间的碰一碰分享。支持机型的产品型号也可以参考[社区问答贴](https://developer.huawei.com/consumer/cn/forum/topic/0204230812498813456?fid=0104164651529951067)。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/DJiC-P2XRwKptpxKHwBp-w/zh-cn_image_0000002810525170.gif?HW-CC-KV=V1&HW-CC-Date=20261218T232852Z&HW-CC-Expire=31536000000&HW-CC-Sign=1155690B6AC5C07DB4940AE28700608FC3358D352A63AA64DEF515F67A25CDB0)

## 业务流程

* PC/2in1设备作为数据接收端

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/IziwvkjeR0utKXNSM5zXUA/zh-cn_image_0000002838485115.png?HW-CC-KV=V1&HW-CC-Date=20261218T232852Z&HW-CC-Expire=31536000000&HW-CC-Sign=94A0CE61C5A4C2C00C2846F90FBB5D0EC6D3395BD279DDAE40745F8A83B367C8)
* PC/2in1设备作为数据发送端

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/3JS-XQWrTEW5QJe4pePfdw/zh-cn_image_0000002810365188.png?HW-CC-KV=V1&HW-CC-Date=20261218T232852Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AAA3F1F1BF04A9E038000B5E52A1E0810919B46A8FE2DEC9DDA03E3719BE4C1)

## 双向分享限制

从6.0.0(20) Beta5版本开始，手机与PC/2in1设备之间不支持双向分享。遵循以下机制：

* 当手机前台有可分享内容时，无论PC/2in1设备前台窗口是否有可分享内容，优先将手机作为发送端，PC/2in1设备作为接收端。
* 当手机前台无可分享内容且PC/2in1设备前台窗口有可分享内容时，PC/2in1设备作为发送端，手机作为接收端。
* 当手机前台和PC/2in1设备前台窗口均无可分享内容时，遵循无内容分享逻辑。

对于6.0.0(20) Beta3及之前的版本，当手机前台和PC/2in1设备前台窗口均有可分享内容时，支持双向分享（发送分享内容的同时也可接收到分享内容）。

## 使用约束

* 手机与PC/2in1设备间碰一碰分享需登录相同的华为账号。
* 仅支持直板手机或折叠手机直板态与PC/2in1屏幕碰一碰分享。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/JZIytMAET-moJkfuhG5Mpg/zh-cn_image_0000002838525087.png?HW-CC-KV=V1&HW-CC-Date=20261218T232852Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BF2AD38BD0F47CC576AB961F6D3172DE8AE77D1413DB53146BAF04238ED2AE5)
* 轻碰屏幕交互约束：

  + 手机与PC/2in1屏幕俯视夹角应≤5°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/z08PlLCeRNSWt0zLSy9IXQ/zh-cn_image_0000002810525184.png?HW-CC-KV=V1&HW-CC-Date=20261218T232852Z&HW-CC-Expire=31536000000&HW-CC-Sign=B646DB7F54C45E2C3601DD07AD7326ED72A8D0C5A4DD22667D0F626CD14D3965)
  + 手机与PC/2in1屏幕侧视夹角应＞35°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/eJ8Zht7-TLGK8UeUD8zhlA/zh-cn_image_0000002838485117.png?HW-CC-KV=V1&HW-CC-Date=20261218T232852Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B336F67D8F833A09644F13C3366EB9AEF1920C6719A52E325890C13858C73B1)
  + 手机与PC/2in1屏幕正视夹角应≤25°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/bMxer4MmSI2Z5gUxF5WZEA/zh-cn_image_0000002810365190.png?HW-CC-KV=V1&HW-CC-Date=20261218T232852Z&HW-CC-Expire=31536000000&HW-CC-Sign=333B03E8C75A70EB97CBFD3E4254C9D284EB0C50636C207F0F028D46ABD72911)
  + 手机不能超出PC/2in1设备屏幕。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/-TCzWXTQR7qrvYTotpbNKA/zh-cn_image_0000002838525089.png?HW-CC-KV=V1&HW-CC-Date=20261218T232852Z&HW-CC-Expire=31536000000&HW-CC-Sign=1132E660AB7FF9D4E8C5EB2C613F217A600CFA449F01648D4874D0E4D3FAFBAB)
* 支持官方手机保护壳，不支持过厚的手机外壳。

## 环境要求

* 支持的PC/2in1系统：[HarmonyOS 6.0.0 Beta1](../harmonyos-releases/overview-600.md#section1836613212578)及以上版本。
* 集成开发环境：[DevEco Studio 6.0.0 Beta1](../harmonyos-releases/overview-600.md#section1836613212578)及以上版本。

## 代码示例

* PC/2in1作为发送端接入参考：[发送分享数据](knock-share-between-phones-content.md#发送分享数据)
* PC/2in1作为接收端接入参考：[分享内容直达应用界面](knock-share-pc-phones-sandbox.md)
