---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer-testing
title: 导入DevEco Testing的检测报告进行诊断
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 导入DevEco Testing的检测报告进行诊断
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:20+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:3de66615e67fdadd9d5459bd0e92ca097b2424564c73acb234c0d8d6881fec51
---

从DevEco Studio 6.0.0 Beta3版本开始，支持在DevEco Testing中进行性能相关测试生成检测报告后，导入到AppAnalyzer进行诊断和分析，获得可能的故障原因并生成体检报告。

## 前置操作

体检前，请先在DevEco Testing中测试并导出检测报告，具体操作方式请参考[性能基础质量测试](performance-testing.md#section12324184817324)或[场景化性能测试](performance-testing.md#section8642101711299)。

## 进行体检

**说明** 

由于DevEco Testing和AppAnalyzer在检测能力、检测方法以及场景识别上存在差异，所以通过DevEco Testing检测并导入AppAnalyzer诊断和直接通过AppAnalyzer检测并诊断，检测和诊断结果会出现不一致的情况。

### DevEco Studio 6.0.1 Beta1及以上版本

1. 点击菜单栏**Tools >** **AppAnalyzer**，打开AppAnalyzer页面，点击底部**History**，点击右上角的**Import > Testing Report**，根据界面提示，确保即将导入的检测报告满足相关要求。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/ohK4rQoySRGxthK00i4xbA/zh-cn_image_0000002793022926.png?HW-CC-KV=V1&HW-CC-Date=20261209T043920Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B1CB0B9A04465CF461E2EF4BB9ADE4900900076E7E9ED516A520C39DEC08428)
2. 选择从DevEco Testing导出的报告（zip文件），点击**OK**后，等待AppAnalyzer导入数据并对问题进行诊断分析。AppAnalyzer仅支持对DevEco Testing中的部分指标进行诊断，具体请参考[检测指标](ide-app-analyzer-testing.md#section16156317171913)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/xw-33ZKWQLeYPE1-_p1IwA/zh-cn_image_0000002821742863.png?HW-CC-KV=V1&HW-CC-Date=20261209T043920Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C4E5FC2A6CE58E14F9263C77FD7A2B9286EBCA2793A5A99ED6BAE093EA0EF9D)
3. 诊断完成后，查看测试报告如下。
   * **源文件、调优文件（包含trace文件和调用栈文件）或snapshot文件、时间戳等**：点击源文件可跳转到问题源码，点击调优文件或snapshot文件支持直接拉起性能分析工具Profiler并导入性能检测的问题数据进行调优分析，点击时间戳可以打开Profiler并定位到问题发生的时间范围。
   * **分析文档**：点击链接可跳转至官网文档，参考文档对检测出来的问题进行分析。
   * **优化建议**：针对可能的故障原因，给出对应的最佳实践，点击链接可跳转至官网文档。

   从DevEco Studio 6.0.2 Beta1版本开始，如果在体检中遇到问题，可点击报告右上角的**User Feedback**向我们反馈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/ZOgWwjtKQRu2SNul2WP0CA/zh-cn_image_0000002821822863.png?HW-CC-KV=V1&HW-CC-Date=20261209T043920Z&HW-CC-Expire=31536000000&HW-CC-Sign=E91AC563C0AEB30AAE79D016D0E2A6EEA12ED8D304E9A39D5072B59C27FC4D41)

### DevEco Studio 6.0.1 Beta1以下版本

1. 点击菜单栏**Tools >** **AppAnalyzer**，打开AppAnalyzer页面，点击底部**历史记录**按钮，进入历史记录页面。
2. 点击右上角的**检测报告导入**按钮，首次测试时，请根据AppAnalyzer的指引，下载Python及三方库，并根据界面提示，确保即将导入的检测报告满足相关要求。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/YLazqKAtSiaruO9WoAUVWA/zh-cn_image_0000002793022920.png?HW-CC-KV=V1&HW-CC-Date=20261209T043920Z&HW-CC-Expire=31536000000&HW-CC-Sign=A257FE4BDBB3562BAA9DDB9143021BC683D8F415D14A2EE11646BDFBC1AB5A4F)
3. 选择从DevEco Testing导出的报告（zip文件），点击**确认**后，等待AppAnalyzer导入数据并对问题进行诊断分析。AppAnalyzer仅支持对DevEco Testing中的部分指标进行诊断，具体请参考[检测指标](ide-app-analyzer-testing.md#section16156317171913)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/ETY8gEnoQeqrdieaZG7llw/zh-cn_image_0000002821742865.png?HW-CC-KV=V1&HW-CC-Date=20261209T043920Z&HW-CC-Expire=31536000000&HW-CC-Sign=07E5F33FA37CE8156D5435041BFD35C47B768D6754216D44BC8FA341AADDBF01)
4. 诊断完成后，查看测试结果如下。
   * 测试报告：测试结果的汇总信息，点击**详情链接**可跳转到对应场景的详情报告。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/qceqh3XgSbGLVxhdtQCW7w/zh-cn_image_0000002821742857.png?HW-CC-KV=V1&HW-CC-Date=20261209T043920Z&HW-CC-Expire=31536000000&HW-CC-Sign=05F09C85F9DADAE0DFCDCD728E51DE8D68B45803223B1FB34DD877215038857C)
   * 详情报告：给出详细的测试结果、可能的故障原因和对应的优化建议。
     + **开始/结束页面、时间戳、调优文件（包含trace文件和调用栈文件）或snapshot文件等**：点击开始/结束页面可跳转到问题源码，点击时间戳可以打开性能分析工具Profiler并定位到问题发生的时间范围，点击调优文件或snapshot文件支持直接拉起Profiler并导入性能检测的问题数据进行调优分析。
     + **分析文档**：点击链接可跳转至官网文档，参考文档对检测出来的问题进行分析。
     + **优化建议**：针对可能的故障原因，给出对应的最佳实践，点击链接可跳转至官网文档。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/zehq1NIKQdy-rE_HD1UK6g/zh-cn_image_0000002792862960.png?HW-CC-KV=V1&HW-CC-Date=20261209T043920Z&HW-CC-Expire=31536000000&HW-CC-Sign=460E0A551BDCFB62649CEF5ECFFA2C1F5FB6DB9AC1DE43A832D8CEDE724EC3B9)

   **说明** 

   由于DevEco Testing和AppAnalyzer在检测能力、检测方法以及场景识别上存在差异，所以通过DevEco Testing检测并导入AppAnalyzer诊断和直接通过AppAnalyzer检测并诊断，检测和诊断结果会出现不一致的情况。

## 检测指标

AppAnalyzer会将DevEco Testing测试用例的操作归类为以下场景，仅支持对部分指标进行诊断，具体如下。

| 场景 | 检测指标 |
| --- | --- |
| 页面间转场 | 点击响应时延 |
| 点击完成时延 |
| 转场卡顿率 |
| 页面滑动 | 滑动响应时延 |
| 滑动卡顿率 |
| 冷启动 | 完成时延 |
| 页面内转场 | 滑动响应时延 |
| 点击响应时延 |
| 点击完成时延 |
| 滑动卡顿率 |
| 起播时延 |
