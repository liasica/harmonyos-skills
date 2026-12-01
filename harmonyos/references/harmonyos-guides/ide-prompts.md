---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-prompts
title: 自定义提示词库（Prompts）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 自定义提示词库（Prompts）配置
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:28+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:1e9adee9655675700bf9180aec1a47b32588ff298c1e10fb32ec3ea6f0b2ed47
---

## 功能介绍

从DevEco Studio 6.1.0 Beta2开始，CodeGenie支持添加和管理提示词库。如果经常针对不同的文件或代码使用某个提示词向AI提问，可以将提示词添加到常用提示词库中，在需要时通过菜单栏快速触发，从而提高开发效率。

## 操作步骤

1. 点击页面右侧菜单栏CodeGenie图标完成登录后，可以通过如下两种方式打开Prompts配置界面：
   * 点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/SA7cUx93QqG-1to1qlXmnQ/zh-cn_image_0000002821743207.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=253D36299CC513D3F9C375BADAE726A6CDE89A8A4D37CE32D808CDD8A9A84E46)按钮，选择**Prompts**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/Ej-B5LRWQfGJoR5-ru8I6Q/zh-cn_image_0000002792863292.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=B68FADB34703590BBC8CA2AD7FDF0309876F4F6D772967F8F38232B86143B61D)
   * 在代码编辑区右键唤醒菜单栏，点击**CodeGenie > Add New Prompts**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/vfidDmR4RRmBXrrT4GdA7g/zh-cn_image_0000002821823207.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=779EBB91FB5FBD06D3F597CFBB393B9ADD0FA1D3CC5F8AE07475C2EA3D901EA1)
2. 点击**Add Now**进入Prompts配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/6nvH_4BBRuSKPO3Jzh8sLQ/zh-cn_image_0000002793023262.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC9242B3231EED3EAE30C5E9E1F01328CCF95D4FF0D272B182587F0B5BCE1E4F)
3. 填写提示词名称、提示词内容等，点击**Save**进行保存。
   * **Title**：提示词名称，长度不超过20个字符。
   * **Prompt**：提示词的具体内容，长度不超过5000个字符。
   * **Auto-reference selected code for context**：是否自动引用所选代码作为上下文，勾选该选项后，会将选中代码和提示词一并发送给CodeGenie。
   * **Auto send prompts to AI**：是否自动发送给CodeGenie，不勾选该选项时需手动点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/wGHerGkOS3KcQfXK-vsvgw/zh-cn_image_0000002821743203.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=39154428EF43FC8481FEB565EA75E89B952BC71A89C4DB577B4AC0D39BD46CB9)发送。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/QphUzHfHSAKT5gYsf1UY9g/zh-cn_image_0000002821743201.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5E5B716D083DF35FE9F653C474EA2468FCE6E414CA3BFF29A5A9FC969421C9C)

   将鼠标悬浮在自定义Prompts上，可出现编辑和删除按钮，方便开发者编辑或删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/5fqsldSDSDmRFYkhjg2H9w/zh-cn_image_0000002792863294.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A70E41183ADB40E28DDF3D654FEEC3733C166795D9741BF6BCB4C401E49A141)
4. 选中代码片或在编辑区空白位置右键，点击CodeGenie下的提示词（如安全检查），发送提示词后等待AI解析回复。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/-68gEmFKRv-TUd8-EW1DWg/zh-cn_image_0000002821743199.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5EB77F446751B23DE461E3C7AC3ADF75DAB27D450657F0D715A8C6EEAC22AA0)
