---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-faultlog-appkilled
title: 查看App Killed（应用终止）日志
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 查看App Killed（应用终止）日志
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:47+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:52adc3bf0887539b458c769716a0c5c79b51016ad79e2665e9b5dcf9de30a9f4
---

从DevEco Studio 6.0.2 Beta1版本开始，提供**AppKilled**窗口，用于查看设备上应用终止的相关信息，包括应用异常退出的时间、进程名、是否前台应用、异常退出原因，点击**recordId**可以查看详细的FaultLog信息。

如需对问题进行排查处理，请参考[App Killed（应用终止）检测](appkilled-guidelines.md)。

**说明** 

2in1、Tablet设备不支持查看APP\_INPUT\_BLOCK和THREAD\_BLOCK\_6S类型的数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/m_XJUJWzS26u0h2ESZZMVA/zh-cn_image_0000002821743511.png?HW-CC-KV=V1&HW-CC-Date=20261215T145847Z&HW-CC-Expire=31536000000&HW-CC-Sign=7871E5B7C440D8F6E59B13A4D432ED8AAC4767B556AB59EAFDDE3B68BFCEA58A)

支持按设备、应用和异常原因对信息进行过滤。从26.0.1版本开始，新增按类型批量过滤和按时间范围过滤。将不同的异常退出原因分为三大类，用户主动行为类、系统管理类和应用异常/崩溃类，点击大类名称可以全选该类别下的所有类型，默认会选择系统管理类和应用异常/崩溃类。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/tQQo71cFRFKyLrhDL_Rtdw/zh-cn_image_0000002792863608.png?HW-CC-KV=V1&HW-CC-Date=20261215T145847Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1949397D1EBF8029B561561A27B95E946E48F2620FC0774D819A35928C5F5AF)

当设备产生新的异常退出记录时，DevEco Studio会弹出消息提示框，点击**Jump to Log**即可跳转至AppKilled窗口查看。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/u-B0nPaDQX2MXBY73KbcaA/zh-cn_image_0000002821743515.png?HW-CC-KV=V1&HW-CC-Date=20261215T145847Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A195235D921BDB5BE6B517FDCDBBA7B197A5F50F1DB73DE117174145C89F4FD)
