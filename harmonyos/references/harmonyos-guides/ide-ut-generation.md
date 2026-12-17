---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ut-generation
title: 单元测试用例生成
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 单元测试用例生成
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:40+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:7766788775ba878aa832b9e79ccbf8b199eb4475fe28c69731372e3d48d7450b
---

根据选中的ArkTS方法名称，CodeGenie支持自动生成对应单元测试用例，提升测试覆盖率。

## 使用约束

* 该功能最多支持解读30000字符以内的代码片段。
* ArkUI代码、生命周期函数、@Extend/@Styles/@Builder修饰的函数、private修饰的私有函数不支持生成单元测试用例。
* 单元测试用例生成时使用HarmonyOS Ask智能体。

## 操作步骤

1. 点击页面右侧菜单栏CodeGenie图标，完成登录后，在ArkTS文档中，光标放置于方法名称上或框选完整的待测试方法代码块，右键选择**CodeGenie > Generate UT**，开始生成单元测试用例。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/nWm_GrHtR9ebYUbAzWaxxA/zh-cn_image_0000002821822553.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=15ECDD8B02C190C940B0B6A330F0395F37DFFE7E099E973DF12C9757475EC28E)
2. 在问答对话区生成单元测试用例后，点击Code Genie问答区中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/vfcwNcNtSBWzplMBCaCi2g/zh-cn_image_0000002793022622.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2FEAB05D8055545A11EE6CECF67263E8BD23F106C6667D18B83766B9CC8ED29)可复制生成的代码，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/85vSITcJTq2rMi35ORkd8A/zh-cn_image_0000002792862650.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=A54A9B25FE2C3FBB5D6955090F86E43E083FC32187E1D284630184E4C0620FDC)将生成的代码插入到代码文件，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/_wE-0MO1R2G8Xfi-P6lsZg/zh-cn_image_0000002792862654.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECE831C25CBCAD8DBFAD63B113BEEC604DD4FB7450673B1CADC8C7C441FC261F)弹出文件另存为框，填写文件名称后点击**OK**按钮保存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/tIr-GuHRQiaj4W1OWVmJMQ/zh-cn_image_0000002792862646.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=39ECBEBD2E96C62B413DE85E31A9F9969EFE71228994F9840D4EEEC63E876853 "单击放大")
3. 生成的单元测试用例文件被保存在待测函数所在模块下的**ohosTest/ets/test**目录，目录结构和待测函数保持一致。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/uhAbOV1LTW29IRSkc7up5g/zh-cn_image_0000002821742561.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=19186908706AEC0889E76310B6D8593006109E2FB9D2FF15A55E260ED1E72E3D)
4. 运行单元测试用例，具体请参考[运行测试用例](ide-instrument-test.md#section14415226122419)。
