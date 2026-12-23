---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-mcp
title: 模型上下文协议（MCP）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 模型上下文协议（MCP）配置
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:51+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:0226e1dea8a2ce70ccad3fc24ed19df29c840a3bac3c9a39392a56b49f059ec7
---

## 功能介绍

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持配置模型上下文协议（Model Context Protocol，简称MCP）。MCP是一种开放协议，允许大型语言模型（LLMs）访问自定义的工具和服务，可以通过部署MCP Server并将其集成到自定义智能体中来使用。关于 MCP 的更多信息，请参考 [MCP 官方文档](https://modelcontextprotocol.io/introduction)。

从DevEco Studio 6.1.0 Beta2开始，支持在MCP配置界面添加Node (npx) Path和Python (uvx) Path，以及支持从MCP Market添加MCP工具。

### 使用约束

为保证MCP Server正常启动，需要安装npx和uvx，可在配置MCP工具时在Node (npx) Path和Python (uvx) Path中添加。

* npx：依赖于Node.js，建议使用Node.js的LTS版本。
* uvx：基于Python的快速执行工具，建议安装Python 3.9 以上的版本。

## 操作步骤

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/7VVSRtxSRRWBsTkupoC_dQ/zh-cn_image_0000002838591571.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=0144DBB06A567B91836C1BBB69AB6367E8CD14BB7BA3156B3852F0856D84EBC7 "单击放大")按钮，或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/vaEqUfsSTWS-zNaox-V8NA/zh-cn_image_0000002810431664.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=08910050028668469790519E50EC5913393656995A349C0A912F5CF242A2DA8C)按钮，选择**MCP**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/MsiGDJbeT32b2kho16eF-g/zh-cn_image_0000002838711583.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE8A7AE31558752DF621BC1604FC8DB9C9B64A836A688F44BC246581893AE8FC "单击放大")
2. 添加MCP工具。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/kM8ENHKwRKSib9XO2Tq5ig/zh-cn_image_0000002810431666.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1705C9BBEB30FE44BD052A2385771798541CE4466E28BEAE9D3ADFB80620CF6 "单击放大")按钮或**Add Manually**手动添加，点击**MCP Market**或**Add from MCP Market**从MCP Market添加。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/PA0SAg0dSP6gJI6y7Rn8dA/zh-cn_image_0000002838591575.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C65F92E9E2F6B8C58BC8572850DF789F7C703FBD6DBEAF14D07CF23629514C8 "单击放大")

   * **手动添加**：在编辑框中填写MCP工具的配置信息，填写完成后点击**Add**。

     **说明** 

     MCP Server支持三种通信方式：Stdio、Server-Sent Events (SSE) 和Streamable HTTP。

     Stdio方式支持配置cmd、args和env字段，SSE和Streamable HTTP方式支持配置url字段。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/D4-BbiA5S3eXY3o50l6yHA/zh-cn_image_0000002838711595.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=879C134C334E3993B1BCB450D32AB6FFC5C7145F655939C08EF6774AEC16A8FB "单击放大")
   * **从MCP Market添加**：在搜索框中搜索目标MCP工具，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/5ceAGceaRE-nmEigBrZqQA/zh-cn_image_0000002838591577.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B946D8357785B592781621242B46744F0496249DA73B962DCE698FC822C7912 "单击放大")按钮添加。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/2hXfaseMSyelmM2XPHMPSA/zh-cn_image_0000002810591648.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3E5CE29E2695C35FEFBBCAFFCDD892299CA62AC95047367FE20454FE2AC2743 "单击放大")
3. 在**MCP Tools**列表中，展示所有MCP工具信息，包括名称、连接状态、启用状态。同时，将鼠标悬浮在工具上会显示三个操作按钮：刷新、编辑和删除，方便开发者管理工具。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/pk1EdBNzS1maeUPUcu9a-Q/zh-cn_image_0000002810431660.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4DBEFDED6204274FE3D5446D73838CDB760454C5FE1E8004C710AB0A991A3B1 "单击放大")
   * 名称：MCP工具名称，如time。
   * 连接状态：工具连接状态，包括“成功”、“失败”和“连接中”三种状态。
   * 启用状态：工具是否已启用。
