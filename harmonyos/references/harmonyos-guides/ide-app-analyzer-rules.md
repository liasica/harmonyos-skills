---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer-rules
title: 规则体检
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 规则体检
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:48+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:b929f8e0ab124e0f04c898003e789e1e0ed6ebea51373548d1a3be213ec66307
---

规则体检支持兼容性、性能、功耗等多种测试类型，开发者可自主选择不同的规则进行测试。

## 使用约束

使用26.0.0以下版本的DevEco Studio进行[性能](ide-app-analyzer-all-rules.md#section832281319229)相关的测试时，要求DevEco Studio版本与设备API版本配套；从DevEco Studio 26.0.0版本开始，DevEco Studio兼容API 20及以上的设备，无需与设备API版本配套，对于API 20以下的设备，DevEco Studio版本仍需与设备API版本配套。

## 前置操作

1. 通过以下任意一种方式，打开AppAnalyzer。
   * 点击菜单栏**Tools >** **AppAnalyzer**，打开AppAnalyzer页面。
   * 在编辑窗口右侧的工具栏，点击**AppAnalyzer**或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/nEaIpgC_Ql6FkkUIV8FSAw/zh-cn_image_0000002793023210.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=73585711CDA2EB39C451CD1DF29974EE9A98642652D59BF31E6D1E2F94C2E81D)，打开AppAnalyzer页面。
2. 连接设备或启动模拟器，并对应用进行[签名](ide-signing.md)。
   * 真机：参考[使用本地真机运行应用](ide-run-device.md)连接真机。
   * 模拟器：在AppAnalyzer首页创建或启动模拟器，具体请参考[管理模拟器](ide-emulator-management.md)。
3. 如果使用DevEco Studio 6.0.1版本，未配置Python环境时，请根据界面提示，下载Python及三方库。或者点击AppAnalyzer底部**Python 配置**按钮进行配置。
4. 如果使用DevEco Studio 6.0.0 Beta2之前的版本，需要先编译生成HAP或HSP。使用Beta2及以上的版本，无需提前编译。

## 进行体检

### DevEco Studio 6.0.1 Beta1及以上版本

1. 点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/avGxAap4SZaZo9G7q5Go9Q/zh-cn_image_0000002821743147.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A066885AE62101CFEC141BA581924E690A46B5F6D671541EFD9A9B80B70A26A)图标选择Product、Target和构建模式，点击**Apply**后，在AppAnalyzer的首页中可查看对应的编译产物和构建模式。关于Product、Target、构建模式的介绍请参考[配置多目标产物](ide-customized-multi-targets-and-products-guides.md)和[指定构建模式](ide-hvigor-compilation-options-customizing-guide.md#section192461528194916)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/XX_1StgtTmucd_zHhxlryw/zh-cn_image_0000002792863228.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=444F9DCBDF0EE15796167A8E439F191BD25E667C5EF8F2306012E409390A9954)
2. 在**AppAnalyzer**页面，选择**规则体检**，选择预置的体检卡片，或根据需要自定义卡片。
   * 点击预置的卡片开始体检，如需查看卡片包含的体检规则，请点击卡片右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/nQyazbc7QI6PGRIcRCuh7A/zh-cn_image_0000002821823153.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=C28033B790795C7CA02FE948EFD888721B8AD817636E9F8A721B03251935A6E7)按钮，规则详情请参考[规则总览](ide-app-analyzer-all-rules.md)。
   * 如果需要自定义体检规则，点击**+**，选择自动/手动测试和体检规则，部分规则可修改单次录制时长，请根据界面提示进行修改。

     如果仅选择稳定性规则，从DevEco Studio 6.0.2 Beta1版本开始，支持录制回放遍历模式，开发者先手动录制在设备上的操作，录制结束后AppAnalyzer会自动保存录制文件，选择录制文件开始体检后，AppAnalyzer会按照设置的回放时长，自动循环执行录制的操作，体检结束后可[查看报告](ide-app-analyzer-rules.md#li22241112508)。

     **说明** 

     + 请确保录制过程可循环，例如从B页面开始录制，最后结束录制时要停留在B页面。
     + 录制回放功能仅支持直板机真机。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/oc7mV06PQoO3TUN1SCrO4Q/zh-cn_image_0000002793023200.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=24D764B61133CEF8C6105DE26F8120585FFECED79A947EFB194FEC35D87547C4)

   **说明** 

   以下体检规则不支持在编译模式为release下运行，请把编译模式切换到debug再重新检测：组件树节点数目过大、执行函数耗时过长、渲染界面耗时过长、ForEach中item数量过大。
