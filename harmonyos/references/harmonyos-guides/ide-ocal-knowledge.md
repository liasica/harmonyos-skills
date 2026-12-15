---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ocal-knowledge
title: 本地知识库配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 本地知识库配置
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:56+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:c05894858f0d4acea211b4a29f9b830e57ddb98f60e16f381d5ef2585b5972d9
---

从DevEco Studio 6.0.0 Beta5开始，CodeGenie允许用户导入设计文档和代码等文件形成文档集，多个文档集组合成本地知识库。智能问答时，根据用户输入内容检索本地知识库以提升AI生成的能力。

## 操作步骤

1. 点击**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> CodeGenie****> Knowledge >** **Docs**，或在DevEco Studio右侧边栏点击**CodeGenie**（或输入快捷键**Alt/Option+U**） **>** **@****Add Context** **> Docs > Set Local Knowledge Base**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/x3rv2afQTVK8LCKNvimTDA/zh-cn_image_0000002793023706.png?HW-CC-KV=V1&HW-CC-Date=20261215T145856Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EDE3B785CBFCD46C710862AF7477D9F329FBBE4F1B044A265881E7436C3F83D)
2. 首次打开时，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/b6wBlDDXTgan-LHZ4qS8eA/zh-cn_image_0000002792863738.png?HW-CC-KV=V1&HW-CC-Date=20261215T145856Z&HW-CC-Expire=31536000000&HW-CC-Sign=0ABD21192CF4611AD0DB986DA61861AB6FA51B50850CA7FFF6B48C4EA8AFC76B "单击放大")按钮，填写相关信息，创建文档集。
   * **Knowledge Base Path**：知识库保存路径。在同一个路径下保存的文档集，会形成一个知识库。
   * **Document set name**：文档集名称。
   * **Description**：可选，文档集描述。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/zy6FeOf-TTmvWr6_v2C_QA/zh-cn_image_0000002821823657.png?HW-CC-KV=V1&HW-CC-Date=20261215T145856Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2DDA5101B7DC825BDCDF4D163DB8EF0C8FAABCA044EA9A6D446AC555C1A4DC6)
3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/TQ0JWq4SRUSWDhwywwHf9g/zh-cn_image_0000002793023702.png?HW-CC-KV=V1&HW-CC-Date=20261215T145856Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CBF88E80DAE998DD3560B44A9866C0FBA9E4F706ACA5FE6CE10A4EF06BB76F2 "单击放大")按钮，添加文档集中的文件，添加成功的文件在下方展示。

   **说明** 

   1. 支持的文件格式：txt、md、json、html、cpp、ets、ts、js。
   2. 单个文档集中文件个数：不超过1000个。
   3. 单个文件大小：不超过10M。
   4. 单个知识库中文档集个数：不超过20个。
   5. 单个知识库大小：不超过50M。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/9XVomweWS8WC-ctKgbQzsg/zh-cn_image_0000002821743647.png?HW-CC-KV=V1&HW-CC-Date=20261215T145856Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8EF24165EC5C365D4367E721E157914CF47BEB40509A690F224DDFEB771EB4C)
4. 点击“**OK**”，完成本地知识库配置和同步，在DevEco Studio页面下方**Storing document set**可查看同步进度。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/cSksxln4TriRTjWPLDadxA/zh-cn_image_0000002821743651.png?HW-CC-KV=V1&HW-CC-Date=20261215T145856Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDA3863539A068B336F1172076DA4D0E440B0C46C966916A12067D5BD4455D01 "单击放大")
5. 同步完成后，在对话框中输入**@**符号选择**Docs** ，或点击上方**@****Add Context** **> Docs** ，选择需要的文档集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/WQTzzJcfSdehQzZLPIUBAA/zh-cn_image_0000002821823653.png?HW-CC-KV=V1&HW-CC-Date=20261215T145856Z&HW-CC-Expire=31536000000&HW-CC-Sign=B85C230667F277A88B4DDDB44252BC5BF6446254507F748E28A20A265617184B)
6. 选择代码文件进行问答，具体请参考[智能问答](ide-harmonyos-ask.md)。
