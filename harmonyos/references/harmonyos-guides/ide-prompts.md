---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-prompts
title: 自定义提示词库（Prompts）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 自定义提示词库（Prompts）配置
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:56+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:981c5f9b0d8092dd7438e2638e58b42a1e481e54648feb0d98cab6ffe8bcf22b
---

## 功能介绍

从DevEco Studio 6.1.0 Beta2开始，CodeGenie支持添加和管理提示词库。如果经常针对不同的文件或代码使用某个提示词向AI提问，可以将提示词添加到常用提示词库中，在需要时通过菜单栏快速触发，从而提高开发效率。

## 操作步骤

1. 点击页面右侧菜单栏CodeGenie图标完成登录后，可以通过如下两种方式打开Prompts配置界面：
   * 点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/IraIeLqYQ2aVpZj4vilThg/zh-cn_image_0000002821743207.png?HW-CC-KV=V1&HW-CC-Date=20261215T145856Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC2F10589A7959109C6A49A2AE47A4E4922DBD352100E883DA4D9EFD3AD5F520)按钮，选择**Prompts**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/cRc5OIjISo6DfYQPBgWB1A/zh-cn_image_0000002792863292.png?HW-CC-KV=V1&HW-CC-Date=20261215T145856Z&HW-CC-Expire=31536000000&HW-CC-Sign=5929BC8A665DBDB85AC3C709F84B5C3551B652D49BAA31C57A176019E8644C79)
   * 在代码编辑区右键唤醒菜单栏，点击**CodeGenie > Add New Prompts**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/eXfzu6i9Qqa7ESH44NtVzA/zh-cn_image_0000002821823207.png?HW-CC-KV=V1&HW-CC-Date=20261215T145856Z&HW-CC-Expire=31536000000&HW-CC-Sign=7660F418E4616EEB59F75DF9E152E674DD0F0FAA2865F6175882E0D2B47D542E)
2. 点击**Add Now**进入Prompts配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/wVVd5gxHSZGakdTVqnrCig/zh-cn_image_0000002793023262.png?HW-CC-KV=V1&HW-CC-Date=20261215T145856Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF563100C121349C5C1ADC7C9DDA9A8AA5B1A56578F8B90DC9B93B457EFCF77E)
3. 填写提示词名称、提示词内容等，点击**Save**进行保存。
   * **Title**：提示词名称，长度不超过20个字符。
   * **Prompt**：提示词的具体内容，长度不超过5000个字符。
   * **Auto-reference selected code for context**：是否自动引用所选代码作为上下文，勾选该选项后，会将选中代码和提示词一并发送给CodeGenie。
   * **Auto send prompts to AI**：是否自动发送给CodeGenie，不勾选该选项时需手动点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/_c6wBgLOTxWgo6jHNY5J_g/zh-cn_image_0000002821743203.png?HW-CC-KV=V1&HW-CC-Date=20261215T145856Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F8965D99C7C58047BA27D00B6DED49D899C65AE0CD60C93A5C110BAE180284A)发送。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/soqk0efKQ0KQ4Yc3q_Db3A/zh-cn_image_0000002821743201.png?HW-CC-KV=V1&HW-CC-Date=20261215T145856Z&HW-CC-Expire=31536000000&HW-CC-Sign=F60E5364F552AC65071BC6A9690CDE112E421B6A34E9CDE5C307DF778C09DE5B)

   将鼠标悬浮在自定义Prompts上，可出现编辑和删除按钮，方便开发者编辑或删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/SFy2isO_SOeaQB-k9kEc4w/zh-cn_image_0000002792863294.png?HW-CC-KV=V1&HW-CC-Date=20261215T145856Z&HW-CC-Expire=31536000000&HW-CC-Sign=97898ED5E438911FAFE6C982B8BDD5C05C044CF6C0A2B6E68958AD7E3AB79EB4)
4. 选中代码片或在编辑区空白位置右键，点击CodeGenie下的提示词（如安全检查），发送提示词后等待AI解析回复。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/dRqFxcYCSq2Sj0uvu00rHA/zh-cn_image_0000002821743199.png?HW-CC-KV=V1&HW-CC-Date=20261215T145856Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA3AD7B1D1B50C3C32F04AC8662E98CC2F15CF30B9DC1AEB10473ABB8D814EBA)
