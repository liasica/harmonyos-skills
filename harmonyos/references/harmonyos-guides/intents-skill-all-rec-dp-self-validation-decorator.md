---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-skill-all-rec-dp-self-validation-decorator
title: 装饰器接入方式自测试方案
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 技能调用方案 > 开发者测试 > 装饰器接入方式自测试方案
category: harmonyos-guides
scraped_at: 2026-12-19T07:29:00+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:d5feb5041e43e68b6b2c5ceb7ae0ae447683edced1cd11500647221e8da0b9f6
---

从6.0.0(20)开始，Intents Kit向开发者提供意图调用调试能力。开发者完成代码开发之后，功能正式上架应用市场前，可以在HarmonyOS 5及以上的设备上面进行自验证，调试分为两个步骤：环境准备和联调验证。

## 环境准备

1. 进入意图注册配置入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择“管理中心 > 生态服务 > 智慧服务 > 小艺开放平台”，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/p4piw-oLQwiuWfOc0yUlxw/zh-cn_image_0000002810525326.png?HW-CC-KV=V1&HW-CC-Date=20261218T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=C90DF3A7342C2068308820B9C9605A0A8EA608528739831BD9F4AE6BBD132565)
   2. 点击“立即体验”按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/ynFUZvTVSjG2MfkP8sY66A/zh-cn_image_0000002838485259.png?HW-CC-KV=V1&HW-CC-Date=20261218T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EAFB892CFACDB5F019BA1E8FDE1E4BE622D53369434B21C9813557E899B52F8)
   3. 在资源库中点击“意图框架”页签，即可到达意图注册配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/u-0j4Gp8SA-cPGAvUyBmyw/zh-cn_image_0000002810365332.png?HW-CC-KV=V1&HW-CC-Date=20261218T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A534BC8A746863709DEEB0FAD83343ACDAF58DE27F2175769B233DCE70D56FB)
2. 点击“注册意图”，新增意图集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/1Y8i0ea2TW-wkD1zRvvLHg/zh-cn_image_0000002838525231.png?HW-CC-KV=V1&HW-CC-Date=20261218T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=34C58258E0D793353A656CFC2134D6235876F0A4CD6F0221401F2E7DF6465D01)

   1. 填写意图注册信息，点击“创建”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/eI3jzOWLSHeDmiWB_MBlXw/zh-cn_image_0000002810525328.png?HW-CC-KV=V1&HW-CC-Date=20261218T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=527ACC0CAC7F9FE893FB0F6FC14D5310686CEDF8414BCD492355DCBF6F04D2E3)

      | 名称 | 描述 |
      | --- | --- |
      | 意图注册协议类型 | 选择意图标准协议。 |
      | 意图集（插件）名称 | 需唯一标识。 |
      | 分类 | 开发者根据自定义意图选择对应垂域。 |
   2. 编辑意图集基本信息并保存。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/AP2gzMGSRbicQsLpq0e0Ig/zh-cn_image_0000002838485261.png?HW-CC-KV=V1&HW-CC-Date=20261218T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=53EFA9CC8452F6F8399AAE03353AF21BF521982B08589272DA14DA8881DA0043)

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

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/_aGRGEHXTfu-9jAX_kTIiw/zh-cn_image_0000002810365334.png?HW-CC-KV=V1&HW-CC-Date=20261218T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=21DF1504A7A319A4F513737C387B5F55091010BEFB845C2AC0CEC83A7127AC74)
   2. 选择自定义意图并填入意图信息（根据接入方案进行填入），填写完成后点击“确定”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/Mf8KN1FvQKiZ7pZmCvj2Ig/zh-cn_image_0000002838525233.png?HW-CC-KV=V1&HW-CC-Date=20261218T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=A331B1ED40090269312D3F8F7737B80839A4838489FDC7C13E94B875F78E505A)
   3. 展开已创建的意图，新增自定义意图输入参数和自定义意图输出参数，新增完毕后点击“保存”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/rVHxMmn4TkGyZtF6N-CFoA/zh-cn_image_0000002810525330.png?HW-CC-KV=V1&HW-CC-Date=20261218T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0176C44B1645F64BFDB5EE3292D83272AD3405CAAD8512DD956028005EC6A57)
4. （可选）新增/批量导入意图使用样本，用于提升模型对意图识别的准确率。

   ```screen
   ![decorator-test-11](figures/decorator-test-11.png)
   ```
5. 添加账号至真机测试用户组。

   1. 切换至测试页签，点击“编辑用户组”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/bDy7ztlJRASFCXL1RVWSIg/zh-cn_image_0000002838485263.png?HW-CC-KV=V1&HW-CC-Date=20261218T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=C352C284DD7FFF363E5473461920077B94619A56F4EA8CA418C1FAE58474201B)
   2. 点击“新增用户组”，填写用户组名称，填写完成后点击“确定”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/evB7VXX2REaw0bc9BXYQVA/zh-cn_image_0000002810365336.png?HW-CC-KV=V1&HW-CC-Date=20261218T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DB696711ACD65AA84025429E877DED9284E111E8A42A76B36597FCF8E3213F6)
   3. 选择已新增好的用户组，点击“管理用户”进入。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/nDr3yVgdTOe_8-cs-7zDuQ/zh-cn_image_0000002838525235.png?HW-CC-KV=V1&HW-CC-Date=20261218T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FB88A5505014C00CA0FE616106280FB1669E2AFBC9176BC27E893E9125CCD07)
   4. 点击“邀请用户”，填写测试用户的账号信息，账号类型支持选址邮箱或手机号码，填入后点击“确定”（测试用户须为该项目团队下的成员）。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/iu-tSAO8TUO62-DBP8rzUw/zh-cn_image_0000002810525332.png?HW-CC-KV=V1&HW-CC-Date=20261218T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=83F0B092EEAEAD12A0E0BAB35F89B3FE2A328A8538EA59F5173C0EC7589B734C)
   5. 返回测试页签，选择所创建的真机测试用户组进行保存，点击开始测试准备，开发者即可通过HarmonyOS 6.0.0(20)版本及以上的设备在小艺进行端到端测试。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/wIzQNWa5T2CasOd8WvUfzg/zh-cn_image_0000002838485265.png?HW-CC-KV=V1&HW-CC-Date=20261218T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AA9A52F3522DDB2880DF715CB39AE12C9AF771DD21B157BB6FB2534E2C1C19F)

## 联调验证

1. 开发者需确认调试设备系统版本为HarmonyOS 6.0.0(20)及以上。
2. 在调试设备上登录已添加真机测试用户组的华为账号。
3. 检查小艺App是否为应用市场最新版本（需升级至最新版）。
4. 长按电源键/语音唤起小艺，输入测试语料，验证是否能正常打开应用内页面并传递参数。
