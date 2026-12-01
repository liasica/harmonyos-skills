---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-skill-all-rec-dp-self-validation-decorator
title: 装饰器接入方式自测试方案
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 技能调用方案 > 开发者测试 > 装饰器接入方式自测试方案
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:57+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:d1ca7c80ffeb00c2adbb40fb54813e8792ccbbd98c32f7a8833af1dacbf985a7
---

从6.0.0(20)开始，Intents Kit向开发者提供意图调用调试能力。开发者完成代码开发之后，功能正式上架应用市场前，可以在HarmonyOS 5及以上的设备上面进行自验证，调试分为两个步骤：环境准备和联调验证。

## 环境准备

1. 进入意图注册配置入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择“管理中心 > 生态服务 > 智慧服务 > 小艺开放平台”，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/caK2aFbNQQiHt0w_M1SflQ/zh-cn_image_0000002798153102.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF9497B6C997563D8B21D719B84CD3F283E0A7E3D858C5D198CD1BDD3C284A23)
   2. 点击“立即体验”按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/rh9SLdvvTCOG322_fVg2yg/zh-cn_image_0000002797993174.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADBB5CBF160B790BD96A9F79CAD809C0327C222016F90D568B15046EE119A89E)
   3. 在资源库中点击“意图框架”页签，即可到达意图注册配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/IW-CptUeSVmCMC7N_Z2O0w/zh-cn_image_0000002826633045.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF8B7161A56D8AB6103D2DFF334F09BF913B778B0EFB3D252A3E949468CDCCF6)
2. 点击“注册意图”，新增意图集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/csi3IWUFRZSHAH9-Uza11w/zh-cn_image_0000002826513105.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7437D3F40FCA0AACC4A7C043D9813A0FCC6D9996D30579935072A79275B048C)

   1. 填写意图注册信息，点击“创建”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/eVRWHXlpRxCBcZfkrrNIWQ/zh-cn_image_0000002798153104.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2C63137C6F17AB79C786D79454DB16EED5E7A4423AE652B905AD028918593E1)

      | 名称 | 描述 |
      | --- | --- |
      | 意图注册协议类型 | 选择意图标准协议。 |
      | 意图集（插件）名称 | 需唯一标识。 |
      | 分类 | 开发者根据自定义意图选择对应垂域。 |
   2. 编辑意图集基本信息并保存。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/VZVBPBMhTDayXXRS0sZZig/zh-cn_image_0000002797993176.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=A33EF78ADFFFEA63E00A595BACC14E774FB610C1743351DC27B4FA70A9F329C8)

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

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/s95xxz6uRtuBEju880dbqw/zh-cn_image_0000002826633047.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5A958B14E09837E9AD6396760FC9E50CE39E5C9D8315A3B3E491394128E91F4)
   2. 选择自定义意图并填入意图信息（根据接入方案进行填入），填写完成后点击“确定”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/uTFjeblvRHSsUWfl_qlcwA/zh-cn_image_0000002826513107.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4CD83CD94FCF8D66D1550CFB9739229B8448273796BEF1DB0E1C732F92F422E)
   3. 展开已创建的意图，新增自定义意图输入参数和自定义意图输出参数，新增完毕后点击“保存”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/RGNv83qfSfSHkCSH-B_cGg/zh-cn_image_0000002798153106.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=90E4B020D93218AE4E4C7B002443B20F431751C2DD1B87F97E34C94DDA1E4F52)
4. （可选）新增/批量导入意图使用样本，用于提升模型对意图识别的准确率。

   ```screen
   ![decorator-test-11](figures/decorator-test-11.png)
   ```
5. 添加账号至真机测试用户组。

   1. 切换至测试页签，点击“编辑用户组”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/fZFtKd66SteQITpQBHcDfw/zh-cn_image_0000002797993178.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=69EECBCCF4A13D2B52EE758E9ED319707A7FAD67504914E69E69D209B8A28C76)
   2. 点击“新增用户组”，填写用户组名称，填写完成后点击“确定”。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/IMA5aHwKRaKtl60Ko-GzUg/zh-cn_image_0000002826633049.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D2A95D8C3DF9BBD4EC18964CDBA32829AD5314953DCCB71DA6B334B43016730)
   3. 选择已新增好的用户组，点击“管理用户”进入。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/67oqy1YFQ0CExoP8LQEfTA/zh-cn_image_0000002826513109.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=497299374CD5A39954E03361ABCB1CAE9E4D5D509C880FE868BE15AD3FAD4F60)
   4. 点击“邀请用户”，填写测试用户的账号信息，账号类型支持选址邮箱或手机号码，填入后点击“确定”（测试用户须为该项目团队下的成员）。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/jRyS5iciSlOsvZVavW1dxQ/zh-cn_image_0000002798153108.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA335A4FE16290023DA297FE172C0A0AEEBE75A9EA3E83CF4C3916D245BA21E1)
   5. 返回测试页签，选择所创建的真机测试用户组进行保存，点击开始测试准备，开发者即可通过HarmonyOS 6.0.0(20)版本及以上的设备在小艺进行端到端测试。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/NeogcGVZQRS9l6AZYvFHBg/zh-cn_image_0000002797993180.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=55307803A0441FABA1C0732F67498AA73CC1D5350974D18EB912FE76CE9FC199)

## 联调验证

1. 开发者需确认调试设备系统版本为HarmonyOS 6.0.0(20)及以上。
2. 在调试设备上登录已添加真机测试用户组的华为账号。
3. 检查小艺App是否为应用市场最新版本（需升级至最新版）。
4. 长按电源键/语音唤起小艺，输入测试语料，验证是否能正常打开应用内页面并传递参数。
