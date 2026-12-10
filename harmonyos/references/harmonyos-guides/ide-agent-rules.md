---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-rules
title: 规则（Rules）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 规则（Rules）配置
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:56+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:6749bcd043b68179b38cd86ebe59d30d7bac381fc2a6d1a69cb52dbcb0eb5a98
---

从DevEco Studio 6.0.2 Beta1开始，CodeGenie支持用户配置规则（Rules）。在自定义智能体模型下，智能问答时可生成更加符合Rules规范的代码。规则包括全局级别规则（Global Rules）和工程级别规则（Project Rules）。

* **Global Rules**：支持开发者自行导入规则文件（Custom rule），或使用默认规则（Default rule），或不使用规则（No rules）；规则与用户绑定，对当前用户下所有工程生效；支持添加多个自定义规则，添加后可选择是否生效。
* **Project Rules**：需开发者自行导入或创建规则；规则仅对当前工程有效；仅支持添加一个自定义规则，添加后即生效。

**说明** 

* 规则文件：扩展名为.md的Markdown文件，.md文件中仅二级标题及以下的规则内容生效。
* 默认规则（Default rule）需联网使用，无网络或网络故障时用户可选择Custom rule或No rules。

## Global Rules配置

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/-_TkuMc8RBeOmumA4GjrUg/zh-cn_image_0000002821742517.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=C81A4DF9EB939574ABEFF802DCD731BF6EA32F09AE2CA928F57B26C794FA31ED)按钮，或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/D0rAlno_T9i19OfyHXCOFQ/zh-cn_image_0000002821822513.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3B831AE22AA3949289CD339A440561A99C54E4FC845BA557DD8EB7F021C3FE7)按钮，选择**Rules**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/ZTWElMu-RNiYt1gXobE-Yw/zh-cn_image_0000002821742503.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=36C516F05BBC8F6AB1C100E103081067D83FC4E96E3066CE38559C9109A79F92)
2. 选择规则长度限制，包括**Quality first**、**Token efficiency first**，默认为Token efficiency first。DevEco Studio 6.1.0 Beta2版本新增。
   * Quality first：生成代码时遵循更多规则，帮助AI获取更准确答复。
   * Token efficiency first：生成代码时优先考虑Token长度，节省Token数量。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/0iIOe-ZBQNKcqJ0Yd2a8WA/zh-cn_image_0000002792862608.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2EE2367C719754C1F7F73A16C07575F8F9CEE02377FDD1A45CF7D707E92EC2F)
3. 以有网络环境为例，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/J3WUQuB6Txad861v8QWrQQ/zh-cn_image_0000002821822505.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6FE4500F2179553666B1D5BFCD7A8149546B6A9921364A63C516D74971A39AA)图标导入规则文件。无网络时操作界面可能存在差异，以实际为准。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/euGSIUJTSU-rWPDbuxv1MQ/zh-cn_image_0000002792862592.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=468F9B4910F95845E80381B28CDEE25C5E6C49A2511737CED011A555557EE733)
4. 选择和管理规则文件。Global Rules列表全量展示了默认规则（Default rule）、自定义规则（Custom rule）和无规则（No rules），当前仅支持选择其中一个规则。若选择No rules，则全局规则不生效。
   * 将鼠标悬停在默认规则上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/bKJ5-995SyCjVXnauhOheA/zh-cn_image_0000002793022566.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=7110408D793017BB5898A6FB11256ADCED53A68C754B1AF03E4FA2A565D53601)编辑图标，开发者可查看具体规则内容。
   * 将鼠标悬停在自定义规则上，会出现编辑和删除按钮，方便开发者管理自定义规则。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/x-ueksB2S2W4gq0Rssi7GQ/zh-cn_image_0000002821822507.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=E886752E944B779ED4C660FD04EA10964841EB93E15B8B47A253B7ECE2482A59)

## Project Rules配置

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/wrqNYanZSk6-A7ePYJznPA/zh-cn_image_0000002793022572.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5BBEA231259F430E15AA72AD54FEAFBF63AC1061B17A669D22C217791D58E8F)按钮，或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/pxgy4KeaTQuPmIboSEh22w/zh-cn_image_0000002792862594.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=97242B428A43CDB09DEF5B01AA097F1C8AF020A2EACE4163E086A385E1FC7479)按钮，选择**Rules**，进入配置页面。
2. 创建或导入Rule文件。
   * 创建Rule文件方法：点击**Create Rule**，工程目录中会新增/.codegenie/project\_rule.md文件，在project\_rule.md文件中输入规则内容。
   * 导入Rule文件方法：点击**Import Rule**，工程目录中会新增/.codegenie/project\_rule.md文件，project\_rule.md文件内容即为导入的规则文件内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/gyTTsUpsTbWClBrGyj6INQ/zh-cn_image_0000002821742505.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=50A6850F2F5339E6D94383E7F9957C171B02D80B9DEB121B8B57EAFFFDDCFCF2)
3. 管理规则文件。将鼠标悬停在工程文件上，会出现编辑和删除按钮，方便开发者管理工程规则文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/7aLPYOXrQx2Qdh7rNsKc7A/zh-cn_image_0000002793022570.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A7FAE51C4867F8D03DCBD2ABD798D1B49ACD0007CE204C463AD6F9313060B3A)
