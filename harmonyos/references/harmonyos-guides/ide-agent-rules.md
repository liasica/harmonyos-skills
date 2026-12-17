---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-rules
title: 规则（Rules）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 规则（Rules）配置
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:40+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:212d7d31ca1e79bf22f9be649b98d3d845ef1013f7404be4fa1e8ceee81a7151
---

从DevEco Studio 6.0.2 Beta1开始，CodeGenie支持用户配置规则（Rules）。在自定义智能体模型下，智能问答时可生成更加符合Rules规范的代码。规则包括全局级别规则（Global Rules）和工程级别规则（Project Rules）。

* **Global Rules**：支持开发者自行导入规则文件（Custom rule），或使用默认规则（Default rule），或不使用规则（No rules）；规则与用户绑定，对当前用户下所有工程生效；支持添加多个自定义规则，添加后可选择是否生效。
* **Project Rules**：需开发者自行导入或创建规则；规则仅对当前工程有效；仅支持添加一个自定义规则，添加后即生效。

**说明** 

* 规则文件：扩展名为.md的Markdown文件，.md文件中仅二级标题及以下的规则内容生效。
* 默认规则（Default rule）需联网使用，无网络或网络故障时用户可选择Custom rule或No rules。

## Global Rules配置

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/vPTXzoW4RYaRKZ1z8_o48w/zh-cn_image_0000002821742517.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=37FC1A27693988E27E05380B383E5F5A007523093FFD454964AC845B00A2ED17)按钮，或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/wyybL5PsRXaNoi8IAX9dzw/zh-cn_image_0000002821822513.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=4110ED7367DE95EE9490787B7A3894A67E83F30D0D6B9FA4CBD30339E03D6CC5)按钮，选择**Rules**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/12myTtrFTgS9IheAlmsaPA/zh-cn_image_0000002821742503.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E5572BF1C46BD695C2786F39FCF3A07F49A23E0AD6F62FA4E7811CA79BCA53D)
2. 选择规则长度限制，包括**Quality first**、**Token efficiency first**，默认为Token efficiency first。DevEco Studio 6.1.0 Beta2版本新增。
   * Quality first：生成代码时遵循更多规则，帮助AI获取更准确答复。
   * Token efficiency first：生成代码时优先考虑Token长度，节省Token数量。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/AKphdl0qRSGXRQ0YwbhO0g/zh-cn_image_0000002792862608.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=24A3493143BFC2B10FA7C766F974192244B7A0420FD92927D98677A7D43D5376)
3. 以有网络环境为例，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/N-lRwdB6RrWcnqXhgMxRpQ/zh-cn_image_0000002821822505.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0C35A8664DC0EB207E2417751BD0119BB71F3A63B9FEE68D916A522E8E1E771)图标导入规则文件。无网络时操作界面可能存在差异，以实际为准。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/9muRy3jdQdKjpJim-Zgo3Q/zh-cn_image_0000002792862592.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=E98BF2F8F8742A2DADD9C3362D6102DBAA87F773888A69A5FCFC8903171C0DD5)
4. 选择和管理规则文件。Global Rules列表全量展示了默认规则（Default rule）、自定义规则（Custom rule）和无规则（No rules），当前仅支持选择其中一个规则。若选择No rules，则全局规则不生效。
   * 将鼠标悬停在默认规则上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/wSTRvzPvR5GOrzevgTqdeA/zh-cn_image_0000002793022566.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=F97CB3F6D13D69AC92F629B71701FD2C5E2F579FFDD0EB765D0922E24D8DDB07)编辑图标，开发者可查看具体规则内容。
   * 将鼠标悬停在自定义规则上，会出现编辑和删除按钮，方便开发者管理自定义规则。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/4JpRq7ECRG2o5u_Jmkc19g/zh-cn_image_0000002821822507.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=788ED3B4D4CE6E6B0DB1B0CF6B98BCCCD08A1B02CB10996FB1429A7F2CE162C4)

## Project Rules配置

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/A_Vgd78xSd6NAoJyaglcOg/zh-cn_image_0000002793022572.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B99143AB83B4F8DA20A613406E37C9DA67C9F24E922281443BA6F3B01B4EEE0)按钮，或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/wHHrPx3sRs2gH2QdEQgniQ/zh-cn_image_0000002792862594.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=43C344333F1EFE66B8C4DA8A36D34FAC3750F79B59742DE47A675BB32822F95F)按钮，选择**Rules**，进入配置页面。
2. 创建或导入Rule文件。
   * 创建Rule文件方法：点击**Create Rule**，工程目录中会新增/.codegenie/project\_rule.md文件，在project\_rule.md文件中输入规则内容。
   * 导入Rule文件方法：点击**Import Rule**，工程目录中会新增/.codegenie/project\_rule.md文件，project\_rule.md文件内容即为导入的规则文件内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/0fpMd0SuQDuqRMRMiMWAWw/zh-cn_image_0000002821742505.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D5E2FE1886CB0F452429EA21636739EC9A2DC9758B11BF5B210615BA38380F5)
3. 管理规则文件。将鼠标悬停在工程文件上，会出现编辑和删除按钮，方便开发者管理工程规则文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/WEkRfpsiQweqHJd3LX_bSA/zh-cn_image_0000002793022570.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=579E26284A053C9E38CDF119A437B5C86E2991A723A012C4AF39C2FF8E40D3A4)
