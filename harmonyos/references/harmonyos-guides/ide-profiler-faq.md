---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-faq
title: 优化应用性能常见问题
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 附录 > 优化应用性能常见问题
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:49+08:00
doc_updated_at: 2026-12-17
content_hash: sha256:8c014444424244108763721e8c0a421f5e0e2a0222e3d5e9459d3e1da682851e
---

## Native Leaks泳道录制捕获的泄漏数据减少或丢失

**问题现象**

应用生命周期中，使用Allocation模板在当前会话录制ArkTS Snapshot泳道后，未重启应用在后续会话直接录制Native Leaks泳道，可能会导致捕获的泄漏数据减少或丢失问题。

**解决措施**

录制ArkTS Snapshot泳道后，需重启应用，再录制Native Leaks泳道。

## Allocation模板录制时，仅能录制Memory泳道数据，重启应用后应用的进程号不变

**问题现象**

使用Allocation模板录制时，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/WHGXtEQLRzCY6qJW35ZnUQ/zh-cn_image_0000002810431572.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA462B5B58B8753C8C9C3C48D733C5F84F582B27FA6D21A2D83C48D7E9B0037B)开启启动模式后，单击任务窗口左上角的 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/ass-xMOeRBKN6qHzfCDfOw/zh-cn_image_0000002838591485.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=B116988586EB7FEA2C6984BDA22CF44AF2501DAC6A5B0F247F13E2B26FFE2EB3)或左侧的任务列表中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/E5ZCsErzTwmM74mm2H2loA/zh-cn_image_0000002810431574.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F092C4415042456425B03F050266EFEBC95FEC1761A7F54C901CFF9B2CA6DFC)，启动录制。当前仅能录制Memory泳道数据，不录制其它泳道数据；以及重启应用后，应用的进程号不变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/hi9i8bppQA2XASag_IjeQA/zh-cn_image_0000002838591489.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=99BC1ABF6C3662D4A719DE0940FFED819B7A1F787E7F24E7720072C82F36A9B9 "单击放大")

**可能原因**

启动录制时，应用会先退出[快启启动](../doccenter-references/api/js-apis-app-ability-hypersnapmanager.md)，再按常规方式启动，此时可正常抓取数据。当前启动录制时，应用未能退出快启模式，导致数据抓取失败。

**解决措施**

重启手机，或卸载并重新安装应用。

完成上述操作后，DevEco Profiler能够识别当前为录制数据场景，启动录制时，应用会退出快启启动（表现为每次启动应用后进程号发生改变），随后即可正常录制数据。
