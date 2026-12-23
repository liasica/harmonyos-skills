---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-page-generation
title: 页面生成
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 页面生成
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:51+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:db884cb55ed00d0b3a6927d931a1d7a5a57592189cc14801762cd7ab4e637f6a
---

CodeGenie当前支持生成美食、旅游、购物、新闻和教育五大垂域的页面。通过自由输入、快捷模板、上传页面参考图片的方式生成应用/元服务可用的页面代码，生成结果支持实时预览，帮助开发者快速完成页面搭建。

从DevEco Studio 6.1.0 Beta1开始，生成页面后，预览时支持切换亮色和暗色模式。

从DevEco Studio 6.1.0 Beta2开始，页面生成时支持使用和切换模型。使用三方模型，预览时仅支持亮色模式；使用内置模型，预览时支持暗色和亮色模式切换；用户完成一轮会话，保存工程或清空会话后，可切换模型；支持查看历史生成信息，以及支持生成文件信息查看。

## 操作步骤

1. 点击页面右侧菜单栏CodeGenie图标完成登录后，可以通过如下三种方式进入页面生成窗口：
   * 在对话框输入"/"调出命令，选择**Generate UI Code**。从DevEco Studio 6.1.0 Beta2版本开始不支持。
   * 在对话框左下角下拉框选择**Generate UI Code****。**DevEco Studio 6.0.1 Beta1版本新增。
   * 在模块右键选择**New > Page** **>** **Generate Pages with AI**。DevEco Studio 6.0.2 Beta1版本新增。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/VKBiMrx2TueiVQZ2DjGSXA/zh-cn_image_0000002838711969.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=E813AC9499A953C1A49E011B4BDF842245EA698AE0A42B9FC6C484086B379F99 "单击放大")
2. 可以通过如下方式生成页面：
   * 在对话框输入页面主题要求，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/Q3V-n5Q6TP2yjtGycf-Crg/zh-cn_image_0000002838711967.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=65A6B0EFE567A3675ACA848761E28C088B673270361E6AD6D289F4898C99012A)图标，等待生成页面；
   * 勾选模板中的APP分类（APP Category）和功能模块（Feature Modules），点击**Generate Prompt**，根据提示信息生成页面；
   * 点击对话框中 **@Add Context** **> Add Image**，直接上传一张页面参考图片，等待生成页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/r8ejURV9TSyu4WW-ykjGfg/zh-cn_image_0000002810592034.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7EF19FFC80FA3C196DF63111DA20E8CA2233CAB3FB78801B12F11575991D52D "单击放大")
3. 对生成的页面进行预览，预览时支持切换亮色和暗色模式；点击历史对话中的**Back to Current Session**回退到之前的页面；点击**Generate** **UI files**查看生成的UI文件内容；新增和修改页面/页面中的关键信息，通过多轮对话完善页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/CdaFVQP3S4-01XrkM_utVA/zh-cn_image_0000002810592038.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C026C92E4FA6759E61B92781E2746905073CC64A6B805AC419E2FF28C41E926 "单击放大")
4. 点击**Save to Project**，在弹窗中设置页面名称及指定页面所保存的模块。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/XVR14u8-Q_qhT8iv6MlPlQ/zh-cn_image_0000002838711971.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=57594B850E8A1206092A8D210466F289EFE1B79ED6017D1D2AB3EB5CF2E99B96)
5. 点击**Next**将生成的代码文件及资源保存至工程中。弹窗中绿色文件为新增，蓝色文件表示该文件存在更改，点击**Finish**完成添加。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/kVxaMMU3Sa2k--4bFS7cbQ/zh-cn_image_0000002810592036.png?HW-CC-KV=V1&HW-CC-Date=20261223T001550Z&HW-CC-Expire=31536000000&HW-CC-Sign=322177D2867C136016D757869673FEA5355CACFE6C4D91357B003E0630217DEC)
