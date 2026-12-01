---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-page-generation
title: 页面生成
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 页面生成
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:27+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:ef568f54143f6c1b9398d282848fb150727351ba9dd91ebff58e4f343e8e25fd
---

CodeGenie当前支持生成美食、旅游、购物、新闻和教育五大垂域的页面。通过自由输入、快捷模板、上传页面参考图片的方式生成应用/元服务可用的页面代码，生成结果支持实时预览，帮助开发者快速完成页面搭建。

从DevEco Studio 6.1.0 Beta1开始，生成页面后，预览时支持切换亮色和暗色模式。

从DevEco Studio 6.1.0 Beta2开始，页面生成时支持使用和切换模型。使用三方模型，预览时仅支持亮色模式；使用内置模型，预览时支持暗色和亮色模式切换；用户完成一轮会话，保存工程或清空会话后，可切换模型；支持查看历史生成信息，以及支持生成文件信息查看。

## 操作步骤

1. 点击页面右侧菜单栏CodeGenie图标完成登录后，可以通过如下三种方式进入页面生成窗口：
   * 在对话框输入"/"调出命令，选择**Generate UI Code**。从DevEco Studio 6.1.0 Beta2版本开始不支持。
   * 在对话框左下角下拉框选择**Generate UI Code****。**DevEco Studio 6.0.1 Beta1版本新增。
   * 在模块右键选择**New > Page** **>** **Generate Pages with AI**。DevEco Studio 6.0.2 Beta1版本新增。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/9-WLhCLtQvKQXU_DlM5fJA/zh-cn_image_0000002821743921.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=F07D828DD07A8B6830227AB21DB4532C9B82E44079A6BE58BA2BA86B32D6020F "点击放大")
2. 可以通过如下方式生成页面：
   * 在对话框输入页面主题要求，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/DmVcWO4oQR23hg7LdGF6vQ/zh-cn_image_0000002793023980.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5EE7308B332157751F6930BA87011D275A7E83D406D70053E08DC37C31714C5)图标，等待生成页面；
   * 勾选模板中的APP分类（APP Category）和功能模块（Feature Modules），点击**Generate Prompt**，根据提示信息生成页面；
   * 点击对话框中 **@Add Context** **> Add Image**，直接上传一张页面参考图片，等待生成页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/loEHpphHQWaFuMMG1xqdzQ/zh-cn_image_0000002821823925.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=6063FB96DFED548DF00D959F9375A5F2154CA2588C619D6A7437BA4A50EF8086 "点击放大")
3. 对生成的页面进行预览，预览时支持切换亮色和暗色模式；点击历史对话中的**Back to Current Session**回退到之前的页面；点击**Generate** **UI files**查看生成的UI文件内容；新增和修改页面/页面中的关键信息，通过多轮对话完善页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/cJ7ENZf_QCyHiaS07vWAzQ/zh-cn_image_0000002793023978.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=56ABA6F95A42CA0FED7E9B56A627510D61C58E3132E84CE389D97AABBF48EEA7 "点击放大")
4. 点击**Save to Project**，在弹窗中设置页面名称及指定页面所保存的模块。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/bUONegi5SjucTKfBuHmCbA/zh-cn_image_0000002792864018.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB3E03B26E7136409A806E22FF4222041C648DF37EBAAB91088AF167A16C3C26)
5. 点击**Next**将生成的代码文件及资源保存至工程中。弹窗中绿色文件为新增，蓝色文件表示该文件存在更改，点击**Finish**完成添加。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/DpT8KjpLS8aIf65lM2iJgQ/zh-cn_image_0000002821743923.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=20E8CA364C81DA4831D4C9E1DE6A224C3DC012A2B6FE56F393E40E9C8F92F4BC)
