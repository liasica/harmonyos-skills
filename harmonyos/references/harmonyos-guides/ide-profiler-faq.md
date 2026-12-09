---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-faq
title: 优化应用性能常见问题
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 附录 > 优化应用性能常见问题
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:25+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:c84b485f6a632f9d541bc23355e29f6805cd98c12535b05cb01c903e594d4455
---

## Native Leaks泳道录制捕获的泄露数据减少或丢失

**问题现象**

应用生命周期中，使用Allocation模板在当前会话录制ArkTS Snapshot泳道后，未重启应用在后续会话直接录制Native Leaks泳道，可能会导致捕获的泄露数据减少或丢失问题。

**解决措施**

录制ArkTS Snapshot泳道后，需重启应用，再录制Native Leaks泳道。

## Allocation模板录制时，仅能录制Memory泳道数据，重启应用后应用的进程号不变

**问题现象**

使用Allocation模板录制时，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/B_DcE7H0RV-Xh1bBaLdfyg/zh-cn_image_0000002824684387.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=64B990DE01382F4FEAEA4C4891BD2E4939A32AA936D30BA2CE0B35F39230B33A)开启启动模式后，单击任务窗口左上角的 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/XuEcM4DjTlK8otIwpVQSDg/zh-cn_image_0000002796204356.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=21E10C8168C361DBEFFECBB2A5395FB211B08F6136175774B58149C256FC9B7E)或左侧的任务列表中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/yAvve4EPTkGPIMCSDfec5g/zh-cn_image_0000002796044412.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=A39BD9851A2597F27043702255EC70A514E7EDA5D6D5D83CB0440D2B91FBB605)，启动录制。当前仅能录制Memory泳道数据，不录制其它泳道数据；以及重启应用后，应用的进程号不变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/42RSBF3cS42RaBWtz9Qx5A/zh-cn_image_0000002824564397.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4B2B903412E0176FCDA44A098D38B5D5962C1E6B5C5B923BC77AAE98171A6F6 "单击放大")

**可能原因**

启动录制时，应用会先退出[快启启动](../doccenter-references/api/js-apis-app-ability-hypersnapmanager.md)，再按常规方式启动，此时可正常抓取数据。当前启动录制时，应用未能退出快启模式，导致数据抓取失败。

**解决措施**

重启手机，或卸载并重新安装应用。

完成上述操作后，DevEco Profiler能够识别当前为录制数据场景，启动录制时，应用会退出快启启动（表现为每次启动应用后进程号发生改变），随后即可正常录制数据。
