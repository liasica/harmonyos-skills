---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/graphics-accelerate-launch-prepare
title: 开发准备
breadcrumb: 指南 > 图形 > Graphics Accelerate Kit（图形加速服务） > 游戏启动加速服务 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:25+08:00
doc_updated_at: 2026-06-16
content_hash: sha256:4c2545ffe7f25fe59d53083624711d948d42c69309141e1660a616105a001074
---

请先参考[应用开发准备](application-dev-overview.md)完成基本准备工作，再继续以下开发准备项。

## 申请游戏启动加速服务开放能力

基于安全考虑，系统侧对游戏启动加速服务功能做了权限保护处理，使用相关接口开发者需先提交“游戏启动加速服务”能力开关的申请，在申请通过后，再使用该能力开关。

### 审核规则

1. 仅对游戏类应用开放。
2. 游戏冷启动时长需大于5秒。

### 申请步骤

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请游戏启动加速服务功能的应用。
3. 进入“项目设置 > 开放能力管理”页面。
4. 点击“游戏启动加速服务”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/oeR1TDccS7m75E8yIn2JdA/zh-cn_image_0000002838484619.png?HW-CC-KV=V1&HW-CC-Date=20261218T232824Z&HW-CC-Expire=31536000000&HW-CC-Sign=C031AB216CD4D2FD9C7C0AE6DDC993A3FA32F506EECBDCEB0996AD4BB2354813)
5. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/3Rc0k7ZxT32lxps-MyKFWQ/zh-cn_image_0000002810364692.png?HW-CC-KV=V1&HW-CC-Date=20261218T232824Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DAB8548D265301E06D5F3FE1DF158914B53D3BD0C4EEB9DFD2E25C38933FCC7)

   返回“开放能力管理”页面，申请状态显示“审核中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/fbqEQN8eStqgZjikrtqZlQ/zh-cn_image_0000002838524589.png?HW-CC-KV=V1&HW-CC-Date=20261218T232824Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA7CAE5216D0ADF0FBCDA7D39D84DC59CA9B0D78C8A67B6508AD07B4B1CEEF25)

   申请通过后，互动中心会发送通知给您，同时申请状态显示“已通过”，至此，应用已成功开启游戏启动加速服务开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/WF8BrhI5TaWpxe2b2IMGoQ/zh-cn_image_0000002810524688.png?HW-CC-KV=V1&HW-CC-Date=20261218T232824Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D282B8DD9504F212F43EF3E13DF91CC32A72B6D93A69CF60899BE73F532E1B3)
