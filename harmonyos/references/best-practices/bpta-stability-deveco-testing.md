---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-deveco-testing
title: 使用DevEco Testing进行稳定性测试
breadcrumb: 最佳实践 > 稳定性 > 稳定性检测 > 开发态稳定性检测 > 稳定性测试 > 使用DevEco Testing进行稳定性测试
category: best-practices
scraped_at: 2026-12-19T07:35:37+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:56a935cd974508338ad01528c15a363399a931d41af4656bec2e1822092e5252
---

本文介绍DevEco Testing为HarmonyOS NEXT应用开发者提供的稳定性测试服务，涵盖稳定性基础质量测试和应用探索测试。稳定性基础质量测试依据HarmonyOS NEXT稳定性测试建议，提供应用稳定性基础检测能力，帮助开发者快速上手稳定性测试。应用探索测试采用基于专家经验的智能遍历方法，驱动测试高效执行，构建应用专属测试模型，帮助开发者有效识别应用故障。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/nbhc4icoRnOba_29BSonww/zh-cn_image_0000002810391148.png?HW-CC-KV=V1&HW-CC-Date=20261218T233537Z&HW-CC-Expire=31536000000&HW-CC-Sign=211DF7C32A0848265B69397544182B9B292668EAF82EEDD578B5F65A23D15FD2)

## 稳定性基础质量测试

**稳定性基础质量测试**：根据应用稳定性建议，检测应用运行过程中是否存在应用崩溃、资源过载、内存泄漏等异常情况。

**创建任务**

进入DevEco Testing客户端，在左侧菜单栏选择“测试服务”，点击“稳定性基础质量测试”服务卡片，即进入任务创建界面。按需配置任务参数，点击创建任务即开始测试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/EYjlSxrHTv26flH-5enETQ/zh-cn_image_0000002810551150.png?HW-CC-KV=V1&HW-CC-Date=20261218T233537Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3F7636F15EF8CC3155D39F06381F9DB356262DE4566153E0F4E482774F5E130)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/c8r6zruXQYK8Oeh59K2eoA/zh-cn_image_0000002838671085.png?HW-CC-KV=V1&HW-CC-Date=20261218T233537Z&HW-CC-Expire=31536000000&HW-CC-Sign=C71BFC1740DB53C3A246B5A924B76937FC928F05C9BE9B355EABF3BB73C5A807)

测试过程中，在测试页面可以看到测试进度、检测状态、实时投屏及执行日志。

**查看报告**

测试完成后，自动生成测试报告。报告包含任务信息、结果统计、检测规则。

任务信息中，可查看当前应用信息、任务执行时长及详细的环境参数（配置信息及环境信息），点击打开目录按钮支持导出HTML的报告文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/F-nO17bjTouYtALipP8gZQ/zh-cn_image_0000002810391144.png?HW-CC-KV=V1&HW-CC-Date=20261218T233537Z&HW-CC-Expire=31536000000&HW-CC-Sign=969C73FB9FAAF2C417F739121400181658E45C9409DA24E5C5D0B02DC91C53E1)

测试概览中，包含结果统计及检测规则，可直观查看本次任务中，测试项检测结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/FdNBzx6xSjuaSD4P2m_xdw/zh-cn_image_0000002838551065.png?HW-CC-KV=V1&HW-CC-Date=20261218T233537Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DFE09368A6EB05A1C717A4B9CDB02C64D982C49A1EAD309389A05392FF19533)检测不通过或检测异常的规则项，点击查看详情即可查看异常问题详情，包含检测项概览、测试截图、问题列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/hYBVlH_oTMCbDFJOWvHvUA/zh-cn_image_0000002838671079.png?HW-CC-KV=V1&HW-CC-Date=20261218T233537Z&HW-CC-Expire=31536000000&HW-CC-Sign=89B76FEDFCB3434AAA605E59A059D4C5E4996D29564A700BFBDD40652B2F8794)点击查看按钮，支持查看测试过程中的日志，用户可结合问题描述及日志详情进一步分析。

**说明** 

更多测试服务详情，请前往DevEco Testing客户端->专项测试->稳定性基础质量测试->任务创建页->测试指南中查询。

更多应用稳定性体验优化建议及问题定位，请查阅：[应用稳定性体验建议](../harmonyos-guides/experience-suggestions-stability.md)及[CppCrash问题定位](../doccenter-dev-faq/stability-kit-troubleshooting-0008.md)。

## 其他专项测试

请参考：[其他测试服务](../doccenter-testing/other-test.md)。

## 探索测试

请参考：[内存泄漏测试](../harmonyos-guides/stability-testing.md#section1896912152183)。
