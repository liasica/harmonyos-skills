---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-skill-all-rec-dp-self-validation-decorator
title: 装饰器接入方式自测试方案
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 技能调用方案 > 开发者测试 > 装饰器接入方式自测试方案
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:29+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:4dc395273f93472568aa4a263e0a7d5067a5309156a9aeb02874797420d0abc3
---

从6.0.0(20)开始，Intents Kit向开发者提供意图调用调试能力。开发者完成代码开发之后，功能正式上架应用市场前，可以在HarmonyOS 5及以上的设备上面进行自验证，调试分为两个步骤：环境准备和联调验证。

## 环境准备

1. 进入意图注册配置入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择“管理中心 > 生态服务 > 智慧服务 > 小艺开放平台”，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/kx4CTtm-SwaJHx1SjcWkTg/zh-cn_image_0000002834466547.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=35EF94C03E8694D9629E13D2F7EAC66672281115591A47DCA6F7B2852C5DD439)
   2. 点击“立即体验”按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/jmkg3yt4T1iA1hIzexQbJg/zh-cn_image_0000002806146794.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=93A7AC2CA4CFF9E64AAB834F4922C7EF31E3FB6D4474904FF8A147CD8E31CD06)
   3. 在资源库中点击“意图框架”页签，即可到达意图注册配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/xlYKdcxwQjezf7MHYpv_ow/zh-cn_image_0000002834386555.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1BE4E2894B94126AA451E728723910F52002248C4932ACA8832D3DDC3E579AB)
2. 点击“注册意图”，新增意图集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/qkIhO8LERQquM3ssceAGSg/zh-cn_image_0000002805986864.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=70923E64710D19762633BD153C852B33F7AC4422BC0CC915CD9C9DFE6E882480)

   1. 填写意图注册信息，点击“创建”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/YtxGPSGGTNCrHzIl_nzhiQ/zh-cn_image_0000002834466549.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=203A13EC1D70DB7C6ED0294B80AF04C812874AA7012407ABA345FA95F76B65B6)

      | 名称 | 描述 |
      | --- | --- |
      | 意图注册协议类型 | 选择意图标准协议。 |
      | 意图集（插件）名称 | 需唯一标识。 |
      | 分类 | 开发者根据自定义意图选择对应垂域。 |
   2. 编辑意图集基本信息并保存。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/hYqVd9qzSnmAy5N501nHZQ/zh-cn_image_0000002806146796.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=37C4A5FC9F0DEDF709577711B889029A91C03151500A574C0530F8C4FB147BA6)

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

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/6mTrvYhFTPezgFPTym603w/zh-cn_image_0000002834386557.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=A69C0F305567A01865B45C2251D6DC229068CAE4D622D397DAAC7C1F2771C062)
   2. 选择自定义意图并填入意图信息（根据接入方案进行填入），填写完成后点击“确定”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/e5vAt81bTmSSipD4SLztyA/zh-cn_image_0000002805986866.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACC17459B433D261A6285310D512DDE590B4BB60C08E8E1B78B464FDA7526C3B)
   3. 展开已创建的意图，新增自定义意图输入参数和自定义意图输出参数，新增完毕后点击“保存”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/EoSRDJReSHOjbMqomufxMA/zh-cn_image_0000002834466551.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD50033769211F007DDA3BF7770E8498B914043AB610740E19B45AE1E2D364BB)
4. （可选）新增/批量导入意图使用样本，用于提升模型对意图识别的准确率。

   ```screen
   ![decorator-test-11](figures/decorator-test-11.png)
   ```
5. 添加账号至真机测试用户组。

   1. 切换至测试页签，点击“编辑用户组”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/rjChoFYvQYiHyp9kZeUHxQ/zh-cn_image_0000002806146798.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=C713EA704E7C4669E83E4A274400EA328D916100529C3E51B7E821416AB203EB)
   2. 点击“新增用户组”，填写用户组名称，填写完成后点击“确定”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/QADfh_etRXy1Edye3rYCqw/zh-cn_image_0000002834386559.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE637A4E8A4AFF585D572C9A36FF082501EB57B20301D3C8FF5EB0B4037E1DFA)
   3. 选择已新增好的用户组，点击“管理用户”进入。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/n9x03zk2QaalVJbwBBlgbQ/zh-cn_image_0000002805986868.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=847C3883E12D426276AF2882523A1531D71EB8BE035F4F2ECB4962AD121EB1B7)
   4. 点击“邀请用户”，填写测试用户的账号信息，账号类型支持选址邮箱或手机号码，填入后点击“确定”（测试用户须为该项目团队下的成员）。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/tFYQdUD-SKKNHY5TelfgTg/zh-cn_image_0000002834466553.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=A378DE1F2A5A3DCA80A35DEDAC501DB2D9F92BF22C58B0A893CAC33544C50722)
   5. 返回测试页签，选择所创建的真机测试用户组进行保存，点击开始测试准备，开发者即可通过HarmonyOS 6.0.0(20)版本及以上的设备在小艺进行端到端测试。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/5P2DFkfhQOSIQYDEv5cTmA/zh-cn_image_0000002806146800.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C7664662087CFB026199C64BA88AA72E80328DF5DA1ED736F1959563CE300CB)

## 联调验证

1. 开发者需确认调试设备系统版本为HarmonyOS 6.0.0(20)及以上。
2. 在调试设备上登录已添加真机测试用户组的华为账号。
3. 检查小艺App是否为应用市场最新版本（需升级至最新版）。
4. 长按电源键/语音唤起小艺，输入测试语料，验证是否能正常打开应用内页面并传递参数。
