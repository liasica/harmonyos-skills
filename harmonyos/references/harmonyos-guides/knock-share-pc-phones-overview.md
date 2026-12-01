---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/knock-share-pc-phones-overview
title: 概述
breadcrumb: 指南 > 应用服务 > Share Kit（分享服务） > 碰一碰分享 > 手机与PC/2in1碰一碰分享 > 概述
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:50+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:8776c9204f9b7627178ed1dbac838c85f54c0d32f0793305f36f4135c0dd48bb
---

## 场景介绍

Share Kit支持Phone和PC/2in1之间的碰一碰分享。利用PC/2in1设备的屏幕感知能力，识别Phone轻碰屏幕的动作及位置，实现PC/2in1窗口级的交互。

**从6.1.0(23)版本开始，支持Phone与Tablet设备之间的碰一碰分享。支持机型的产品型号也可以参考[社区问答贴](https://developer.huawei.com/consumer/cn/forum/topic/0204230812498813456?fid=0104164651529951067)。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/5UqBGfoYQ4qmkh9DKHlHzQ/zh-cn_image_0000002798152946.gif?HW-CC-KV=V1&HW-CC-Date=20261201T092049Z&HW-CC-Expire=31536000000&HW-CC-Sign=D33E11068D2AC740366D5EE1E998838B118E5CF7C4F33B73E8CAA2184AFA5821)

## 业务流程

* PC/2in1设备作为数据接收端

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/Mna51LYdS2yJxDBv_KMCjw/zh-cn_image_0000002797993030.png?HW-CC-KV=V1&HW-CC-Date=20261201T092049Z&HW-CC-Expire=31536000000&HW-CC-Sign=B71525F0B9E36CAC30BC68C6F5DE6B8EC152041FEBC06B059BA9D5562E322DC6)
* PC/2in1设备作为数据发送端

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/Y4Ut5wm_RouqLu_GC9nHPg/zh-cn_image_0000002826632897.png?HW-CC-KV=V1&HW-CC-Date=20261201T092049Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBC0B32C686D18CE5FB9DEB168A4BA747512C70C48F1A783F9BC762182661CA0)

## 双向分享限制

从6.0.0(20) Beta5版本开始，手机与PC/2in1设备之间不支持双向分享。遵循以下机制：

* 当手机前台有可分享内容时，无论PC/2in1设备前台窗口是否有可分享内容，优先将手机作为发送端，PC/2in1设备作为接收端。
* 当手机前台无可分享内容且PC/2in1设备前台窗口有可分享内容时，PC/2in1设备作为发送端，手机作为接收端。
* 当手机前台和PC/2in1设备前台窗口均无可分享内容时，遵循无内容分享逻辑。

对于6.0.0(20) Beta3及之前的版本，当手机前台和PC/2in1设备前台窗口均有可分享内容时，支持双向分享（发送分享内容的同时也可接收到分享内容）。

## 使用约束

* 手机与PC/2in1设备间碰一碰分享需登录相同的华为账号。
* 仅支持直板手机或折叠手机直板态与PC/2in1屏幕碰一碰分享。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/GN433sWTQ4O4C7pbh1XM7g/zh-cn_image_0000002826512955.png?HW-CC-KV=V1&HW-CC-Date=20261201T092049Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1256914766834A652703486DE430B08D8655AB8AE1220499CE6E997E9A3A5EA)
* 轻碰屏幕交互约束：

  + 手机与PC/2in1屏幕俯视夹角应≤5°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/mfSHkJmfTwCRmDepA_CgyA/zh-cn_image_0000002798152960.png?HW-CC-KV=V1&HW-CC-Date=20261201T092049Z&HW-CC-Expire=31536000000&HW-CC-Sign=06E836C05F56E4A506D92B8A28176968D684B51749B24B0D478BB02CB418FDB6)
  + 手机与PC/2in1屏幕侧视夹角应＞35°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/CrSqQSmbRtelxZJUT_vmrQ/zh-cn_image_0000002797993032.png?HW-CC-KV=V1&HW-CC-Date=20261201T092049Z&HW-CC-Expire=31536000000&HW-CC-Sign=09FEC0F38A48E1B13CE97D574A3D68A294600F94B44F5F8B187EA0AC75CA7E58)
  + 手机与PC/2in1屏幕正视夹角应≤25°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/GHMbr63bSiSgjf42j4pzxQ/zh-cn_image_0000002826632899.png?HW-CC-KV=V1&HW-CC-Date=20261201T092049Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD57FD5F92BA6DA87289013972DB44147D4496E170F157B757F82ED36F5BDF5F)
  + 手机不能超出PC/2in1设备屏幕。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/QFUehxhUT0mkGxzNmQwB2A/zh-cn_image_0000002826512957.png?HW-CC-KV=V1&HW-CC-Date=20261201T092049Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F82EC7BB33FC774956873236E306041A289C039181382A7CC0E380BF4FB5658)
* 支持官方手机保护壳，不支持过厚的手机外壳。

## 环境要求

* 支持的PC/2in1系统：[HarmonyOS 6.0.0 Beta1](../harmonyos-releases/overview-600.md#section1836613212578)及以上版本。
* 集成开发环境：[DevEco Studio 6.0.0 Beta1](../harmonyos-releases/overview-600.md#section1836613212578)及以上版本。

## 代码示例

* PC/2in1作为发送端接入参考：[发送分享数据](knock-share-between-phones-content.md#发送分享数据)
* PC/2in1作为接收端接入参考：[分享内容直达应用界面](knock-share-pc-phones-sandbox.md)
