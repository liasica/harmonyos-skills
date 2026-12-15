---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-skills
title: 技能（Skills）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 技能（Skills）配置
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:56+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:918254ae9bd8a6cb11f58371b986ef294d1f98f69b67b1c7655c3e1e64e317f3
---

## 功能介绍

在日常工作中，我们经常需要处理重复性任务，如调整文档结构、撰写周报告等，每次都需要输入格式要求、偏好、操作流程，这种模式不仅耗时，也容易遗漏关键细节。Skills是一份标准化的教程，会指导CodeGenie面对任务时如何思考、遵循什么步骤、输出什么格式、注意事项是什么。开发者只需要定义一次，CodeGenie便能在后续的每次对话中自动识别并应用，实现“一次定义，长期稳定复用”效果。

Skills实际是一个包含SKILL.md文件（区分大小写）的文件夹，在SKILL.md文件中以自然语言描述技能的名称、触发条件和执行步骤，让开发者能快速定义自动化工作流。SKILL.md文件写作时，严格遵循业界YAML Frontmatter（元数据） + Markdown Body（正文） 的统一规范，以及要确保内容结构清晰、触发词准确、没有错误处理，提升Skills可维护性和可复用性，使Agent能够稳定执行。

从DevEco Studio 6.1.0 Release（6.1.0.830）版本开始，CodeGenie支持导入Global Skills（全局技能）和Project Skills（项目技能）两种。其中，Global Skills支持当前用户在本地所有项目中使用，不可跨设备同步；Project Skills适用于当前项目。开发者根据业务需要导入对应的Skills。

### 使用约束

* 当前自定义Agent和HarmonyOS Act智能体支持使用Skills。
* SKILL.md中name的要求：长度不超过64个字符，由小写字母，数字、中划线组成，不能以-开头或结尾，不能包含连续的-，与所在文件夹命名一致。
* SKILL.md中description的要求：长度不超过1024个字符。
* SKILL.md中正文指令的要求：长度不超过32768个字符。
* SKILL.md所在文件夹的要求：大小不超过100MB。

## 操作步骤

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/3-KEEMmtTiyNQQlMke_sKw/zh-cn_image_0000002792863570.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=62F699ACC2717A7BD0BE3E1F9E1EE70AD11F117CD515A6FF8CE575380D0C3C7D "单击放大")按钮，或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/fmzFVjIMQNWJAFLtDr8tdA/zh-cn_image_0000002821743467.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A0F7098496C3C0560274445D967454F6300B4B0413901BECDB236FD7F96A849)按钮，选择**Skills**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/Np_h_tD0RfioEFvrsszGuQ/zh-cn_image_0000002821823483.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2733434DC9313E94E11581AFA1F202A4B6FE00475C17569A07602E6BC580968 "单击放大")
2. 在**Global Skills**或**Project Skills**下，首次导入时，点击**Import**导入技能文件；若已存在技能文件，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/55V0zLy-TM-R5LlKFg__yg/zh-cn_image_0000002792863562.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B923F37E0E2979671E098C10866604A05160CE030A805F1A60B9647B4D83B9F "单击放大")按钮进行导入。

   **说明** 

   * 若选择的文件夹中存在SKILL.md，则作为单个skill导入。
   * 若选择的文件夹中不存在SKILL.md，则遍历下一级文件夹，检查下一级文件夹中是否包含SKILL.md，遍历到的SKILL.md将作为skill导入。若下一级文件夹遍历出多个SKILL.md，将批量导入。仅支持遍历所选择文件夹的下一级，不支持更深层级的遍历。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/4oZPN_Q5Qrq3ovXVmSqcOA/zh-cn_image_0000002821743479.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B04E536EC6C7D50F426C8F34E547C4AD49B72C96A27B98783045F4DFE4243D1 "单击放大")
3. 在**Global Skills**和**Project Skills**列表中，显示已导入的技能信息，包括技能名称（如openharmony-build）、描述信息、启用状态。同时，将鼠标悬浮在技能信息上会显示编辑和删除的操作按钮，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/IyTmjLfxSCKTt2CTomNWsQ/zh-cn_image_0000002821823477.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D34CE6029FC8C1C23284B50F3EF5255166FEFEBFFCB5AB54EBD366895667179)可在代码编辑区打开SKILL.md文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/JP3zr3k5QtmMbsfa5yb67Q/zh-cn_image_0000002793023528.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9E3E8790AF61242C36A74927D0F2E1547DFEC39E8E951C36CA2740E967F6012 "单击放大")
4. 返回CodeGenie对话框调用Skills，在对话框输入时需要带有技能的name（如openharmony-build）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/lVHg5rJ3TIyHAS9EHS_znA/zh-cn_image_0000002821743471.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B9250811A7D04503856362D3801E1725ADB0925C4B0E124B76D4CF4E4DC89D7)
