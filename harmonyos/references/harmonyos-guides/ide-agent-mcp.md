---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-mcp
title: 模型上下文协议（MCP）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 模型上下文协议（MCP）配置
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:56+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:f05195cc1b76a4cbf8efd9fb909677cfd22650a368762a5488393e86d1beea8c
---

## 功能介绍

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持配置模型上下文协议（Model Context Protocol，简称MCP）。MCP是一种开放协议，允许大型语言模型（LLMs）访问自定义的工具和服务，可以通过部署MCP Server并将其集成到自定义智能体中来使用。关于 MCP 的更多信息，请参考 [MCP 官方文档](https://modelcontextprotocol.io/introduction)。

从DevEco Studio 6.1.0 Beta2开始，支持在MCP配置界面添加Node (npx) Path和Python (uvx) Path，以及支持从MCP Market添加MCP工具。

### 使用约束

为保证MCP Server正常启动，需要安装npx和uvx，可在配置MCP工具时在Node (npx) Path和Python (uvx) Path中添加。

* npx：依赖于Node.js，建议使用Node.js的LTS版本。
* uvx：基于Python的快速执行工具，建议安装Python 3.9 以上的版本。

## 操作步骤

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/exB9ynsyRrOTmkyw2pv-3A/zh-cn_image_0000002792862816.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E1E5D27D4D9DA128AEF1BEF779AF47A442A5109CC12989CC9D7BDFE85D6DD85 "单击放大")按钮，或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/BmP2WWPGRhezlqx9YmqBZg/zh-cn_image_0000002792862812.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3CF4B5626CCACB05AAD1900FEBB15DBB699725BD86F8B0FEA66AD6FF6B5A60C)按钮，选择**MCP**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/8Yf5l0xGTLihc6FsEZheUA/zh-cn_image_0000002821822725.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=37C38F3EA09B5D4A1B07D67068862ACA935B9F5601E59E888F24B17F0F13B3E2 "单击放大")
2. 添加MCP工具。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/GMPcsKhnRoSDypekh54lSg/zh-cn_image_0000002821742717.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=095A0362F357DE797611BEE5979C07BAAF9D5F4CABE34E85BE4B8F68354BB43D "单击放大")按钮或**Add Manually**手动添加，点击**MCP Market**或**Add from MCP Market**从MCP Market添加。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/GvzUp2KjQFi4cyCANMrGcw/zh-cn_image_0000002821742725.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=64B8E33EA98C75F20C9F9CE840E000F694FBD1C92876C5881C5EB795F3A816B4 "单击放大")

   * **手动添加**：在编辑框中填写MCP工具的配置信息，填写完成后点击**Add**。

     **说明** 

     MCP Server支持三种通信方式：Stdio、Server-Sent Events (SSE) 和Streamable HTTP。

     Stdio方式支持配置cmd、args和env字段，SSE和Streamable HTTP方式支持配置url字段。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/57eiFLn-QkeLmDs9Fi5Hzg/zh-cn_image_0000002821742727.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=300FD42E59E394BB0E1B06E62A6EA4C082D26E3D8826BC100DE9DF9732241595 "单击放大")
   * **从MCP Market添加**：在搜索框中搜索目标MCP工具，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/DwyGh01oQUma92lD0wjm7g/zh-cn_image_0000002792862820.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C34BF36C263F556FF0D54D222A9E3EED357D6D7A55839566B4834215A5978EF "单击放大")按钮添加。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/UtYlrGCoRnWXJ-U0NiL5ag/zh-cn_image_0000002821742719.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=57D2B25545AC6E4DED550673EF83A48850EBBF9B422707402FF5EA80A31CA642 "单击放大")
3. 在**MCP Tools**列表中，展示所有MCP工具信息，包括名称、连接状态、启用状态。同时，将鼠标悬浮在工具上会显示三个操作按钮：刷新、编辑和删除，方便开发者管理工具。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/quVKkmYrSXyJeLN1e3dLIw/zh-cn_image_0000002793022788.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=63DBAF59064985E6681555402AC1A55DDD2A2BE8CBC8D6F026890B949BF254A7 "单击放大")
   * 名称：MCP工具名称，如time。
   * 连接状态：工具连接状态，包括“成功”、“失败”和“连接中”三种状态。
   * 启用状态：工具是否已启用。
