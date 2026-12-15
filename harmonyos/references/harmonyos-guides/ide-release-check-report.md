---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-release-check-report
title: 导入上架检测报告进行诊断
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 导入上架检测报告进行诊断
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:48+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:7890d8efcaded81601b426d833089710c3bb67ecb063e97613d25fdfb1f2693a
---

应用在AppGallery申请上架会对UX、稳定性、功耗、性能和兼容性等专项进行审核。从26.0.0版本开始，AppAnalyzer支持导入上架审核不通过的报告并进行诊断分析，帮助定位可能的故障原因并生成体检报告。

## 使用约束

* AppAnalyzer支持导入UX、功耗、性能专项报告进行诊断分析。
* AppAnalyzer仅支持对手机的报告进行诊断分析。

## 操作步骤

1. 点击菜单栏**Tools >** **AppAnalyzer**，打开AppAnalyzer页面，点击底部**History**打开历史报告页面，点击右上角的**Import** **> Release Check Report**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/SmxICmYBToadNrJZaEpwmw/zh-cn_image_0000002793022900.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=A37EA94A042B72DE5631433E7837F94F5172538A7B349E85D0051373099F86B4 "单击放大")
2. 确认需要导入的上架检测报告，点击**Import**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/Zv-CEw8tR3ij0NsBzRufhA/zh-cn_image_0000002821822839.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFAC5B5E7581BAD85CD70880CDB220B4A21B203B45A83242178F6CA1E452276A)
3. 根据界面提示，确保即将导入的上架报告满足相关要求。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/6t3-OCU4TpKi1MRpEgCbeA/zh-cn_image_0000002821822845.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C53804BB424B314CFD25ED90FF9881720B0C2F6F8E440B4134E71944DC339AF)

   选择是否授权AppAnalyzer获取应用上架驳回问题关联的hiperf数据，用于诊断问题的可能故障原因。在**AppAnalyzer**首页，点击底部**Settings**也支持进行堆栈授权**。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/-l8Fc1xIRlqW3hI54MlmyA/zh-cn_image_0000002821822849.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=522E5A4459F880443B80448C6871D3C0118ECAF1D9D570942AC8F875D3F1AB23)
4. 诊断完成后，会提示生成的体检报告的数量，请在当前的历史报告页面中查看对应的报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/uX8heT3mToSZVwMR0GC8fg/zh-cn_image_0000002792862932.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=02D49A600A50DC5281C5520D6E5205AB374A9C8E60A7CAD9B04C746A6A50E16C)
5. 查看体检报告。
   * **源文件、调优文件（包含trace文件和调用栈文件）或snapshot文件、时间戳等**：点击源文件可跳转到问题源码，点击调优文件或snapshot文件支持直接拉起性能分析工具Profiler并导入性能检测的问题数据进行调优分析，点击时间戳可以打开Profiler并定位到问题发生的时间范围。
   * **分析文档**：点击链接可跳转至官网文档，参考文档对检测出来的问题进行分析。
   * **优化建议**：针对可能的故障原因，给出对应的最佳实践，点击链接可跳转至官网文档。

   如果在体检中遇到问题，可点击报告右上角的**User Feedback**向我们反馈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/OQ1fi_qdRz2T7V_hlHAlfQ/zh-cn_image_0000002821742837.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=E430377D4CA6C219E67C74898B17E15E2C587E789D48626B04B7123D1A997A98)
