---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-edit-area-code-generation
title: 编辑区对话
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 编辑区代码生成 > 编辑区对话
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:51+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:157dc3848678b30a41d8f8156a3a38543a5881e75178a49778a9cd838ffbc6be
---

CodeGenie提供Inline Edit能力，支持在ArkTS文件的编辑窗口中通过自然语言进行问答，基于上下文智能生成代码片段，提升代码可读性。

从DevEco Studio 6.0.2 Beta1开始，Inline Edit支持选择三方模型，根据指定的模型生成代码。

从DevEco Studio 6.1.0 Beta1开始，Inline Edit入口名称变更为Inline Chat。

1. 当前有以下两种方式唤醒Inline Chat对话框：
   * 若未选中代码片段，在代码编辑区域右键选择**CodeGenie > Inline Chat**（或使用快捷键**Alt+I**，macOS中为**Command+I**）。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/XEh2Z1GcTCmMOU4DJliijA/zh-cn_image_0000002810591898.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6EE2857ADAD13FDAE73411C381DC4E87CB8B161EB8A336D07D872DBDEBD705E)
   * 若选中一段代码，点击**Inline Chat（**或使用快捷键**Alt+I**，macOS中为**Command+I）**浮框，如未出现浮框，请参考如下操作启用。
     + 从26.0.0 Beta1版本开始，如未出现浮框，可在**File** > **Settings** > **CodeGenie >****Inline Chat**（macOS中为**DevEco Studio** > **Prefe****rences/Settings** > **CodeGenie** > **Inline Chat**）中勾选**Show inline chat floating hints**启用浮窗。
     + 从DevEco Studio 6.1.0 Release版本开始，如未出现浮框，可在**File** > **Settings** > **CodeGenie > Code Suggestion** **& Inline Chat**（macOS中为**DevEco Studio** > **Prefe****rences/Settings** > **CodeGenie** > **Code Suggestion & Inline Chat**）中勾选**Show inline chat floating hints**启用浮窗。
     + 从DevEco Studio 6.1.0 Beta2版本开始，如未出现浮框，可在**File** > **Settings** > **CodeGenie > Code Completion** **& Inline Chat**（macOS中为**DevEco Studio** > **Prefe****rences/Settings** > **CodeGenie** > **Code Completion & Inline Chat**）中勾选**Show Inline Chat tips**启用浮窗。
     + 在DevEco Studio 6.1.0 Beta2之前版本，如未出现浮框，可在**File** > **Settings** > **CodeGenie** > **Code Generation**（macOS中为**DevEco Studio** > **Prefe****rences/Settings** > **CodeGenie** > **Code Generation**）中取消勾选**Hide Inline Chat Overlay**选项。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/hC1nu5WzQF2g82XdkxHllw/zh-cn_image_0000002838711829.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA84C1ACC33FB904C36E6EC6A3A372DAE477C0384CCCC9AC4167805B6412F721)
2. 选择在CodeGenie中已配置的三方模型，或者使用内置模型。三方模型配置具体请参考[模型（Model）配置](ide-agent-model.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/l_UCaCeKQL2mDOcN_xP2vg/zh-cn_image_0000002838591817.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=223A72C01F2994A9FEE404F7047D622551515AAF21FB62A465716EE5A43C4A65 "单击放大")
3. 在对话框中输入代码功能描述，点击发送或在键盘输入回车，等待代码生成；或在对话框中输入"/"，选择不同的快捷指令，进行代码文件分析或生成分析报告等。内置模型从26.0.0 Beta1版本开始，支持使用快捷指令。

   快捷指令的具体操作如下：
   * 未选中代码片段，在对话框中输入"/"，在键盘输入回车或点击发送，对当前代码文件开始分析。点击**Stop Generation**，中断本轮代码生成过程。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/vZFM7Mi8Q-ORQOf8nLvsog/zh-cn_image_0000002838711831.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=717DCBC19F957F7DCCDEE5C51745E1FD47784B5B40D239834E8F6CDF3AEC0C7E)
   * 选中一段代码，在对话框中输入"/"，选择**Parameter Validation**（参数校验）、**Code Explanation**（代码注释）、**Code Optimization**（代码优化），可输入或不输入功能描述，在键盘输入回车或点击发送后等待生成，分析报告和参数校验等结果跟模型有关。点击**Stop Generation**，中断本轮代码生成过程。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/Mzd57R5vSLaDfEP6wrpslA/zh-cn_image_0000002810591900.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=279EF7DBBE6C5068C78F53180BA80896AEAC108571EE1182CBE8C421E867AF08 "单击放大")
4. 生成完毕将在编辑区展示本轮生成的代码内容，并通过不同颜色体现与当前代码的对比差异。
   * 绿色区域：新生成的代码内容。
   * 蓝色区域：对现有代码进行修改的内容。
   * 红色区域：删除的代码内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/BxDBOGguTUSsj4YoYmL9jQ/zh-cn_image_0000002810591902.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=70B26D0C005A4F95833881AC745AA103FCB6C932943F56B9B440D7D89C8189D3)
   * 点击Inline Chat对话框中**Accept All**（或使用快捷键**Alt+Enter**），接受当前生成的全部内容；
   * 点击Inline Chat对话框中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/cQbLMmbbTEi1Y-PxUiRnrg/zh-cn_image_0000002810431904.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF2762F35F2C873E7DFCF27EF554BC6A5801DD90C4D4E2F2E1874B67DB77E20A)刷新按钮**/****Regenerate**，将根据当前描述重新生成代码片段；
   * 点击编辑区中**Accept**（或使用快捷键**Shift+Ctrl+Y**，macOS上为**Shift+Command+Y**），分段逐一接受并保留生成内容；
   * 点击编辑区中**Reject**（或使用快捷键**Shift+Ctrl+N**，macOS上为**Shift+Command+N**），分段逐一拒绝并删除当前生成内容；
   * 点击**Further Edit**（或使用快捷键**Ctrl+K**，macOS上为**Command+K**），重新进行输入，开始新一轮问答。
