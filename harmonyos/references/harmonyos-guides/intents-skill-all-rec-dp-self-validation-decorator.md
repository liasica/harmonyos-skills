---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-skill-all-rec-dp-self-validation-decorator
title: 装饰器接入方式自测试方案
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 技能调用方案 > 开发者测试 > 装饰器接入方式自测试方案
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:00+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:eb5b9453dc4264ee8e0b6fb0007ecf9b8765c70b8e91e75847cff2b0db328fa8
---

从6.0.0(20)开始，Intents Kit向开发者提供意图调用调试能力。开发者完成代码开发之后，功能正式上架应用市场前，可以在HarmonyOS 5及以上的设备上面进行自验证，调试分为两个步骤：环境准备和联调验证。

## 环境准备

1. 进入意图注册配置入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择“管理中心 > 生态服务 > 智慧服务 > 小艺开放平台”，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/QjRnx30KQ1SewFuI3ic8pQ/zh-cn_image_0000002801308534.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF82AC8F0136597C6BB8B05682F801CC5FFA18CFB5C0FC287D6F91CBD20D4EC6)
   2. 点击“立即体验”按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/dopPS2l9SZamKV4VYPqSFw/zh-cn_image_0000002801148592.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF33D8D38347EDD93A376FDB454A1E83345281BEB2B36714D350C2A6E89BBC6C)
   3. 在资源库中点击“意图框架”页签，即可到达意图注册配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/qmyE6Z4PTDC6cTFMo2Pa-g/zh-cn_image_0000002829708447.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=B30391632B337A39DDE3EB6B9C77C8D21F20C8B849661910870C4611F163CAA8)
2. 点击“注册意图”，新增意图集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/TLSCf6t8SYCPZ7A3nFpOVg/zh-cn_image_0000002829748391.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EBC56A2CA1D4D19D57E9ECFCDE209845DBCC48754FC16936E0C460E0A041826)

   1. 填写意图注册信息，点击“创建”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/lJR-otIlRiqmWlRWZWGXRA/zh-cn_image_0000002801308536.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=A68DC0B64E8DB792EDF1C0BD09F0EA3B03C433480087EEC4EBE808FD487A6320)

      | 名称 | 描述 |
      | --- | --- |
      | 意图注册协议类型 | 选择意图标准协议。 |
      | 意图集（插件）名称 | 需唯一标识。 |
      | 分类 | 开发者根据自定义意图选择对应垂域。 |
   2. 编辑意图集基本信息并保存。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/Pg-8WcVNT1SStwpPfc4Lpw/zh-cn_image_0000002801148594.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=54FF61F05BC73AA525C75E35345E6F32BC92A005782F5701043F95B455293E61)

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

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/gVD2WJrJRqG3mXtZA2jCeg/zh-cn_image_0000002829708449.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC3CE9906DB7551AA3077993EC458D1D65B74F2B9A74AC6DCFDEC010D54CE125)
   2. 选择自定义意图并填入意图信息（根据接入方案进行填入），填写完成后点击“确定”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/J8XQAtvVTfOQQPHmGsTJ7g/zh-cn_image_0000002829748393.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=61B2B55E776C3FF3F46CD4F70232300CC2C66006AEE95FDE260452ECB0F8E941)
   3. 展开已创建的意图，新增自定义意图输入参数和自定义意图输出参数，新增完毕后点击“保存”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/qDsiA_1fRsKvNmFV9SVkvw/zh-cn_image_0000002801308538.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA8ED2DF77C87F4254F9F7C92EA3130CC89BED585A34731F3AB58C25C46BA596)
4. （可选）新增/批量导入意图使用样本，用于提升模型对意图识别的准确率。

   ```screen
   ![decorator-test-11](figures/decorator-test-11.png)
   ```
5. 添加账号至真机测试用户组。

   1. 切换至测试页签，点击“编辑用户组”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/gqNPaTOZQ32Qg1fFbE0Qdw/zh-cn_image_0000002801148596.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=05BD5358F7649AA5700A730F6E99E5C3E2DC32EEAFA8D9D7B4C63A48DDC73657)
   2. 点击“新增用户组”，填写用户组名称，填写完成后点击“确定”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/MIZ1icv9TIiWKmC3rzWZ3g/zh-cn_image_0000002829708451.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=70F30CD3C3A0ED506BF38C4EA868F9345FB2F7227F6795FF3181BB58F82384E4)
   3. 选择已新增好的用户组，点击“管理用户”进入。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/TVSYVVJoTrSmXx1xgiMslg/zh-cn_image_0000002829748395.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFB07DFDFB8FA94ACA15003E6E17C17C85BBD233D295B5D88B8E39A1C1733E8B)
   4. 点击“邀请用户”，填写测试用户的账号信息，账号类型支持选址邮箱或手机号码，填入后点击“确定”（测试用户须为该项目团队下的成员）。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/7F_Wyc0lTteclseugGyLoA/zh-cn_image_0000002801308540.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=92DE5FC19DADD5B658D383C359156CF5C9FAED50174D9BF0285E10BB3717C010)
   5. 返回测试页签，选择所创建的真机测试用户组进行保存，点击开始测试准备，开发者即可通过HarmonyOS 6.0.0(20)版本及以上的设备在小艺进行端到端测试。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/cLWOjyZMR5KTOLu5QSeVAA/zh-cn_image_0000002801148598.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CB06EF894DB2B3476F4C95D07A5E482FD3E192C2029D58FAD37E12250F6E3F3)

## 联调验证

1. 开发者需确认调试设备系统版本为HarmonyOS 6.0.0(20)及以上。
2. 在调试设备上登录已添加真机测试用户组的华为账号。
3. 检查小艺App是否为应用市场最新版本（需升级至最新版）。
4. 长按电源键/语音唤起小艺，输入测试语料，验证是否能正常打开应用内页面并传递参数。
