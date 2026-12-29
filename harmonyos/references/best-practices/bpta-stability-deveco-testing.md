---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-deveco-testing
title: 使用DevEco Testing进行稳定性测试
breadcrumb: 最佳实践 > 稳定性 > 稳定性检测 > 开发态稳定性检测 > 稳定性测试 > 使用DevEco Testing进行稳定性测试
category: best-practices
scraped_at: 2026-12-29T10:56:57+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:9909ac590ec242f3c61a23de67bba3bb7f7d220397c78a2d4c858cb1e72bb5f5
---

**说明** 

本文章依赖的DevEco Testing平台仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

本文介绍DevEco Testing为HarmonyOS NEXT应用开发者提供的稳定性测试服务，涵盖稳定性基础质量测试和应用探索测试。稳定性基础质量测试依据HarmonyOS NEXT稳定性测试建议，提供应用稳定性基础检测能力，帮助开发者快速上手稳定性测试。应用探索测试采用基于专家经验的智能遍历方法，驱动测试高效执行，构建应用专属测试模型，帮助开发者有效识别应用故障。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/8VEEC1GTTjOKArcQCtsvbA/en-us_image_0000003600142199.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FEC7D6C9B84378D835E7C803A000227048BE00F73038569E173C31806DBC970)

## 稳定性基础质量测试

**稳定性基础质量测试**：根据应用稳定性建议，检测应用运行过程中是否存在应用崩溃、资源过载、内存泄漏等异常情况。

**创建任务**

进入DevEco Testing客户端，在左侧菜单栏选择“测试服务”，点击“稳定性基础质量测试”服务卡片，即进入任务创建界面。按需配置任务参数，点击创建任务即开始测试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/uE1FzV8rSKKKm7ZfceyphA/en-us_image_0000003600201741.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=46C511C33B041C54E69889957485F7644F96AB8E88BBBC52380672B21D475B00)

任务名称：用于标识任务，工具会根据时间生成默认任务名，支持自定义修改。

备注信息：按需填写任务备注信息，便于快速筛选报告。

测试设备：选择一个待测设备和待测应用。系统版本支持HarmonyOS 6.0及以上版本。

选择应用：可选择测试设备上已安装的应用；或安装新的应用，即在测试设备上安装新的应用包。

是否卸载应用：选择卸载应用后，测试时会进行卸载无残留检测，测试任务结束后将自动卸载被测应用。

是否开启多线程检测：打开后，系统支持检测应用多线程安全问题（例如：多个线程并发写入操作）。

是否开启[配置HWASan](bpta-stability-hwasan-detection.md#配置hwasan)时同步开启的MemDebug模式：打开开关以后，会打开被测应用的内存越界检测开关，可以辅助发现和定位内存越界类问题。

**说明** 

**稳定性基础质量测试最佳测试时长建议设置为8小时。**

**测试执行**

创建任务后，将会跳转到执行页，进入测试环境初始化阶段。待测试环境初始化完成，待测应用被启动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/cZyXRsF5RXWcQK1e8_hY7g/en-us_image_0000003600082253.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB32F9FD571BC55E1A7BE904A9A2B7F2833CF0EBA2C2BDE63B5DB67E5785FB36)

测试过程中，在测试页面可以看到测试进度、检测状态、实时投屏及执行日志。

**查看报告**

测试完成后，自动生成测试报告。报告包含任务信息、结果统计、检测规则。

任务信息中，可查看当前应用信息、任务执行时长及详细的环境参数（配置信息及环境信息），点击打开目录按钮支持导出HTML的报告文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/4ViggirsTQSB9QtA2PV3lQ/en-us_image_0000003600142200.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=7043965FF55CC64B41333464D40D79EA07A724533C7C5B62F7FB458C7DABE15B)

测试概览中，包含结果统计及检测规则，可直观查看本次任务中，测试项检测结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/moyUiwDNQbekG0UWjaX_tQ/en-us_image_0000003600201742.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=88232F5E9A6D94AB39F6CCCBB972649452B14BE34B549C85469E8157A1DF9C5B)检测不通过或检测异常的规则项，点击查看详情即可查看异常问题详情，包含检测项概览、测试截图、问题列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/YFYo2SLyTsygeqeaTojGcg/en-us_image_0000003600082254.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=43E248FBBA70A20C4E3060A4AB5E0631B708B53728F63BAF03446325F69C77F7)点击查看按钮，支持查看测试过程中的日志，用户可结合问题描述及日志详情进一步分析。

**说明** 

更多测试服务详情，请前往DevEco Testing客户端->专项测试->稳定性基础质量测试->任务创建页->测试指南中查询。

更多应用稳定性体验优化建议及问题定位，请查阅：[应用稳定性体验建议](../harmonyos-guides/experience-suggestions-stability.md)及[CppCrash问题定位](../doccenter-dev-faq/stability-kit-troubleshooting-0008.md)。

## 其他专项测试

请参考：[其他测试服务](../doccenter-testing/other-test.md)。

## 探索测试

请参考：[内存泄漏测试](../harmonyos-guides/stability-testing.md#section1896912152183)。
