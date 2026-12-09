---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ocal-knowledge
title: 本地知识库配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 本地知识库配置
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:28+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:113fc1b65abce57d8a72da034000db443a4134baf1238e0ff732919d3ea881ec
---

从DevEco Studio 6.0.0 Beta5开始，CodeGenie允许用户导入设计文档和代码等文件形成文档集，多个文档集组合成本地知识库。智能问答时，根据用户输入内容检索本地知识库以提升AI生成的能力。

## 操作步骤

1. 点击**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> CodeGenie****> Knowledge >** **Docs**，或在DevEco Studio右侧边栏点击**CodeGenie**（或输入快捷键**Alt/Option+U**） **>** **@****Add Context** **> Docs > Set Local Knowledge Base**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/W-rv77PBQNerQXXIEDJLpw/zh-cn_image_0000002793023706.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=C96D85672BA46961F924F9F236C44047A0CA1D723F0F47E157A81044472DC9AC)
2. 首次打开时，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/1-pVxt4oRt27glfqYqZSdg/zh-cn_image_0000002792863738.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2B194B6088F9FBCF34D707B2312C7FA1FFBC8ABC8D558BE313DD7CBA41CC712 "单击放大")按钮，填写相关信息，创建文档集。
   * **Knowledge Base Path**：知识库保存路径。在同一个路径下保存的文档集，会形成一个知识库。
   * **Document set name**：文档集名称。
   * **Description**：可选，文档集描述。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/oytwW-gSSFKIxTkwtnbdkA/zh-cn_image_0000002821823657.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=60017763D0D4380F458D662A3CCADEB72619ABCEA845213E05550ACC8604344D)
3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/RPhqpCIHR8ydnUf0FKIfIw/zh-cn_image_0000002793023702.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CE86FD71186DA21E2BBB2E9C674AB5CB541E366382D978EB0389CC2F4A5095D "单击放大")按钮，添加文档集中的文件，添加成功的文件在下方展示。

   **说明** 

   1. 支持的文件格式：txt、md、json、html、cpp、ets、ts、js。
   2. 单个文档集中文件个数：不超过1000个。
   3. 单个文件大小：不超过10M。
   4. 单个知识库中文档集个数：不超过20个。
   5. 单个知识库大小：不超过50M。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/l_P3FCIkTAu2bqsM6IybiA/zh-cn_image_0000002821743647.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C081AABBD77679B1734F990CFD8D276616CB441C52E42D7A2A36DEB6836CE90)
4. 点击“**OK**”，完成本地知识库配置和同步，在DevEco Studio页面下方**Storing document set**可查看同步进度。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/07Qh2_jzR3CE5lnmalToYw/zh-cn_image_0000002821743651.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DF5076EA7959DA840CE5AAA57E89377CC670E3AA85D026B0A7F7A1286697116 "单击放大")
5. 同步完成后，在对话框中输入**@**符号选择**Docs** ，或点击上方**@****Add Context** **> Docs** ，选择需要的文档集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/P7NUjeMlQEWUI8z2b3XJSQ/zh-cn_image_0000002821823653.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=A429C64CED5BD92E90F97C8F68A6E25E24AE728E735C157468619F932E898A55)
6. 选择代码文件进行问答，具体请参考[智能问答](ide-harmonyos-ask.md)。
