---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-release-check-report
title: 导入上架检测报告进行诊断
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 导入上架检测报告进行诊断
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:34+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:a8848f11f68fbe32901ffecb8d9e57ac96f537b53cedcb670b6cf1614c1faee5
---

应用在AppGallery申请上架会对UX、稳定性、功耗、性能和兼容性等专项进行审核。从26.0.0版本开始，AppAnalyzer支持导入上架审核不通过的报告并进行诊断分析，帮助定位可能的故障原因并生成体检报告。

## 使用约束

* AppAnalyzer支持导入UX、功耗、性能专项报告进行诊断分析。
* AppAnalyzer仅支持对手机的报告进行诊断分析。

## 操作步骤

1. 点击菜单栏**Tools >** **AppAnalyzer**，打开AppAnalyzer页面，点击底部**History**打开历史报告页面，点击右上角的**Import** **> Release Check Report**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/xIVK2er5RiWvFv4g6eCakA/zh-cn_image_0000002793022900.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DE162174CE983D93FDEEFE6728582E19195ADE767B9B997E48EF48245CFA86D "单击放大")
2. 确认需要导入的上架检测报告，点击**Import**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/rB4d6pQeRXuizJXnxQx3BA/zh-cn_image_0000002821822839.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=8887DA3FF067AA753D1A335547FAE0EA56D18D6EF52B2FB3087DA725CBBE5A9A)
3. 根据界面提示，确保即将导入的上架报告满足相关要求。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/RYWrp97jSwqM8ftso_OW0g/zh-cn_image_0000002821822845.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D8620822716DB9E015821A14AFD2039BF4A82439F050F4A056C7E43E4B25A61)

   选择是否授权AppAnalyzer获取应用上架驳回问题关联的hiperf数据，用于诊断问题的可能故障原因。在**AppAnalyzer**首页，点击底部**Settings**也支持进行堆栈授权**。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/4YaiHwTcTl6fe4y8EV9bUg/zh-cn_image_0000002821822849.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=E09808DE3CA1AD3B6F1AEB0CE2B44AFA72B36ADCE3BBE67152564495D7C19FBB)
4. 诊断完成后，会提示生成的体检报告的数量，请在当前的历史报告页面中查看对应的报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/elNie0alRU6EyR-Xx1A_LQ/zh-cn_image_0000002792862932.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2029060D34D81E94EBF40297BA5F51DC85BB0184DE3C186CDD2AEBF0F862B39)
5. 查看体检报告。
   * **源文件、调优文件（包含trace文件和调用栈文件）或snapshot文件、时间戳等**：点击源文件可跳转到问题源码，点击调优文件或snapshot文件支持直接拉起性能分析工具Profiler并导入性能检测的问题数据进行调优分析，点击时间戳可以打开Profiler并定位到问题发生的时间范围。
   * **分析文档**：点击链接可跳转至官网文档，参考文档对检测出来的问题进行分析。
   * **优化建议**：针对可能的故障原因，给出对应的最佳实践，点击链接可跳转至官网文档。

   如果在体检中遇到问题，可点击报告右上角的**User Feedback**向我们反馈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/ewcAbQLhSFKhuxoB0F9yJw/zh-cn_image_0000002821742837.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=75AB9C86064A9B12AC0D8AB4502F8E5F470C0674FCFC3AE3B940204AEF106CE0)
