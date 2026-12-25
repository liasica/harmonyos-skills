---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-skill-all-rec-dp-self-validation-decorator
title: 装饰器接入方式自测试方案
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 技能调用方案 > 开发者测试 > 装饰器接入方式自测试方案
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:50+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:6bf2ba54ccc32c7af95fe2a271f551917344ae34612713b371b6f36d9f247244
---

从6.0.0(20)开始，Intents Kit向开发者提供意图调用调试能力。开发者完成代码开发之后，功能正式上架应用市场前，可以在HarmonyOS 5及以上的设备上面进行自验证，调试分为两个步骤：环境准备和联调验证。

## 环境准备

1. 进入意图注册配置入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择“管理中心 > 生态服务 > 智慧服务 > 小艺开放平台”，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/_O1GZ9pKR4aNAWAaLirRhA/zh-cn_image_0000002812746482.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=4143BF0D9DC86009CD2F788E6A7FFAB8D588EB4DAEEAF171C22F468DFC30DFD9)
   2. 点击“立即体验”按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/yb5FvzEITSamadYxky01Cw/zh-cn_image_0000002840746323.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D99B8DAE4167AAC5A4972B0B9E7F46E40A2B6A45FAA29E091F8522758E59023)
   3. 在资源库中点击“意图框架”页签，即可到达意图注册配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/c3Si6xTURAukZpe3Zy0f1g/zh-cn_image_0000002840626333.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=62C120E0E1A1236C278969DEC0CFB75E23C8C6898A85B394FBF706E85167498A)
2. 点击“注册意图”，新增意图集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/imsCAqVzQOehwKVoTZ-JuQ/zh-cn_image_0000002812586478.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=5256D9D25C6FC677E25109E63A262CF4D969C2D120787273D4804CBD94BD822B)

   1. 填写意图注册信息，点击“创建”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/eQcDjSf1Q7-6-CvkaHOaDQ/zh-cn_image_0000002812746484.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B11A05F22A23E6A58BDBEB50584B9E3BB67EC05C7B38E4B3BF329548C520596)

      | 名称 | 描述 |
      | --- | --- |
      | 意图注册协议类型 | 选择意图标准协议。 |
      | 意图集（插件）名称 | 需唯一标识。 |
      | 分类 | 开发者根据自定义意图选择对应垂域。 |
   2. 编辑意图集基本信息并保存。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/f9R1e2n6RK-A0GhBETXdYg/zh-cn_image_0000002840746325.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=98AD465E14E2ACB6822553572E07E5D63332096019D6BF2A325D0F2AA51F5721)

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

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/AM0rYtG-S1KPb80sYot6-w/zh-cn_image_0000002840626335.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=51B4961441B12D3CABBD580EF4CF5659A1A335E8A34A3A0236563DAAF84AB9DA)
   2. 选择自定义意图并填入意图信息（根据接入方案进行填入），填写完成后点击“确定”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/K4nPCKJkQuuGUB2MgIncOg/zh-cn_image_0000002812586480.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9863AF1863AF594212CC983B2F3201C342F3144910CD2FFBC4DA24E86BBAE19)
   3. 展开已创建的意图，新增自定义意图输入参数和自定义意图输出参数，新增完毕后点击“保存”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/PgRLuDq-SCmKK4cSXf5u1A/zh-cn_image_0000002812746486.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=99C35CE7B01C87AAA9099DBB1276F68FC155948DA4BFE1DCD650542F08124972)
4. （可选）新增/批量导入意图使用样本，用于提升模型对意图识别的准确率。

   ```screen
   ![decorator-test-11](figures/decorator-test-11.png)
   ```
5. 添加账号至真机测试用户组。

   1. 切换至测试页签，点击“编辑用户组”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/JByvRM2GRye9n_7XrL1aGw/zh-cn_image_0000002840746327.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=16404428BEAC98D5893AE0450433AB9F7CAEDB5F25A59ECD53792E665C12E2C9)
   2. 点击“新增用户组”，填写用户组名称，填写完成后点击“确定”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/Tb1GR58jQRKzyYgc7a9Fyg/zh-cn_image_0000002840626337.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=DACA2C999F2912D1C2734E840D84D4F6A8A426ED6CC56DFB740E51804BEE72A1)
   3. 选择已新增好的用户组，点击“管理用户”进入。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/AvqueAgUSvOopFsgdZKn7Q/zh-cn_image_0000002812586482.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=F20C79ADD55D1828D1ECF6A26EB85E9AE9B4C185A6E79A0196BB329A1EAB962F)
   4. 点击“邀请用户”，填写测试用户的账号信息，账号类型支持选址邮箱或手机号码，填入后点击“确定”（测试用户须为该项目团队下的成员）。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/wswuSKRVTGyJ6u1nLcz3qA/zh-cn_image_0000002812746488.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=B79AE61A54C579DF68CFA255C8BC801D5662C3A50D4CABCFE438D13FD591FFE3)
   5. 返回测试页签，选择所创建的真机测试用户组进行保存，点击开始测试准备，开发者即可通过HarmonyOS 6.0.0(20)版本及以上的设备在小艺进行端到端测试。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/cvWvKzJhQKGag1g6MgtmWw/zh-cn_image_0000002840746329.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=3444EA0EC0C5FFB1C72FE55F3DFCA7D381952A3BC1A258EBEEA8DB1648FA18B2)

## 联调验证

1. 开发者需确认调试设备系统版本为HarmonyOS 6.0.0(20)及以上。
2. 在调试设备上登录已添加真机测试用户组的华为账号。
3. 检查小艺App是否为应用市场最新版本（需升级至最新版）。
4. 长按电源键/语音唤起小艺，输入测试语料，验证是否能正常打开应用内页面并传递参数。
