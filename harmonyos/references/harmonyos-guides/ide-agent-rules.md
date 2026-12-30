---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-rules
title: 规则（Rules）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 规则（Rules）配置
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:45+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:0ad94d8b59e68e7d5f784491bb1c58c6f9404fe65f0f51c842e7afcdf2c7351f
---

从DevEco Studio 6.0.2 Beta1开始，CodeGenie支持用户配置规则（Rules）。在自定义智能体模型下，智能问答时可生成更加符合Rules规范的代码。规则包括全局级别规则（Global Rules）和工程级别规则（Project Rules）。

* **Global Rules**：支持开发者自行导入规则文件（Custom rule），或使用默认规则（Default rule），或不使用规则（No rules）；规则与用户绑定，对当前用户下所有工程生效；支持添加多个自定义规则，添加后可选择是否生效。
* **Project Rules**：需开发者自行导入或创建规则；规则仅对当前工程有效；仅支持添加一个自定义规则，添加后即生效。

**说明** 

* 规则文件：扩展名为.md的Markdown文件，.md文件中仅二级标题及以下的规则内容生效。
* 默认规则（Default rule）需联网使用，无网络或网络故障时用户可选择Custom rule或No rules。

## Global Rules配置

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/K8TUGuOPTTyFzhpvn87BYg/zh-cn_image_0000002821742517.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=6859FDCDFFF5C178A022A5655432753585145E9A8F1827A3F5958F802603E497)按钮，或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/U3pA6AunSzy-C-v1b1P-LA/zh-cn_image_0000002821822513.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B06CA03D44E67F1E71A7C8E13D31E1C82F34E89556F04BFDB2E15DE85716734)按钮，选择**Rules**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/9r1dGKGeQEanVOwY4627IA/zh-cn_image_0000002821742503.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAF74EDD9B97CDF66F49F324C4E94381272E25B8BE0DDB9E530E12BD074D8041)
2. 选择规则长度限制，包括**Quality first**、**Token efficiency first**，默认为Token efficiency first。DevEco Studio 6.1.0 Beta2版本新增。
   * Quality first：生成代码时遵循更多规则，帮助AI获取更准确答复。
   * Token efficiency first：生成代码时优先考虑Token长度，节省Token数量。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/Y9deG8jZSv6NHg_4R4wKRg/zh-cn_image_0000002792862608.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D7D7DA397E7FDA43E5B3ED09B01FE2AE565B845922CE4274A81121D7EDA1639)
3. 以有网络环境为例，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/mdVF8fbLTOu74x4cKZqnMg/zh-cn_image_0000002821822505.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=667B397DC1F0113E1952424D5D26C8FFCE3B60214435FDB65CE88F4077CA0316)图标导入规则文件。无网络时操作界面可能存在差异，以实际为准。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/5KWzvkgSTgy8nOUWFMcNAw/zh-cn_image_0000002792862592.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=790F026C6D847E2BB1456A2711F838069033E45756EF5721944EF7A292198F34)
4. 选择和管理规则文件。Global Rules列表全量展示了默认规则（Default rule）、自定义规则（Custom rule）和无规则（No rules），当前仅支持选择其中一个规则。若选择No rules，则全局规则不生效。
   * 将鼠标悬停在默认规则上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/Za7wS_I9QxmrhQ_vfMJt8g/zh-cn_image_0000002793022566.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=23A9B7BAC39F77EEFAB543719C66DC900DA0D9E73A1EACA8A0BA10F8FB530A2B)编辑图标，开发者可查看具体规则内容。
   * 将鼠标悬停在自定义规则上，会出现编辑和删除按钮，方便开发者管理自定义规则。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/OJH9PexmTJS7LS4P2ifadg/zh-cn_image_0000002821822507.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=062F545A9275BE81EEFC53587AF6D5A475F16411BE9E6E748A7110CF49F76B8C)

## Project Rules配置

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/TdJhJK3SQ1iN_1FJEnVs2Q/zh-cn_image_0000002793022572.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E935D6C5DC7FF85723199EF6F57D1C89BA04FE0E1CF3EAB4CA2018C461AC1CC)按钮，或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/f-BgZuW3TgC_yFej6e1Xfw/zh-cn_image_0000002792862594.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1994761866EAB50C6BFE83ECF498ABB9CF36AE866A5006E4369DF6A30126170)按钮，选择**Rules**，进入配置页面。
2. 创建或导入Rule文件。
   * 创建Rule文件方法：点击**Create Rule**，工程目录中会新增/.codegenie/project\_rule.md文件，在project\_rule.md文件中输入规则内容。
   * 导入Rule文件方法：点击**Import Rule**，工程目录中会新增/.codegenie/project\_rule.md文件，project\_rule.md文件内容即为导入的规则文件内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/Vnqqmyq4TZimOmm9aSS0VA/zh-cn_image_0000002821742505.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBF58AC6913F2E291A79A4299BF36589E65A25E30B44892A2C6AF6CA6D25000D)
3. 管理规则文件。将鼠标悬停在工程文件上，会出现编辑和删除按钮，方便开发者管理工程规则文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/Fs95mCNhRoyDCnDPnvRZ2g/zh-cn_image_0000002793022570.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=218EEBD8A47AE42D4A3E94E93A2188D719465D7B3B4CE223E643FEDE3D54566B)
