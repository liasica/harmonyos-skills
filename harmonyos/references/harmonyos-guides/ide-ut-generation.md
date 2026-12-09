---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ut-generation
title: 单元测试用例生成
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 单元测试用例生成
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:28+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:15274d5f4188a77c5631969632dca320f4e325bb2be9ec8ba9ce14ad4e0054d7
---

根据选中的ArkTS方法名称，CodeGenie支持自动生成对应单元测试用例，提升测试覆盖率。

## 使用约束

* 该功能最多支持解读30000字符以内的代码片段。
* ArkUI代码、生命周期函数、@Extend/@Styles/@Builder修饰的函数、private修饰的私有函数不支持生成单元测试用例。
* 单元测试用例生成时使用HarmonyOS Ask智能体。

## 操作步骤

1. 点击页面右侧菜单栏CodeGenie图标，完成登录后，在ArkTS文档中，光标放置于方法名称上或框选完整的待测试方法代码块，右键选择**CodeGenie > Generate UT**，开始生成单元测试用例。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/nLDtyKjHQe2u_-FWvdM4Tg/zh-cn_image_0000002821822553.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=316013F6B4EC7F1A547DDFB28AA4BD7D6FB6B22902C03B8EA49C34A25854DBC2)
2. 在问答对话区生成单元测试用例后，点击Code Genie问答区中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/bMf0fK4DRjSKJK8hmLEreA/zh-cn_image_0000002793022622.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2171FE1CCE22AF07EB8A66AC7308CECF91091071AA1CF1934AC9903C81B3B02)可复制生成的代码，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/joj9OSLRSEGbuPg7MGaXJg/zh-cn_image_0000002792862650.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BF04EA4BCE5FF7BC68B087F677288F5177DD2048EF4DFEFFA4EE56DC989DC90)将生成的代码插入到代码文件，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/qnOZj3H0R82ib2HQwe4rMw/zh-cn_image_0000002792862654.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=D141E53D05E42191D5D7A952638D04DF43EDB4FB981DCEB5897A48C8941D05B8)弹出文件另存为框，填写文件名称后点击**OK**按钮保存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/Uz5tqvIxTZupw0KmlrBorA/zh-cn_image_0000002792862646.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=A46E1CCF54710DA0BEE32340C1614D009DFFA559818719E3E67B40B87362E6B0 "单击放大")
3. 生成的单元测试用例文件被保存在待测函数所在模块下的**ohosTest/ets/test**目录，目录结构和待测函数保持一致。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/TJIbp5SSQ-CT5L0PBpHDSw/zh-cn_image_0000002821742561.png?HW-CC-KV=V1&HW-CC-Date=20261209T043927Z&HW-CC-Expire=31536000000&HW-CC-Sign=643B0428AB562000FC60B14E5B2AF44976F1D751C22815AB8087A57C82FD8F59)
4. 运行单元测试用例，具体请参考[运行测试用例](ide-instrument-test.md#section14415226122419)。
