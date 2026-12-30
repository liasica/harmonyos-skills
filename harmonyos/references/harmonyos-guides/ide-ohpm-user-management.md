---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-user-management
title: 用户管理
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 用户管理
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:26+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:8119b805bec43376451b1adb2ea0ca215044d581dd13ae247e4c15776237be88
---

用户管理页面可以新增用户、编辑用户信息、修改用户类型、重置用户密码，删除用户和搜索用户，页面效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/u2hd0XIkT_-IdB774aW0rw/zh-cn_image_0000002793023460.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=D30241EF1709135F16695C0B2F5AB760D1783A547FA1640D4489E774172CAD46 "单击放大")

1. 点击“新增”按钮，弹出新增用户面板，输入用户名（必填）、密码（必填）、邮箱（可选）和手机号（可选），新增用户首次登录将强制重置密码。填完用户信息后点击新增即可添加一个新用户，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/QyENkf3WSOabTHaKAlC4mg/zh-cn_image_0000002793023464.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C4D19095399918B7FF001C19A129393E8E66D39110D1906D266B6D5CB3AC044 "单击放大")
2. ohpm-repo从6.0.1版本开始，新增“编辑用户信息”按钮。

   点击“编辑用户信息”按钮，再点击邮箱或手机号后的勾选框后，即可编辑用户的邮箱或手机号。点击确认修改用户信息，将出现密码输入框，由于管理员修改其他用户的信息是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/3mfndhKWSB6LIHZmwdii9A/zh-cn_image_0000002792863474.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=F37A58F02543B2609725D70CFF0456394E5D7A3D7FA205B54AB82EF3175FEF67 "单击放大")
3. 点击“编辑类型”按钮，弹出编辑用户类型面板，在此面板中可以修改用户类型成管理员或用户。点击确认修改用户类型，将出现密码输入框，由于管理员修改其他用户的类型是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/Xbz91USsTYqR1YYlsZk8cw/zh-cn_image_0000002793023468.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=72167DAC7E02A8EE3B1E531E53BEA7866E60B03C1FC4A525F296DBA3D90D140E "单击放大")
4. 点击“重置密码”按钮，弹出重置用户密码面板，在此面板中可以通过点击生成新密码为用户生成随机新密码，并可通过点击复制图标将新密码复制进剪贴板（只有点击**确定**按钮才会重置密码）。点击确认重置密码，将出现密码输入框，由于管理员对其他用户重置密码是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/XTb3dBpjTV-3Nm7LCHUb4g/zh-cn_image_0000002821823393.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD45F03AEF1B2EF20AAEF9BD066EB037C8A3CF42E2AB49E88D6CEB683BE94572 "单击放大")
5. 点击“删除”按钮，弹出删除提示，如果确定删除，需要点击按钮“是”，将出现密码输入框。由于管理员删除用户属于敏感操作，需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/czkNuQ4gRXGKExUC7NBkyQ/zh-cn_image_0000002792863510.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D8D996B610CCDA8D592EB4D1B060779E05C0C1BCD9FAD4FDA48D09707D5F862 "单击放大")

   当被删除的用户是某个三方包的唯一所有者时，禁止被删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/_NGEiLnVTGmrX5iMm6nUkQ/zh-cn_image_0000002792863480.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=93885D9D8F625C39F0167F728B14522B232F4CA7471C35167B51DA3504173952 "单击放大")
6. 点击搜索框，支持指定用户类型（系统管理员/普通用户）和用户名模糊搜索，搜索页面效果如下图所示（以指定用户类型为系统管理员，用户名为admin为例）：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/_5Rk410ERuOUts_J8kt36A/zh-cn_image_0000002821823401.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7A0883212D66D1330A7CE1D86FB0D6BA67C0F9DD7C011A42182D29B7B3023C7 "单击放大")
