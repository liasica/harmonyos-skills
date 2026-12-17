---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-faultlog-appkilled
title: 查看App Killed（应用终止）日志
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 查看App Killed（应用终止）日志
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:34+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:ffba7610fcbfcebc687d488e818b0dc7446b2c870a099aebbad6015d5144431f
---

从DevEco Studio 6.0.2 Beta1版本开始，提供**AppKilled**窗口，用于查看设备上应用终止的相关信息，包括应用异常退出的时间、进程名、是否前台应用、异常退出原因，点击**recordId**可以查看详细的FaultLog信息。

如需对问题进行排查处理，请参考[App Killed（应用终止）检测](appkilled-guidelines.md)。

**说明** 

2in1、Tablet设备不支持查看APP\_INPUT\_BLOCK和THREAD\_BLOCK\_6S类型的数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/YsKUJuP-RlmmIe0ktQb3pA/zh-cn_image_0000002821743511.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=41EA742D316777FFE4C6973BE80BEA3C2CB34CB6F33FE021A48E03A1F7869D98)

支持按设备、应用和异常原因对信息进行过滤。从26.0.1版本开始，新增按类型批量过滤和按时间范围过滤。将不同的异常退出原因分为三大类，用户主动行为类、系统管理类和应用异常/崩溃类，点击大类名称可以全选该类别下的所有类型，默认会选择系统管理类和应用异常/崩溃类。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/cSSvSim8SSSvRRMalG8YxQ/zh-cn_image_0000002792863608.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5DF19E22ED042ACCB0F49A4DEFD3B478C8922178619470AFCC86C21B9570052)

当设备产生新的异常退出记录时，DevEco Studio会弹出消息提示框，点击**Jump to Log**即可跳转至AppKilled窗口查看。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/DTkT64YsSiGUI9Xs6DvAfg/zh-cn_image_0000002821743515.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=23B1C8B822E50C33B0C14734E715835C7B72B15F47DEAA435D67CC9ECDBA621A)
