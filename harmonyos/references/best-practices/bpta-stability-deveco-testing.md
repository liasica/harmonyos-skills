---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-deveco-testing
title: 使用DevEco Testing进行稳定性测试
breadcrumb: 最佳实践 > 稳定性 > 稳定性检测 > 开发态稳定性检测 > 稳定性测试 > 使用DevEco Testing进行稳定性测试
category: best-practices
scraped_at: 2026-12-16T17:15:25+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:4abd89a71b527e63c1a55ba23c04de80363efeeaf04dad0cb2bd94683e837ab4
---

本文介绍DevEco Testing为HarmonyOS NEXT应用开发者提供的稳定性测试服务，涵盖稳定性基础质量测试和应用探索测试。稳定性基础质量测试依据HarmonyOS NEXT稳定性测试建议，提供应用稳定性基础检测能力，帮助开发者快速上手稳定性测试。应用探索测试采用基于专家经验的智能遍历方法，驱动测试高效执行，构建应用专属测试模型，帮助开发者有效识别应用故障。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/CaWNnrx6RheywqTsh4LY3w/zh-cn_image_0000002807503030.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FD5C4FFDBAB6158A49C82741D5658FE50561BE3DAAB9AD54FE22F8D00D36527)

## 稳定性基础质量测试

**稳定性基础质量测试**：根据应用稳定性建议，检测应用运行过程中是否存在应用崩溃、资源过载、内存泄漏等异常情况。

**创建任务**

进入DevEco Testing客户端，在左侧菜单栏选择“测试服务”，点击“稳定性基础质量测试”服务卡片，即进入任务创建界面。按需配置任务参数，点击创建任务即开始测试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/SGHsja_cQO6YT58zhYRynw/zh-cn_image_0000002807783022.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=55DD2A7B88B51E4C903E0A4A55EAE530D577E658875B62AC1361254226FB361C)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/7LjYTYKoQQqqnia8iTBpyA/zh-cn_image_0000002835663023.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B5A747B9BF006BBEF7710124582B419D4EFDDC6CEE311B34E1403B8465B4346)

测试过程中，在测试页面可以看到测试进度、检测状态、实时投屏及执行日志。

**查看报告**

测试完成后，自动生成测试报告。报告包含任务信息、结果统计、检测规则。

任务信息中，可查看当前应用信息、任务执行时长及详细的环境参数（配置信息及环境信息），点击打开目录按钮支持导出HTML的报告文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/vbMtvVRVQWiaY-fvLJsFvQ/zh-cn_image_0000002835943025.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E4F8E0AFD3EDBF6D3B50FEE675A80D8192AC8DA3BE10E8C849D1D91FE2F4029)

测试概览中，包含结果统计及检测规则，可直观查看本次任务中，测试项检测结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/BxsWdmqSQ2KJ5TM8L_vnvQ/zh-cn_image_0000002807503032.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=350B312B42D3F970C7DCAE266F76175EDC1839166B299100124A964DDF9C2105)检测不通过或检测异常的规则项，点击查看详情即可查看异常问题详情，包含检测项概览、测试截图、问题列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/c7NeVAmJTQ2jFsCRdXIzGA/zh-cn_image_0000002807783024.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D14F544924579142C61E9FCDB5E79DAD4077A34B1015C103C1E19FA2265213A)点击查看按钮，支持查看测试过程中的日志，用户可结合问题描述及日志详情进一步分析。

**说明** 

更多测试服务详情，请前往DevEco Testing客户端->专项测试->稳定性基础质量测试->任务创建页->测试指南中查询。

更多应用稳定性体验优化建议及问题定位，请查阅：[应用稳定性体验建议](../harmonyos-guides/experience-suggestions-stability.md)及[CppCrash问题定位](../doccenter-dev-faq/stability-kit-troubleshooting-0008.md)。

## 其他专项测试

请参考：[其他测试服务](../doccenter-testing/other-test.md)。

## 探索测试

请参考：[内存泄漏测试](../harmonyos-guides/stability-testing.md#section1896912152183)。
