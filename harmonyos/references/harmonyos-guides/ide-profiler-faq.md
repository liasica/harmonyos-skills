---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-faq
title: 优化应用性能常见问题
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 附录 > 优化应用性能常见问题
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:42+08:00
doc_updated_at: 2026-12-29
content_hash: sha256:2ece5911568ffffb7f565932f5c400e7f6e1331bdab7c32db58ee95c6672d3a8
---

## Native Leaks泳道录制捕获的泄漏数据减少或丢失

**问题现象**

应用生命周期中，使用Allocation模板在当前会话录制ArkTS Snapshot泳道后，未重启应用在后续会话直接录制Native Leaks泳道，可能会导致捕获的泄漏数据减少或丢失问题。

**解决措施**

录制ArkTS Snapshot泳道后，需重启应用，再录制Native Leaks泳道。

## Allocation模板录制时，仅能录制Memory泳道数据，重启应用后应用的进程号不变

**问题现象**

使用Allocation模板录制时，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/dvuXZkn9TVqp-gL2W2T6fQ/zh-cn_image_0000002824684387.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCE7FEA7B7285BEDAC02DE0F37190BCD4B79731FC72E7806848D3D1FE16632D3)开启启动模式后，单击任务窗口左上角的 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/H71510OTS32zRkU8AXuOXA/zh-cn_image_0000002796204356.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDC8465CEC59B2CFF8B03FA505016702990926A1D9368F1CFF2CC69E099DE6FE)或左侧的任务列表中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/MCru7ERBQSOJ1GL1H_bQKA/zh-cn_image_0000002796044412.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF87662C77B5C39736A273A1422538A3121A65522179A37179466E557C6E6613)，启动录制。当前仅能录制Memory泳道数据，不录制其它泳道数据；以及重启应用后，应用的进程号不变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/cNdYSEMVST2B3BhITyq0Xw/zh-cn_image_0000002842005735.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D0606413A502548D121BD2BEFC7FD8B48D482B7ACC48B4D11A75AD8A87B6253 "单击放大")

**可能原因**

启动录制时，应用会先退出[快启启动](../doccenter-references/api/js-apis-app-ability-hypersnapmanager.md)，再按常规方式启动，此时可正常抓取数据。当前启动录制时，应用未能退出快启模式，导致数据抓取失败。

**解决措施**

重启手机，或卸载并重新安装应用。

完成上述操作后，DevEco Profiler能够识别当前为录制数据场景，启动录制时，应用会退出快启启动（表现为每次启动应用后进程号发生改变），随后即可正常录制数据。

## 如何使用DevEco Code分析调优文件

从26.0.1版本开始，智慧调优功能下线，后续使用DevEco Code分析调优文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/eGNV013aRXCITD_-q_SrCw/zh-cn_image_0000002842014905.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE8C915F87D14335A09AA48D5DB8E7C7C3D9623781529A023B5FFD43516D5789 "单击放大")

参考下述步骤分析调优文件。

1. 导出调优文件。点击会话面板中出现的数据导出按钮，将录制到的数据导出到本地进行保存![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/4MIujuGMQcmBU9SAQjEcIA/zh-cn_image_0000002814055068.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=79F8676B05D161DA6BABE3151C1EDBFB0075375294148468C90011FCA100FEA9)，更多请参考：[性能调优工具简介](ide-insight-description.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/C-Y-z5bTQjOg3lCkB_hZ6Q/zh-cn_image_0000002813895086.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A723C0090E08F28FD44F4661247BE69D794024D80BA73450A63C678BB1DB191 "单击放大")
2. 安装并启动DevEco Code，具体请参考[DevEco Code使用文档](ide-deveco-code-overview.md)。
3. 在DevEco Code终端交互界面中输入分析提示词，并向DevEco Code提供已导出的调优文件路径，即可启动智能分析。建议在提示词中明确文件路径、分析目标及期望输出，如：请分析D:/profiler/launch.insight性能调优文件，重点关注启动各阶段耗时，定位耗时异常的函数调用栈，并给出对应的代码优化建议。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/nC8e1RdAT7OriQdO5bD2SA/zh-cn_image_0000002842134905.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=4140849AF5F6E7DF4DB4D40FCFEB3F53016A60F741C111F4A09AB357AB762013 "单击放大")
