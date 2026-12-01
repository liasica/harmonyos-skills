---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ocal-knowledge
title: 本地知识库配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 本地知识库配置
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:28+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:4a9868d37566efdfe51f5fefb14c62510c4916a57661ac4606eed0460ef6fcea
---

从DevEco Studio 6.0.0 Beta5开始，CodeGenie允许用户导入设计文档和代码等文件形成文档集，多个文档集组合成本地知识库。智能问答时，根据用户输入内容检索本地知识库以提升AI生成的能力。

## 操作步骤

1. 点击**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> CodeGenie****> Knowledge >** **Docs**，或在DevEco Studio右侧边栏点击**CodeGenie**（或输入快捷键**Alt/Option+U**） **>** **@****Add Context** **> Docs > Set Local Knowledge Base**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/wvkI4CJxRUSkaP-XyGWxNA/zh-cn_image_0000002793023706.png?HW-CC-KV=V1&HW-CC-Date=20261201T092128Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B5E4DD8601E8D79FFD79E897DA6D202466946242FD7F63FE4FBC08ECBE15BF9)
2. 首次打开时，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/kBzyZdPeSZm8twMA4IOVTA/zh-cn_image_0000002792863738.png?HW-CC-KV=V1&HW-CC-Date=20261201T092128Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CB10EB1D53F29D1816F6B97AAABC8B3C2D6B4B4FCE277BD44309813B2843E85 "点击放大")按钮，填写相关信息，创建文档集。
   * **Knowledge Base Path**：知识库保存路径。在同一个路径下保存的文档集，会形成一个知识库。
   * **Document set name**：文档集名称。
   * **Description**：可选，文档集描述。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/KiuvX27GTJOTEe3o-JMTQw/zh-cn_image_0000002821823657.png?HW-CC-KV=V1&HW-CC-Date=20261201T092128Z&HW-CC-Expire=31536000000&HW-CC-Sign=B089C8231FA6893EA0CEAAA2C3AD29C9E7AE7DB79BC64BC3E11BCE96C8E80F5C)
3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/uiGsWTqHRA2uO_Lx9JFbKQ/zh-cn_image_0000002793023702.png?HW-CC-KV=V1&HW-CC-Date=20261201T092128Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AB5869186FF1AA0772F2DBEA749ECF7D38E4B67E792745C713D47867F0B6F71 "点击放大")按钮，添加文档集中的文件，添加成功的文件在下方展示。

   **说明** 

   1. 支持的文件格式：txt、md、json、html、cpp、ets、ts、js。
   2. 单个文档集中文件个数：不超过1000个。
   3. 单个文件大小：不超过10M。
   4. 单个知识库中文档集个数：不超过20个。
   5. 单个知识库大小：不超过50M。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/EGSfO9AyThqVf9oVyDCxkg/zh-cn_image_0000002821743647.png?HW-CC-KV=V1&HW-CC-Date=20261201T092128Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C660A6D8A8CB62CB0F6332523E4CED3B2B49C630E58415953EDEED71BE6E868)
4. 点击“**OK**”，完成本地知识库配置和同步，在DevEco Studio页面下方**Storing document set**可查看同步进度。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/lVuCw2WUTo2_PoHhHNqFMA/zh-cn_image_0000002821743651.png?HW-CC-KV=V1&HW-CC-Date=20261201T092128Z&HW-CC-Expire=31536000000&HW-CC-Sign=96177A4742E82D2BE68AB56C5CEA35BFD4A06745D0F70F207202781AE632D408 "点击放大")
5. 同步完成后，在对话框中输入**@**符号选择**Docs** ，或点击上方**@****Add Context** **> Docs** ，选择需要的文档集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/8sKZ1Cj-RTWUNqMms0cxxw/zh-cn_image_0000002821823653.png?HW-CC-KV=V1&HW-CC-Date=20261201T092128Z&HW-CC-Expire=31536000000&HW-CC-Sign=A42D7F0D0472ADBBDC8EE57956E470A1AB1EDAFF5557432FEAC241EB94C049AB)
6. 选择代码文件进行问答，具体请参考[智能问答](ide-harmonyos-ask.md)。
