---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide--code-generation
title: 代码生成
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 智能执行 > 代码生成
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:55+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:978cd86009e1729b79d682e9869812a1a2512c0cd836988b9d975086041813ff
---

CodeGenie具备自然语言代码生成能力，在**对话框内**输入代码需求描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/QzyNWgmxQiiIwhtZhxsDkw/zh-cn_image_0000002821822941.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD52DBE438E062C59D571B056B2DE794C4E1C82939C43285382F4D0019985BBB)发送，将自动生成符合要求的代码段。

DevEco Studio 6.0.2 Beta1之前版本，生成的代码一键复制![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/gP2aHtaxTQ2r2M5YhGw3kg/zh-cn_image_0000002793022988.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=54E41B4FCAF931ADBF63727ECFA6313BB4D7483DFB443CB6CE85FF0B56234D72)或一键插入![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/TFXT48E5R8qlqFEeQ0a0oQ/zh-cn_image_0000002821742935.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=035A07CCB74A249E465ADACF9331BE9F05FED731F7CB32C0E77D1A683B68AFD9)至编辑区当前光标位置。

在DevEco Studio 6.0.2 Beta1版本，生成的代码直接应用到代码文件中；在**Changed Files**中可查看被修改的文件，修改前后内容对比，逐项接受或拒绝；代码还原，以及支持在问答区编译验证功能。

从DevEco Studio 6.0.2 Release版本开始，使用HarmonyOS Act智能体时，生成的代码直接应用到代码文件中；在**Changed Files**中可查看被修改的文件，修改前后内容对比，逐项接受或拒绝；代码还原，以及支持在问答区编译验证。

**操作步骤**

1. 选择HarmonyOS Act智能体，在对话框输入功能描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/nwQqqLTJS0eQdwARaEZybg/zh-cn_image_0000002793022994.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=167509E0276D2B3A97359338276F4C9810C5F98C1EF322A41BF1B121994F897D)发送，等待生成。
2. 在问答区域的**Changed Files**可以查看被修改的文件，点击文件对比修改前后差异；将鼠标悬浮在文件路径上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/9hJIsDdbRR6JrPJMurE9Uw/zh-cn_image_0000002792863022.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F8892B03978A0FFC425B9093B7C3E5B2B1B10D2DA310E8C7064DDB39F773555)可接受或拒绝该文件的修改；点击**Accept All****/Reject All**按钮，接受或拒绝所有文件的修改；在编辑器右键**Local History** > **Show History**，查看历史修改文件还原代码。
3. 点击问答区中**Run**，可以编译验证；开启**Auto Run**开关，可以开启自动编译验证。Auto Run更多描述可参考[Agent配置](ide-agent-use.md#section2075893021715)。

**示例**

在index页面中添加一个可以跳转至另外页面的按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/msNy-j-oTgO78GwkwY9gLg/zh-cn_image_0000002821742947.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=16F0AE338CC4EB772910A316EABAEB56CF2615A43976291704CA99792C39EC34 "单击放大")
