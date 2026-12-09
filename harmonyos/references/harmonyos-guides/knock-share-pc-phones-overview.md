---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/knock-share-pc-phones-overview
title: 概述
breadcrumb: 指南 > 应用服务 > Share Kit（分享服务） > 碰一碰分享 > 手机与PC/2in1碰一碰分享 > 概述
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:54+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:69b1428fe0b3d252eb8a846434353bdea2b45383ea38c2a31ec84856f975e253
---

## 场景介绍

Share Kit支持Phone和PC/2in1之间的碰一碰分享。利用PC/2in1设备的屏幕感知能力，识别Phone轻碰屏幕的动作及位置，实现PC/2in1窗口级的交互。

**从6.1.0(23)版本开始，支持Phone与Tablet设备之间的碰一碰分享。支持机型的产品型号也可以参考[社区问答贴](https://developer.huawei.com/consumer/cn/forum/topic/0204230812498813456?fid=0104164651529951067)。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/HALb94UBSBmLIOHaZk2pkQ/zh-cn_image_0000002801308376.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043854Z&HW-CC-Expire=31536000000&HW-CC-Sign=88CE97732B87936A635D643EB45070B36EEAC222175D90B053D274E04F87D364)

## 业务流程

* PC/2in1设备作为数据接收端

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/8X-XFgxaRPOOB3WXNipinQ/zh-cn_image_0000002801148448.png?HW-CC-KV=V1&HW-CC-Date=20261209T043854Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F4B40DA5AD909EB22A9850C547ACB74381B2511630AD000DF8F9F811ACBE8B5)
* PC/2in1设备作为数据发送端

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/LVreayR2RGq-Ob6h4Mk9OQ/zh-cn_image_0000002829708303.png?HW-CC-KV=V1&HW-CC-Date=20261209T043854Z&HW-CC-Expire=31536000000&HW-CC-Sign=282EFF92722CD2B6C2B70A6F8BBB34E8FD11832CF7704B18622D923D86135389)

## 双向分享限制

从6.0.0(20) Beta5版本开始，手机与PC/2in1设备之间不支持双向分享。遵循以下机制：

* 当手机前台有可分享内容时，无论PC/2in1设备前台窗口是否有可分享内容，优先将手机作为发送端，PC/2in1设备作为接收端。
* 当手机前台无可分享内容且PC/2in1设备前台窗口有可分享内容时，PC/2in1设备作为发送端，手机作为接收端。
* 当手机前台和PC/2in1设备前台窗口均无可分享内容时，遵循无内容分享逻辑。

对于6.0.0(20) Beta3及之前的版本，当手机前台和PC/2in1设备前台窗口均有可分享内容时，支持双向分享（发送分享内容的同时也可接收到分享内容）。

## 使用约束

* 手机与PC/2in1设备间碰一碰分享需登录相同的华为账号。
* 仅支持直板手机或折叠手机直板态与PC/2in1屏幕碰一碰分享。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/x8TnPMRMQda6amZ0Gc50xA/zh-cn_image_0000002829748245.png?HW-CC-KV=V1&HW-CC-Date=20261209T043854Z&HW-CC-Expire=31536000000&HW-CC-Sign=754B4C967F2DA23578F2DEC86E35BFF5014B3C1F8204A9E189FD2AF69385E5D9)
* 轻碰屏幕交互约束：

  + 手机与PC/2in1屏幕俯视夹角应≤5°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/0l0wSnqOQeGGjr-0uy85dA/zh-cn_image_0000002801308390.png?HW-CC-KV=V1&HW-CC-Date=20261209T043854Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A413BB055C6C6291440A60DC7FB218A5BE176C7DA8E7C64D649A70334B9FB30)
  + 手机与PC/2in1屏幕侧视夹角应＞35°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/BqZUJDeMQx6xmdP_S7AIOA/zh-cn_image_0000002801148450.png?HW-CC-KV=V1&HW-CC-Date=20261209T043854Z&HW-CC-Expire=31536000000&HW-CC-Sign=463F3A4FE99AA5EF570C6D75D29DF41210D901E205CA5067ABEDE11586D5E750)
  + 手机与PC/2in1屏幕正视夹角应≤25°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/tLu21JzmSvKPEtGeA4I41Q/zh-cn_image_0000002829708305.png?HW-CC-KV=V1&HW-CC-Date=20261209T043854Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1C8091656211534CB7F2755231305EE96339ED519F28003A41EBDB326C43CB5)
  + 手机不能超出PC/2in1设备屏幕。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/azzP7XrNRu6znM9fC95M2w/zh-cn_image_0000002829748247.png?HW-CC-KV=V1&HW-CC-Date=20261209T043854Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E487A1CCBD82DE278442E6E3D94332DC6F38DE36514B47252B7D6DD4E21EA57)
* 支持官方手机保护壳，不支持过厚的手机外壳。

## 环境要求

* 支持的PC/2in1系统：[HarmonyOS 6.0.0 Beta1](../harmonyos-releases/overview-600.md#section1836613212578)及以上版本。
* 集成开发环境：[DevEco Studio 6.0.0 Beta1](../harmonyos-releases/overview-600.md#section1836613212578)及以上版本。

## 代码示例

* PC/2in1作为发送端接入参考：[发送分享数据](knock-share-between-phones-content.md#发送分享数据)
* PC/2in1作为接收端接入参考：[分享内容直达应用界面](knock-share-pc-phones-sandbox.md)
