---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/knock-share-pc-phones-overview
title: 概述
breadcrumb: 指南 > 应用服务 > Share Kit（分享服务） > 碰一碰分享 > 手机与PC/2in1碰一碰分享 > 概述
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:22+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:d034c08d5fe3cfde71a784e7ef56fe94579ec86d991e0b41c3bd929741481d67
---

## 场景介绍

Share Kit支持Phone和PC/2in1之间的碰一碰分享。利用PC/2in1设备的屏幕感知能力，识别Phone轻碰屏幕的动作及位置，实现PC/2in1窗口级的交互。

**从6.1.0(23)版本开始，支持Phone与Tablet设备之间的碰一碰分享。支持机型的产品型号也可以参考[社区问答贴](https://developer.huawei.com/consumer/cn/forum/topic/0204230812498813456?fid=0104164651529951067)。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/Ie2u7WWbTQWnuxN3g1XYMA/zh-cn_image_0000002834466389.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=493804E0B88C721D84837752FA277F1FFBB80B90A6F0C0D77D65C90783D646CD)

## 业务流程

* PC/2in1设备作为数据接收端

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/n0AhBShsSNW3s3-B0isyqA/zh-cn_image_0000002806146648.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=98C80400A15B89E7F90469341831009DFE5BD57EF937B0B3474FA822724858BB)
* PC/2in1设备作为数据发送端

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/ZgkyynrVQReMX1luJB2IKg/zh-cn_image_0000002834386409.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE20801D99DC1DC4932EC9220D1F1C687317C56ED2AEBD76EFBBF7299451DA56)

## 双向分享限制

从6.0.0(20) Beta5版本开始，手机与PC/2in1设备之间不支持双向分享。遵循以下机制：

* 当手机前台有可分享内容时，无论PC/2in1设备前台窗口是否有可分享内容，优先将手机作为发送端，PC/2in1设备作为接收端。
* 当手机前台无可分享内容且PC/2in1设备前台窗口有可分享内容时，PC/2in1设备作为发送端，手机作为接收端。
* 当手机前台和PC/2in1设备前台窗口均无可分享内容时，遵循无内容分享逻辑。

对于6.0.0(20) Beta3及之前的版本，当手机前台和PC/2in1设备前台窗口均有可分享内容时，支持双向分享（发送分享内容的同时也可接收到分享内容）。

## 使用约束

* 手机与PC/2in1设备间碰一碰分享需登录相同的华为账号。
* 仅支持直板手机或折叠手机直板态与PC/2in1屏幕碰一碰分享。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/kKBsweLHRP-szahWtHL6VA/zh-cn_image_0000002805986720.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=F604E9720C7306E0E829F5F260432EA49772910272D48211C59A2E7A22902E84)
* 轻碰屏幕交互约束：

  + 手机与PC/2in1屏幕俯视夹角应≤5°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/zMu0lZX1RZ2EcymZR3muRQ/zh-cn_image_0000002834466403.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=23F204051D4580BA8FF8B6B5B232C8736A250CEA708E1FA853EBFC2AFECD51FD)
  + 手机与PC/2in1屏幕侧视夹角应＞35°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/SqhYu1UEQgCL0XwkixNyug/zh-cn_image_0000002806146650.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA80EDC6C46A0FF6F5BAA851D4DE71C253D673B287C5B9B0B294749E49929E82)
  + 手机与PC/2in1屏幕正视夹角应≤25°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/yDGAq10tS1eVjOjKnesvow/zh-cn_image_0000002834386411.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AE67B706BC0DB0B91A5849E331E14CC1E38DE5CDCBB8A7D67A7FAAFA5DEED41)
  + 手机不能超出PC/2in1设备屏幕。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/EL3wQ-zOTCmw_RtwpiWpEQ/zh-cn_image_0000002805986722.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=41FBD9612C126E40A4A80B4D05F1377FF0BFA34142CFB829CA975B388A4A4122)
* 支持官方手机保护壳，不支持过厚的手机外壳。

## 环境要求

* 支持的PC/2in1系统：[HarmonyOS 6.0.0 Beta1](../harmonyos-releases/overview-600.md#section1836613212578)及以上版本。
* 集成开发环境：[DevEco Studio 6.0.0 Beta1](../harmonyos-releases/overview-600.md#section1836613212578)及以上版本。

## 代码示例

* PC/2in1作为发送端接入参考：[发送分享数据](knock-share-between-phones-content.md#发送分享数据)
* PC/2in1作为接收端接入参考：[分享内容直达应用界面](knock-share-pc-phones-sandbox.md)
