---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ut-generation
title: 单元测试用例生成
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 单元测试用例生成
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:56+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:4bf52577737e056b4315f4a257ff87818b304f8c0267f484e4fab709eaec8f13
---

根据选中的ArkTS方法名称，CodeGenie支持自动生成对应单元测试用例，提升测试覆盖率。

## 使用约束

* 该功能最多支持解读30000字符以内的代码片段。
* ArkUI代码、生命周期函数、@Extend/@Styles/@Builder修饰的函数、private修饰的私有函数不支持生成单元测试用例。
* 单元测试用例生成时使用HarmonyOS Ask智能体。

## 操作步骤

1. 点击页面右侧菜单栏CodeGenie图标，完成登录后，在ArkTS文档中，光标放置于方法名称上或框选完整的待测试方法代码块，右键选择**CodeGenie > Generate UT**，开始生成单元测试用例。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/WlkZ0BubQ5aTcfm4MJq6gg/zh-cn_image_0000002821822553.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EAB4FE5C4F2841E881F8251EDA61F5F1D9B25620A9693974EE547ECBC1C1131)
2. 在问答对话区生成单元测试用例后，点击Code Genie问答区中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/65FZ4H9GS7CbG0717H7GQw/zh-cn_image_0000002793022622.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=620E2AC1DBF6FB7A1CDA093AA3C92C3CA558F2CF667B6AE155A354A5500AB1B5)可复制生成的代码，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/5dg3lyM0Q2CjHbR7mNJrwQ/zh-cn_image_0000002792862650.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FCD3A82522F055A22806B5C3B751E240EF99EBBA91D7B43F27DA857083591BE)将生成的代码插入到代码文件，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/DN3UdsmwQ9e3tZzMkGpVbg/zh-cn_image_0000002792862654.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=209297FB728510F0814C96BB6B942C0F981D33C051450ADFF4BE9B361EB5724A)弹出文件另存为框，填写文件名称后点击**OK**按钮保存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/O_JzfhqmTHib0uCfySutGA/zh-cn_image_0000002792862646.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=E739BABA6EA74932E440D04EE8205168D277E3FEC1831BE21AFF4912672477B6 "单击放大")
3. 生成的单元测试用例文件被保存在待测函数所在模块下的**ohosTest/ets/test**目录，目录结构和待测函数保持一致。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/AaZMOf97RGG5JpMQRF5IRw/zh-cn_image_0000002821742561.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA33772728E75C628839BD16FE8852712B5F344211C2CC44DDE87185B3306911)
4. 运行单元测试用例，具体请参考[运行测试用例](ide-instrument-test.md#section14415226122419)。
