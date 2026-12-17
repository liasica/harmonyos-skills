---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ocal-knowledge
title: 本地知识库配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 本地知识库配置
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:40+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:e8c372de825395e7a2925f7f0651c2709f06b2c18286c6dcc9bb2c34334702e6
---

从DevEco Studio 6.0.0 Beta5开始，CodeGenie允许用户导入设计文档和代码等文件形成文档集，多个文档集组合成本地知识库。智能问答时，根据用户输入内容检索本地知识库以提升AI生成的能力。

## 操作步骤

1. 点击**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> CodeGenie****> Knowledge >** **Docs**，或在DevEco Studio右侧边栏点击**CodeGenie**（或输入快捷键**Alt/Option+U**） **>** **@****Add Context** **> Docs > Set Local Knowledge Base**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/4nc2YIMLTvqtSxL81xQQlg/zh-cn_image_0000002793023706.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D655FB7CEB92D7FF1E86EC62C0FF6462B092FD9FCB2F419C26A1DE28C27A7CA)
2. 首次打开时，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/zKZQ8ZUST_e7dUnYGuANLg/zh-cn_image_0000002792863738.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE84625138804372C194131914F314A33ABC23FFB1EA0156638213E9152828CB "单击放大")按钮，填写相关信息，创建文档集。
   * **Knowledge Base Path**：知识库保存路径。在同一个路径下保存的文档集，会形成一个知识库。
   * **Document set name**：文档集名称。
   * **Description**：可选，文档集描述。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/LpVlcifZSBSwFYdWNvuw5Q/zh-cn_image_0000002821823657.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8DF3C4AEEBECC60AA999D0E5607CAEDD0EC480EABAB30C1C5E18ED96069C3BC)
3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/FjkMdxB5QmCJeLyoLBdLOA/zh-cn_image_0000002793023702.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=24B7BFCB7DBB27C9AD93A6A1E432A2A344564EB132D427884E7FECDCDF3CBAE0 "单击放大")按钮，添加文档集中的文件，添加成功的文件在下方展示。

   **说明** 

   1. 支持的文件格式：txt、md、json、html、cpp、ets、ts、js。
   2. 单个文档集中文件个数：不超过1000个。
   3. 单个文件大小：不超过10M。
   4. 单个知识库中文档集个数：不超过20个。
   5. 单个知识库大小：不超过50M。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/cfhf94zGTJC-aE-QJ9xgiQ/zh-cn_image_0000002821743647.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A9DEF3382C81E6A238ECAAB5C7DCF7190667C352A4B1D7E968BF5D6E0BB2AA5)
4. 点击“**OK**”，完成本地知识库配置和同步，在DevEco Studio页面下方**Storing document set**可查看同步进度。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/DXrVfyCLTF-1xELKJRCiig/zh-cn_image_0000002821743651.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9E77DD384AB9783B5AD5996BB4EB3CE6F7229C3DEA064E9F6D6BF70ED65DA74 "单击放大")
5. 同步完成后，在对话框中输入**@**符号选择**Docs** ，或点击上方**@****Add Context** **> Docs** ，选择需要的文档集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/42TWcd4OQ_Wayvyj2Awd7g/zh-cn_image_0000002821823653.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=C49B0E5862744AB776230B0387452C5F9B03BBCCA66961661A78F358986E44BC)
6. 选择代码文件进行问答，具体请参考[智能问答](ide-harmonyos-ask.md)。
