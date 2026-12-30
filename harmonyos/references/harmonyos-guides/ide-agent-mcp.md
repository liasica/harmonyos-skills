---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-mcp
title: 模型上下文协议（MCP）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 模型上下文协议（MCP）配置
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:45+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:2664eeb6cda5f867f59a844eff082ebc582475985baedd552bbce647c461d870
---

## 功能介绍

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持配置模型上下文协议（Model Context Protocol，简称MCP）。MCP是一种开放协议，允许大型语言模型（LLMs）访问自定义的工具和服务，可以通过部署MCP Server并将其集成到自定义智能体中来使用。关于 MCP 的更多信息，请参考 [MCP 官方文档](https://modelcontextprotocol.io/introduction)。

从DevEco Studio 6.1.0 Beta2开始，支持在MCP配置界面添加Node (npx) Path和Python (uvx) Path，以及支持从MCP Market添加MCP工具。

### 使用约束

为保证MCP Server正常启动，需要安装npx和uvx，可在配置MCP工具时在Node (npx) Path和Python (uvx) Path中添加。

* npx：依赖于Node.js，建议使用Node.js的LTS版本。
* uvx：基于Python的快速执行工具，建议安装Python 3.9 以上的版本。

## 操作步骤

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/_1jLgxzBTJKkRzaheN_Nhw/zh-cn_image_0000002792862816.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=E64EE0BFF9A9721493D5945B8608656317A63FA36298753E90BA84A71A039E20 "单击放大")按钮，或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/jNp8HfLjTTihyZC8CvF73w/zh-cn_image_0000002792862812.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=71CC1C3F22C6ACE4383D44BE155C104F21D93EDA211F63FB3849EF8F1D05ABB2)按钮，选择**MCP**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/6q2W8V48R32fxhSCf4wxdg/zh-cn_image_0000002821822725.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=06CB95D3E12525D0D0419685B714A7DE29477617FF7A96C4F4E20EF30C43BA84 "单击放大")
2. 添加MCP工具。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/g3FPNq1BQQuz5Rv2IvmNdw/zh-cn_image_0000002821742717.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCD1A7DAFDEC7D25B19BE218BD5336EE30B8CC6F075769821DEA7E9446973151 "单击放大")按钮或**Add Manually**手动添加，点击**MCP Market**或**Add from MCP Market**从MCP Market添加。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/_vSQ5V9mQzOk8pj61W3zyg/zh-cn_image_0000002821742725.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1E9C121C91EFF11044E3D7E2AFA1B19398049AC94CC4B49BA6C758750570A32 "单击放大")

   * **手动添加**：在编辑框中填写MCP工具的配置信息，填写完成后点击**Add**。

     **说明** 

     MCP Server支持三种通信方式：Stdio、Server-Sent Events (SSE) 和Streamable HTTP。

     Stdio方式支持配置cmd、args和env字段，SSE和Streamable HTTP方式支持配置url字段。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/LX-uZNJoQlGKKEhmvoaGQg/zh-cn_image_0000002821742727.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=077FDC3BBAEFA20007BEFB352FB5A56ED5D43F477FA353EB9F2F0D0BDBC1FEC1 "单击放大")
   * **从MCP Market添加**：在搜索框中搜索目标MCP工具，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/WtQyZOjGQ2KRRzPH5RxYaQ/zh-cn_image_0000002792862820.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9FE49398F8B8B012B160AD2C084DAD4A049A11E891D98A02D5EB1BAD682CF4F "单击放大")按钮添加。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/sta5TvWiRGScF7B7OMvLAA/zh-cn_image_0000002821742719.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFFC981AE61C9509CA62491ECC1A8C7E68D87602280853DD89E2BE3A4220EC5D "单击放大")
3. 在**MCP Tools**列表中，展示所有MCP工具信息，包括名称、连接状态、启用状态。同时，将鼠标悬浮在工具上会显示三个操作按钮：刷新、编辑和删除，方便开发者管理工具。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/L3sVGJ2mT9ucUS4jQ647IQ/zh-cn_image_0000002793022788.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CD4D4141075F4F80C9159E8834B8685A528B2FE8B88A41C76A20C9735A5DE80 "单击放大")
   * 名称：MCP工具名称，如time。
   * 连接状态：工具连接状态，包括“成功”、“失败”和“连接中”三种状态。
   * 启用状态：工具是否已启用。