3. 开始体检后，请等待AppAnalyzer完成构建、签名、安装等操作。如果本次体检依赖Python三方库并且本地未安装，AppAnalyzer会同步下载安装三方库。在测试过程中，请保持连接的设备为解锁亮屏状态。
   * 如果是自动测试，根据界面提示，登录应用账号后点击继续按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/gR0j0Y0zRlqvApnZdKlW7Q/zh-cn_image_0000002821743153.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CD5F6ACBC8B97C82E6BD6D57FED7954D1399224EBB62B85F0ECDA2E991B2955)，继续测试；或者无需登录账号，直接点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/A8tGA5RsSBK7eFRsljeREQ/zh-cn_image_0000002821743137.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EA4603D7CEC85C522A8F5BA81F33D5A0C7FC69A3CF7F2E12B25854DB552D910)按钮继续测试。
   * 如果是手动测试，根据界面提示，点击开始按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/PFDklF0vTPKD-pnEAcXBRQ/zh-cn_image_0000002821823149.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0BEB4B4DA713D6C267912FBE203F1B097981D72124FF09B0EAC8A32E9858B92)开始录制，并手动遍历应用/元服务的功能。如果在录制时间范围内未遍历完成，可继续点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/DTalGQl1Q8SMi-dAMuFGHQ/zh-cn_image_0000002792863234.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=81108225482843F55A00943CF23DFD4E7F6B2EA4123E300BA705C6A0458697C6)按钮，进行多次遍历，遍历完成后点击结束按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/CNvNBo8XTZyjKaSPCbHsMg/zh-cn_image_0000002793023204.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5C0435AA5B65FC6C31FB25DD404110119C20466EFCCB42843FBC6E3128C2E12)。
4. 查看测试报告，包含以下内容。
   * **源文件、调优文件（包含trace文件和调用栈文件）或snapshot文件、时间戳等**：点击源文件可跳转到问题源码，点击调优文件或snapshot文件支持直接拉起性能分析工具Profiler并导入性能检测的问题数据进行调优分析，点击时间戳可以打开Profiler并定位到问题发生的时间范围。
   * **分析文档**：点击链接可跳转至官网文档，参考文档对检测出来的问题进行分析。
   * **优化建议**：针对检测出来的问题，给出对应的最佳实践，点击链接可跳转至官网文档。

   从DevEco Studio 6.0.2 Beta1版本开始，如果在体检中遇到问题，可点击报告右上角的**User Feedback**向我们反馈。

   从DevEco Studio 6.1.0 Release版本开始，支持导出报告，以实现报告的共享，具体可查看[导出报告](ide-app-analyzer-history-reports.md#section78017171818)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/stK33vPzTcS8vrBb3M3Q-w/zh-cn_image_0000002821743155.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=03CCA50590FB5F5865FBAB4106E83E5FE73AAAE0ED6959D58263B4931A76C808)

### DevEco Studio 6.0.1 Beta1以下版本

1. 如果使用DevEco Studio 6.0.0 Beta2及以上的版本，支持在体检过程中自动编译构建打包。点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/0Q4l9aKeTP2Kc5TmvYg30w/zh-cn_image_0000002821823155.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0649E47438659BD314F8145C841D923B6914C5E207120EE05AA5C9D3BEE724C)图标选择Product、Target和构建模式，关于Product、Target、构建模式的介绍请参考[配置多目标产物](ide-customized-multi-targets-and-products-guides.md)和[指定构建模式](ide-hvigor-compilation-options-customizing-guide.md#section192461528194916)。
2. 在**AppAnalyzer**页面，选择**规则体检**，选择自动或手动方式，**模块**选择框选择HarmonyOS应用/元服务工程模块。
   * 自动方式：体检时无需手动遍历，AppAnalyzer会自动检测。
   * 手动方式：体检时需要根据提示手动遍历HarmonyOS应用/元服务的功能。

   **说明** 

   * 如果使用DevEco Studio 6.0.0 Beta2之前的版本，只有已经完成签名编译打包的模块才能被选中。
   * 支持同时添加多个模块，要求所有模块的bundleName相同，且只能包含一个entry。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/Yxl-jDX7Sgywb27c_uEuBw/zh-cn_image_0000002821743141.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=497B7F0FE05BF3501EEBCC3CE00E9AEE6EFECE8DBF41E5E26844A725393944D1)
