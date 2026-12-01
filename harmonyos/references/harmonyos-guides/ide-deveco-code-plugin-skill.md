---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-plugin-skill
title: 配置Skill
breadcrumb: 指南 > DevEco Code > DevEco Code Plugin > 操作指南 > 配置Skill
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:42+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:6dee51576ad137623649b7b6846ef7a32edfd2ec59bf01023f168611aef81bd6
---

在日常工作中，我们经常需要处理重复性任务，如调整文档结构、撰写周报告等，每次都需要输入格式要求、偏好、操作流程，这种模式不仅耗时，也容易遗漏关键细节。Skill是一份标准化的操作指导教程，用于规范DevEco Code处理任务时的思考方式、执行步骤、输出格式及注意事项。开发者只需要定义一次，DevEco Code便能在后续的每次对话中自动识别并应用，实现“一次定义，长期稳定复用”。

DevEco Code支持导入Global Skills（全局Skills）和Project Skills（项目Skills）两种。其中，Global Skills支持当前用户在本地所有项目中使用，不可跨设备同步；Project Skills仅适用于当前项目。开发者根据业务需要选择导入对应的Skills。

## Skill的结构

Skill实际是一个包含SKILL.md文件的文件夹，在SKILL.md文件中以自然语言描述技能的名称、触发条件和执行步骤，定义自动化工作流。

SKILL.md文件写作时，严格遵循业界YAML Frontmatter（元数据） + Markdown Body（正文） 的统一规范，以及要确保内容结构清晰、触发词准确、没有错误处理，提升Skill可维护性和可复用性，使Agent能够稳定执行。

**Skill目录结构**

一个Skill中须包含SKILL.md文件，还可以根据实际需求添加其他文件，例如开发指南和API参考资料、可执行代码等。

```txt
<name>/                              # 技能根目录
│
├── SKILL.md                         # 【必填】技能的唯一入口文件
├── references/                      # 【可选】开发指南和API参考资料，帮助工具生成精准内容
│   ├── ref1.md
│   └── ref2.md
├── scripts/                         # 【可选】用于确定性、可靠性要求高或被反复重写的任务的可执行代码
│   └── helper.sh
├── assets/                          # 【可选】生成输出时的引用文件，如PPT模板
│   └── template.txt
└── 其他文件/文件夹                    # 【可选】其他更多文件/文件夹
```

**SKILL.md****文件格式**

```md
---
name:必填，技能名称
description:必填，简要描述这个技能的功能和使用场景
when_to_use:选填
license:选填
metadata:选填
---

# 技能名称

正文指令内容...
```

* SKILL.md命名固定，区分大小写，不支持修改，且SKILL.md文件大小不超过1MB。
* SKILL.md中Frontmatter要求：以“---”开始，以"---"或"..." 结束。
* SKILL.md中name要求：长度不超过128个字符，由字母、数字、点号、中划线、下划线组成，以字母或数字开头。
* SKILL.md中正文要求：必须有一级标题（技能名称），正文指令内容以纯净Markdown格式书写。
* Skill文件夹和压缩包的要求：压缩包的大小不超过100MB，其中文件个数不超过2048个；文件夹或压缩包中均为常规文件（不可为符号链接和设备文件等）；文件夹或压缩包中仅包含一个SKILL.md。

## 操作步骤

1. 点击DevEco Code界面**Menu**中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/zYVy-4rBQ8OVsBNKiYPDpw/zh-cn_image_0000002821823627.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=32BB231B86CC89944CF855185A49C487BC93EF7AC2FB0473BA15E63469BA2616 "点击放大")Skill卡片，或点击菜单栏**File > Setti**n**gs > AI > Skills**（鸿蒙电脑版DevEco Code为**File > Settings > Extensions > AI > Deveco Code Setting > Skills**），进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/EVCWe7OpShKgsQVaMu15cA/zh-cn_image_0000002792863722.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=70400308F2FF080DD97C7DC4795804A2C89C9D3DA003BB2A6FF4768CE3BF5582)
2. 在**Global Skills**或**Project Skills**下，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/lh7jy1YOTR2E1u10y8ASgQ/zh-cn_image_0000002793023678.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED76B919D4A8F9C10D6A0C0C258F6FA7FBD4E3C071E7FEDE7ABD123F1AC0FCA9)导入Skill文件夹或文件夹的压缩包（.zip格式），点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/UcJ73It0Q7mdmztupuNDXw/zh-cn_image_0000002793023688.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=74B1E6953A2EA88E4E8BB42FCBFD985DDB1B074D1C380FBC0E685918F109A0F1)删除。SKILL.md的父目录为技能根目录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/ZqTe6-QXTVWwlkCJ1X7C5Q/zh-cn_image_0000002821823623.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=923A9E532A38C517F301651A6E01A5D8BAE7BAA4EFEC73D84DD2BF48FE99446F "点击放大")
3. 在**Global Skills**和**Project Skills**列表中，显示已导入的技能信息，包括启用状态、技能名称、描述信息（最多显示60字符）。鸿蒙电脑版DevEco Code不支持禁用/启用功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/v99hUhiZTPSvmagWZMw9mA/zh-cn_image_0000002821743623.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C020361113B2EE7D6443D8F485BA0E8798E0EC153F0CB858DDFB5A83EF426C4 "点击放大")
4. 返回DevEco Code，在输入框输入"**/**"可以查看所有的Skills，选择对应Skill后进行问答。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/3g_BRBkDS8mXlhq4jLBedw/zh-cn_image_0000002792863720.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B8AA77DEA437A42E2DF1C8504823D4CB482B9385EA9B0956C5E679407331AEE "点击放大")
