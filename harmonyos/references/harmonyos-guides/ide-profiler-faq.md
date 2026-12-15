---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-faq
title: 优化应用性能常见问题
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 附录 > 优化应用性能常见问题
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:53+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:7b0227109ae97d58519b1374f5d273b6302fe05a91e36dbdb678e94ab092305f
---

## Native Leaks泳道录制捕获的泄露数据减少或丢失

**问题现象**

应用生命周期中，使用Allocation模板在当前会话录制ArkTS Snapshot泳道后，未重启应用在后续会话直接录制Native Leaks泳道，可能会导致捕获的泄露数据减少或丢失问题。

**解决措施**

录制ArkTS Snapshot泳道后，需重启应用，再录制Native Leaks泳道。

## Allocation模板录制时，仅能录制Memory泳道数据，重启应用后应用的进程号不变

**问题现象**

使用Allocation模板录制时，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/gmPCuDRnSDyzZ7ktblGEaQ/zh-cn_image_0000002824684387.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=844581BC4874EAC2D2AB5CEDB2EB357851D7B1DEBE4E6A25F7C998C55FD307FC)开启启动模式后，单击任务窗口左上角的 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/IRbMA1rrR3iasx-5034YYQ/zh-cn_image_0000002796204356.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=A965D3C0E40B3DCE5AA1D38B0BBA291F67B3747500AE4685FB9F7C343D036080)或左侧的任务列表中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/tfKMMhO7TpqLElRaBT8dAg/zh-cn_image_0000002796044412.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=2633568BDFF339FBA96132F607AF20C92D5679A9A79F773FAD7CED15A8C0D122)，启动录制。当前仅能录制Memory泳道数据，不录制其它泳道数据；以及重启应用后，应用的进程号不变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/ZF--0a7mSRudGACh4PyDWQ/zh-cn_image_0000002824564397.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=60C3A5B3EB8F2904D76D79375B906062E3E4DFB7895CA5D7A5FA9A3860883306 "单击放大")

**可能原因**

启动录制时，应用会先退出[快启启动](../doccenter-references/api/js-apis-app-ability-hypersnapmanager.md)，再按常规方式启动，此时可正常抓取数据。当前启动录制时，应用未能退出快启模式，导致数据抓取失败。

**解决措施**

重启手机，或卸载并重新安装应用。

完成上述操作后，DevEco Profiler能够识别当前为录制数据场景，启动录制时，应用会退出快启启动（表现为每次启动应用后进程号发生改变），随后即可正常录制数据。
