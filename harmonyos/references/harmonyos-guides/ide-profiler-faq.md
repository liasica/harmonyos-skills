---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-faq
title: 优化应用性能常见问题
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 附录 > 优化应用性能常见问题
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:25+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:7dcb754a5f9888157c809d6487515f5c4eadfd6ec3efb822a088f6a47de19ef5
---

## Native Leaks泳道录制捕获的泄露数据减少或丢失

**问题现象**

应用生命周期中，使用Allocation模板在当前会话录制ArkTS Snapshot泳道后，未重启应用在后续会话直接录制Native Leaks泳道，可能会导致捕获的泄露数据减少或丢失问题。

**解决措施**

录制ArkTS Snapshot泳道后，需重启应用，再录制Native Leaks泳道。

## Allocation模板录制时，仅能录制Memory泳道数据，重启应用后应用的进程号不变

**问题现象**

使用Allocation模板录制时，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/8rqQadvATMyb6UDmBMHPcg/zh-cn_image_0000002824684387.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=C98C544E5E3CDAE5E7DF1407EB4B6329AC62D6097C579DEAD22C8721E4623071)开启启动模式后，单击任务窗口左上角的 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/1FNnZsRqTCeBabXYcCKQgw/zh-cn_image_0000002796204356.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=F318DD879CCD8BC1D6286727CB144042F185702BDE1B4C0C86C717220D7FB84E)或左侧的任务列表中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/U2L71PEeSZqfC_6C7xjQsA/zh-cn_image_0000002796044412.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=90F784A3448E262F5BE3A4BF615B815A3D80FBF1F4F076EB325561C851E6AD90)，启动录制。当前仅能录制Memory泳道数据，不录制其它泳道数据；以及重启应用后，应用的进程号不变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/1kH-POK2RdutkYv1lFAJ2A/zh-cn_image_0000002824564397.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF272746BB53A3C02DBAC42DD3E7A6F8ED3A64583AD9AC6137047C0D28EEBE0C "点击放大")

**可能原因**

启动录制时，应用会先退出[快启启动](../doccenter-references/api/js-apis-app-ability-hypersnapmanager.md)，再按常规方式启动，此时可正常抓取数据。当前启动录制时，应用未能退出快启模式，导致数据抓取失败。

**解决措施**

重启手机，或卸载并重新安装应用。

完成上述操作后，DevEco Profiler能够识别当前为录制数据场景，启动录制时，应用会退出快启启动（表现为每次启动应用后进程号发生改变），随后即可正常录制数据。
