---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-skill-all-rec-dp-self-validation-decorator
title: 装饰器接入方式自测试方案
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 技能调用方案 > 开发者测试 > 装饰器接入方式自测试方案
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:17+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:4f394cd8757b96cdfafa186a148215e13c3349b01de4d3bcab94ecf4b878f64c
---

从6.0.0(20)开始，Intents Kit向开发者提供意图调用调试能力。开发者完成代码开发之后，功能正式上架应用市场前，可以在HarmonyOS 5及以上的设备上面进行自验证，调试分为两个步骤：环境准备和联调验证。

## 环境准备

1. 进入意图注册配置入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择“管理中心 > 生态服务 > 智慧服务 > 小艺开放平台”，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/mjhAMHzzSr27LyMrVoJHWQ/zh-cn_image_0000002843859201.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=29376DAC53571A5FDA938DFFF208E8A9E29E38CD6DF5A18D64E06F060F88966B)
   2. 点击“立即体验”按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/kXMcoieVSn6DKGMT1Na8VQ/zh-cn_image_0000002843779221.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=2613916C0A5BA4B4A272D61C21958BDAA4D561ACAC972DD7B21E67BD75DEC213)
   3. 在资源库中点击“意图框架”页签，即可到达意图注册配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/BCYWSZMHQ564YizNlCvU2A/zh-cn_image_0000002815739430.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=6688EEE95C2C77EDC5C913F66FB08783B9866801313C108E06FEE59FEBCE1293)
2. 点击“注册意图”，新增意图集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/yjDTDFqrQCWZ5pJqK5ckIg/zh-cn_image_0000002815579460.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=B58F358A9A04CD826DE3375AE1AFA64A7C93729EE7841DC7B7D683E8C4405EDE)

   1. 填写意图注册信息，点击“创建”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/mGZr6B6oQdahCNyQasQ2CQ/zh-cn_image_0000002843859203.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=331B8145E44DFD65B474893AC344344AF87F2BE8FE64357049E6D41D5DE9ABE1)

      | 名称 | 描述 |
      | --- | --- |
      | 意图注册协议类型 | 选择意图标准协议。 |
      | 意图集（插件）名称 | 需唯一标识。 |
      | 分类 | 开发者根据自定义意图选择对应垂域。 |
   2. 编辑意图集基本信息并保存。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/NtHRpmD1S26SQHDJ-B3yiw/zh-cn_image_0000002843779223.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AC08EF52A98E5B48F1E2B43D2C0E6250AFD1CE0625971E1626A80947194A3E9)

      | 名称 | 描述 |
      | --- | --- |
      | 意图注册名称 | 填写应用名称。 |
      | APP名称 | 填写应用名称。 |
      | 关联APP | 选择需要进行测试的应用。 |
      | 支持的设备类型 | 选择手机、平板、PC。 |
      | 版本号 | 开发者自定义，仅支持正整数。 |
      | 版本描述 | 开发者自定义，该内容不对外展示。 |
      | 图标 | 尺寸：72px\*72px（1:1）  格式：png、jpg、jpeg  样式要求：方角、不透明背景 |
3. 添加意图。

   1. 切换至意图页签，点击“添加”，进行添加意图。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/NmqgKZpxQxiTnfk7J52qWg/zh-cn_image_0000002815739432.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=A26FF006198D11C22A4734AFF8A1165E00B438A9C7750B911929F27D015A4539)
   2. 选择自定义意图并填入意图信息（根据接入方案进行填入），填写完成后点击“确定”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/68HnaIQ1The5zZr1whX47Q/zh-cn_image_0000002815579462.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=32B4258114FA7D91A676315A0625AC1B2E6B530DC3F3855068B7E4D5FC9BB5A7)
   3. 展开已创建的意图，新增自定义意图输入参数和自定义意图输出参数，新增完毕后点击“保存”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/dbekkf00Q7eSsqTP2MkboA/zh-cn_image_0000002843859205.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=A51BCB21669D7E56840EF14B816190E0F75440C8534E9DD0724460831ED91E97)
4. （可选）新增/批量导入意图使用样本，用于提升模型对意图识别的准确率。

   ```screen
   ![decorator-test-11](figures/decorator-test-11.png)
   ```
5. 添加账号至真机测试用户组。

   1. 切换至测试页签，点击“编辑用户组”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/WZ4nZ_-HS-aQXf782DgrIg/zh-cn_image_0000002843779225.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BEC3E183AA763057595C562BB6D7FABA564B4929B59D048E3EF9903AD540A43)
   2. 点击“新增用户组”，填写用户组名称，填写完成后点击“确定”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/iZLBusMZQzGxyS2Aq4HapQ/zh-cn_image_0000002815739434.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=8014FE699CDE1DF2210DCF6A90DAF3AAE92D7B225BDD013067869687916BB6D7)
   3. 选择已新增好的用户组，点击“管理用户”进入。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/NZzFl2UTSHC3o5AfgV2ckA/zh-cn_image_0000002815579464.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=02D06242F060B31DE73037206CE86A5BEC8B33E57D0BE819D29B0554C5FECE58)
   4. 点击“邀请用户”，填写测试用户的账号信息，账号类型支持选址邮箱或手机号码，填入后点击“确定”（测试用户须为该项目团队下的成员）。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/Wd_MLLqDQiG56mVU5GlGKw/zh-cn_image_0000002843859207.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CCFF702FB44EE5E13D725B1A689523C7BD178F2185A492ACE7A01B379F57CF0)
   5. 返回测试页签，选择所创建的真机测试用户组进行保存，点击开始测试准备，开发者即可通过HarmonyOS 6.0.0(20)版本及以上的设备在小艺进行端到端测试。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/N2vBW3NlSnStNURaxU7g4A/zh-cn_image_0000002843779227.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=E835674003CED71D6016D932D4C15859FCBA9048A002BB24764FDF7B092DE2D4)

## 联调验证

1. 开发者需确认调试设备系统版本为HarmonyOS 6.0.0(20)及以上。
2. 在调试设备上登录已添加真机测试用户组的华为账号。
3. 检查小艺App是否为应用市场最新版本（需升级至最新版）。
4. 长按电源键/语音唤起小艺，输入测试语料，验证是否能正常打开应用内页面并传递参数。