3. 选择待测试的规则，规则详情请参考[规则总览](ide-app-analyzer-all-rules.md)，然后在**AppAnalyzer**页面底部单击**开始**按钮，开始测试。部分测试规则依赖Python，请根据AppAnalyzer的指引，下载Python及三方库。在测试过程中，请保持连接的设备为解锁亮屏状态。

   **说明** 

   * 请勿在测试完成前点击结束，如果提前结束测试会导致测试结果不准确。
   * 支持Python 3.9~3.12版本，推荐使用Python 3.11.7版本。
   * 部分规则体检会进行投屏，如果测试过程中同时使用其他投屏工具，如DevEco Testing，可能会对UX测试的投屏造成干扰。如果投屏中断或不同步，可点击左上角刷新按钮重新投屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/v590vNDITKa3eYhsO6ohkg/zh-cn_image_0000002792863236.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A3195F03CB0CF262E70EE880BF33680D769F6A203AAE537271142A1654F9661)
4. 如果是手动方式，在安装应用/元服务完成后，需要根据提示手动遍历HarmonyOS应用/元服务的功能。手动遍历完成后点击**结束**按钮停止测试任务，等待数据解析完成后，查看测试结果如下。

   * 测试报告：检测结果的汇总信息，点击**详情链接**可跳转到对应的详情报告。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/6opbCbwhTF-8uPmsgrO2XQ/zh-cn_image_0000002821743143.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F378F9745218F0B9412D00781E104DA03D066F15C4CC3FB4DE3FC4AC6BF4483)
   * 详情报告：只包含检测失败的规则，给出详细的测试结果、相关的定位文件和对应的优化建议。
     + **源文件、调优文件（包含trace文件和调用栈文件）或snapshot文件、时间戳等**：点击源文件可跳转到问题源码，点击调优文件或snapshot文件支持直接拉起性能分析工具Profiler并导入性能检测的问题数据进行调优分析，点击时间戳可以打开Profiler并定位到问题发生的时间范围。
     + **分析文档**：点击链接可跳转至官网文档，参考文档对检测出来的问题进行分析。
     + **优化建议**：点击链接可跳转至官网文档，参考文档对检测出来的问题进行优化。
     + **Code Linter**：在“最佳实践测试”项目中，可直接在拉起Code Linter的同时，传递有问题的代码文件名，自动执行代码检查。在“快速性能测试”和“性能测试”项目中，因无代码文件名等信息，部分检测规则不支持自动执行代码检查，仅支持拉起Code Linter。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/L7jsirFzTIuvUL-dDGBkkA/zh-cn_image_0000002792863242.png?HW-CC-KV=V1&HW-CC-Date=20261215T145848Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8707B7F339C84D59DEC89DD3E99480A5C0942F459C390ACF87F9B8F8237ABBA)
