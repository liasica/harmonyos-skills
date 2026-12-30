---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide--code-generation
title: 代码生成
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 智能执行 > 代码生成
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:44+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:23294910cb43e3c280d9a8ed5dac778e69a32f95d83bbd831ad489da114667f3
---

CodeGenie具备自然语言代码生成能力，在**对话框内**输入代码需求描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/u8-DCbegScKdLtPZ-SGbfw/zh-cn_image_0000002821822941.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=653E345CAA24DF67F62BD5184447EF44F1650F80A905C5E286F047D72C2160B3)发送，将自动生成符合要求的代码段。

DevEco Studio 6.0.2 Beta1之前版本，生成的代码一键复制![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/M1Z7G_SgSeuYQZl_kLr13A/zh-cn_image_0000002793022988.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=9408E7BCF178590B04B8328B67B0DF4B461F083E3BC57ECE22E274EC2E67B3F3)或一键插入![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/MMg_f-GiQy6bYW-P8Z8xyg/zh-cn_image_0000002821742935.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=E08D671E23751B1DC1BAEFE1F7016BA266BF783891BB84D0AE7EE7A93E832F60)至编辑区当前光标位置。

在DevEco Studio 6.0.2 Beta1版本，生成的代码直接应用到代码文件中；在**Changed Files**中可查看被修改的文件，修改前后内容对比，逐项接受或拒绝；代码还原，以及支持在问答区编译验证功能。

从DevEco Studio 6.0.2 Release版本开始，使用HarmonyOS Act智能体时，生成的代码直接应用到代码文件中；在**Changed Files**中可查看被修改的文件，修改前后内容对比，逐项接受或拒绝；代码还原，以及支持在问答区编译验证。

**操作步骤**

1. 选择HarmonyOS Act智能体，在对话框输入功能描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/5Wx9NZNCQSWQ6NLQnjMOOg/zh-cn_image_0000002793022994.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD3613D479CDF89EA306887AB31199DEDDA6F20F7223B8235954E9CD4B93385C)发送，等待生成。
2. 在问答区域的**Changed Files**可以查看被修改的文件，点击文件对比修改前后差异；将鼠标悬浮在文件路径上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/-UKSO_bYTh6IjCOJFIpw3A/zh-cn_image_0000002792863022.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=39D31CCEE411DDC0FE3E27BA2B4D24CAC6068FFA61AF369C698DBF5F8FB851D5)可接受或拒绝该文件的修改；点击**Accept All****/Reject All**按钮，接受或拒绝所有文件的修改；在编辑器右键**Local History** > **Show History**，查看历史修改文件还原代码。
3. 点击问答区中**Run**，可以编译验证；开启**Auto Run**开关，可以开启自动编译验证。Auto Run更多描述可参考[Agent配置](ide-agent-use.md#section2075893021715)。

**示例**

在index页面中添加一个可以跳转至另外页面的按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/z9JFiqdYS4W4fOERBEZbZw/zh-cn_image_0000002821742947.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E9242DE94585E878CD1D34928215C6F5E777561645FA6832304185E6A56148E "单击放大")
