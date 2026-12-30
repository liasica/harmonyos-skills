---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-prompts
title: 自定义提示词库（Prompts）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 自定义提示词库（Prompts）配置
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:45+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:5049d89fb8434ecc718141b2f5956d3ffee3a8583822c089aaafe69320c64862
---

## 功能介绍

从DevEco Studio 6.1.0 Beta2开始，CodeGenie支持添加和管理提示词库。如果经常针对不同的文件或代码使用某个提示词向AI提问，可以将提示词添加到常用提示词库中，在需要时通过菜单栏快速触发，从而提高开发效率。

## 操作步骤

1. 点击页面右侧菜单栏CodeGenie图标完成登录后，可以通过如下两种方式打开Prompts配置界面：
   * 点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/S-W5Rv9RRS6U03twujSaEg/zh-cn_image_0000002821743207.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=768ED8C67A521CACB2D29F24A0CE2EEC0531D8410286C8533206C88885B17D59)按钮，选择**Prompts**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/ffA0ERixSJW243kUwzIi7w/zh-cn_image_0000002792863292.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=918BAE237AF9FD90D4DB3A233C3C75CC7B31552038F9C711BEABAA04B1A44C7C)
   * 在代码编辑区右键唤醒菜单栏，点击**CodeGenie > Add New Prompts**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/kQnBW9k3RVy7Wg9kNtLdww/zh-cn_image_0000002821823207.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=06759536CE8DC3E8959EE3E375C6B04F19CE31DE0BD4C659352943F7C9F69179)
2. 点击**Add Now**进入Prompts配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/_hX6YlTuTJS25-eU-7dw2Q/zh-cn_image_0000002793023262.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=A20A70675AFA94A07E01B24EA4BB47BBCB034BAD28108B5FC74E293E551ABB72)
3. 填写提示词名称、提示词内容等，点击**Save**进行保存。
   * **Title**：提示词名称，长度不超过20个字符。
   * **Prompt**：提示词的具体内容，长度不超过5000个字符。
   * **Auto-reference selected code for context**：是否自动引用所选代码作为上下文，勾选该选项后，会将选中代码和提示词一并发送给CodeGenie。
   * **Auto send prompts to AI**：是否自动发送给CodeGenie，不勾选该选项时需手动点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/ptEC9R7pQWu7iILutgI2TA/zh-cn_image_0000002821743203.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=8987BBFDCBF60DA6CA905F281F5482D3A1DB5221539742C08FC71158B839F4EA)发送。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/DA2JSd7vQD64HKDcI0NTBw/zh-cn_image_0000002821743201.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAFCF6E0952DC33F4F9CB833BF35EA7BAF7D37364A321090342954D7E32336E0)

   将鼠标悬浮在自定义Prompts上，可出现编辑和删除按钮，方便开发者编辑或删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/25NIKnR_SQe_UqtdMNxvRA/zh-cn_image_0000002792863294.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=D01C75456A89ED50463DD83B38397E5E9EBD498F12F19DE4F62F12FF1A5CC702)
4. 选中代码片或在编辑区空白位置右键，点击CodeGenie下的提示词（如安全检查），发送提示词后等待AI解析回复。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/JjVaS9wnTGWcAyNbc2UJ7A/zh-cn_image_0000002821743199.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=07A8ACE20B574D36985BADFF171C5672E97536F661CCA64A0A93F69DE6F73855)
