---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-prompts
title: 自定义提示词库（Prompts）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 自定义提示词库（Prompts）配置
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:51+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:4f542cb5da7c7f337afcd5c86dbccabfdf351487ae37a37107c48441f5411b0c
---

## 功能介绍

从DevEco Studio 6.1.0 Beta2开始，CodeGenie支持添加和管理提示词库。如果经常针对不同的文件或代码使用某个提示词向AI提问，可以将提示词添加到常用提示词库中，在需要时通过菜单栏快速触发，从而提高开发效率。

## 操作步骤

1. 点击页面右侧菜单栏CodeGenie图标完成登录后，可以通过如下两种方式打开Prompts配置界面：
   * 点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/OQyjKay7QWmBTbwbzy_ASw/zh-cn_image_0000002810591186.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=97F316A627E96917DB2CECA9AD042C3EB49E6FC6ABD541A0E6F0BE1B5BE9B2E2)按钮，选择**Prompts**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/84mrONEVRi2REXiWWCFi7g/zh-cn_image_0000002838591103.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD48D8D465C76E381A4AB8DB4D3265622EA8CA7D6678510C8B139D45FD66891E)
   * 在代码编辑区右键唤醒菜单栏，点击**CodeGenie > Add New Prompts**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/KyS33WgdRTGfhv82vnRiTw/zh-cn_image_0000002838711115.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5564C0704F8C34188F7D36E86135B88A45253453BF7E43E61C9D7B52107AB71)
2. 点击**Add Now**进入Prompts配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/WNyPzcI-QF6VDfu1KiX_xA/zh-cn_image_0000002838711113.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=0336C607752A3F602A50D71D25FA76B5388FA7DD9F5C572499C293EF30E4C54A)
3. 填写提示词名称、提示词内容等，点击**Save**进行保存。
   * **Title**：提示词名称，长度不超过20个字符。
   * **Prompt**：提示词的具体内容，长度不超过5000个字符。
   * **Auto-reference selected code for context**：是否自动引用所选代码作为上下文，勾选该选项后，会将选中代码和提示词一并发送给CodeGenie。
   * **Auto send prompts to AI**：是否自动发送给CodeGenie，不勾选该选项时需手动点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/QApyoZFgTwWADlwxiO5LPg/zh-cn_image_0000002838591099.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=F66AFA4D2419B19EC64AEBDF51BA4CD1414876D3D94B07E952414091CB904D40)发送。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/95C6waFoQAWF8SC3swe1Ag/zh-cn_image_0000002810431186.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4FC19E8DCF55DE0C40025C0F75F3CE1E7E5C52D77A61A436D973428C3BEDE01)

   将鼠标悬浮在自定义Prompts上，可出现编辑和删除按钮，方便开发者编辑或删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/3PJ5_pxkS9i3bhRsPJoIsg/zh-cn_image_0000002810431188.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=09356A64DDFFFD4504BF100E9AD65B914AB1CE10D9DB4A7416202596433E0C54)
4. 选中代码片或在编辑区空白位置右键，点击CodeGenie下的提示词（如安全检查），发送提示词后等待AI解析回复。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/8Z9TnpCtR_eeHmRnLQlQmg/zh-cn_image_0000002810591184.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EE8E6932B5A812458B5391AF145E8647142AAAE057E598D362C01AD6DB0648D)
