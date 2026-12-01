---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-mcp
title: 模型上下文协议（MCP）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 模型上下文协议（MCP）配置
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:27+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:f2e47e36b3d04ddffb45e0ab763c14d09839fd93dc1a5838d011a4c64162ab80
---

## 功能介绍

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持配置模型上下文协议（Model Context Protocol，简称MCP）。MCP是一种开放协议，允许大型语言模型（LLMs）访问自定义的工具和服务，可以通过部署MCP Server并将其集成到自定义智能体中来使用。关于 MCP 的更多信息，请参考 [MCP 官方文档](https://modelcontextprotocol.io/introduction)。

从DevEco Studio 6.1.0 Beta2开始，支持在MCP配置界面添加Node (npx) Path和Python (uvx) Path，以及支持从MCP Market添加MCP工具。

### 使用约束

为保证MCP Server正常启动，需要安装npx和uvx，可在配置MCP工具时在Node (npx) Path和Python (uvx) Path中添加。

* npx：依赖于Node.js，建议使用Node.js的LTS版本。
* uvx：基于Python的快速执行工具，建议安装Python 3.9 以上的版本。

## 操作步骤

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/-Mk8TIDnSquyyQlVnruEIw/zh-cn_image_0000002792862816.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=704CF895EA21D8A80FDEF7BDE66A43C88CFB1B91FA529000998904A671E722C3 "点击放大")按钮，或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/Qyx3ckZxT9eDuOJySx7eEw/zh-cn_image_0000002792862812.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FE434FBB193DEEDEE23565901E060EB14C5FCD7F5E93873161963D8AF7A0CCF)按钮，选择**MCP**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/uucms3-ZRyGBvccJ-JXfmw/zh-cn_image_0000002821822725.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F2D72D4640863CC09136F152EA8E20709EF0F253D34D524B17A2E3DD2BE49A0 "点击放大")
2. 添加MCP工具。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/Hcdxkvx2R8iu8pF9uCXjWQ/zh-cn_image_0000002821742717.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A727C7C488584046F9F109A1BD9326A37358356E9FFF0449BA333BED116D114 "点击放大")按钮或**Add Manually**手动添加，点击**MCP Market**或**Add from MCP Market**从MCP Market添加。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/duNVFaCtTviyi-oqWEdEeA/zh-cn_image_0000002821742725.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=C70CE7DD9B510710CE6E2F18C77A73CAE1CE0B0C8C6CDA496374E81F15FA49C2 "点击放大")

   * **手动添加**：在编辑框中填写MCP工具的配置信息，填写完成后点击**Add**。

     **说明** 

     MCP Server支持三种通信方式：Stdio、Server-Sent Events (SSE) 和Streamable HTTP。

     Stdio方式支持配置cmd、args和env字段，SSE和Streamable HTTP方式支持配置url字段。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/ZuUEFfVYQPWq-wOWpjbOjg/zh-cn_image_0000002821742727.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=77976DBDFC1D12003F053E0E6D879C5D7FD75D3287FAA437DE08561FEE20F6C6 "点击放大")
   * **从MCP Market添加**：在搜索框中搜索目标MCP工具，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/hbfxVQM4SN2JUfuW8tKeRw/zh-cn_image_0000002792862820.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1A42B66D316EAA89C4168B934FD48318F5637914769D3A2397106D67027737C "点击放大")按钮添加。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/o8x6TJf_SWi6yyL00T5avg/zh-cn_image_0000002821742719.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B53D5987DD54872E32F385F1375FFCFF0E93337B31F8ABDA13AF2B5B6385F5D "点击放大")
3. 在**MCP Tools**列表中，展示所有MCP工具信息，包括名称、连接状态、启用状态。同时，将鼠标悬浮在工具上会显示三个操作按钮：刷新、编辑和删除，方便开发者管理工具。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/xf7W-ld7QeK776_3NKtTww/zh-cn_image_0000002793022788.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=356B7ACE853A996E1DFD04CF0B07EAD8DA92B123BCB54EA9ADA187E47A8C183F "点击放大")
   * 名称：MCP工具名称，如time。
   * 连接状态：工具连接状态，包括“成功”、“失败”和“连接中”三种状态。
   * 启用状态：工具是否已启用。
