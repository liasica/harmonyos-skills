---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-user-management
title: 用户管理
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 用户管理
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:07+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:b1bfa30d9f842e67597770e05fe613e4e827c321d24e6840904447886c07b642
---

用户管理页面可以新增用户、编辑用户信息、修改用户类型、重置用户密码，删除用户和搜索用户，页面效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/wwsxYqC8SA-Ds5FWQe6Fyw/zh-cn_image_0000002793023460.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D523A755B7CEFB01E432A4B14AF8580B1709055ACDFD1A6E21F6CAD93331799 "单击放大")

1. 点击“新增”按钮，弹出新增用户面板，输入用户名（必填）、密码（必填）、邮箱（可选）和手机号（可选），新增用户首次登录将强制重置密码。填完用户信息后点击新增即可添加一个新用户，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/y2kGu1t0RKm46SWu0GA_jg/zh-cn_image_0000002793023464.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=45BE953B3B662DB656364FD49DE5B83C6A3905FB4E03AD0D4B85375CC4CAD3FA "单击放大")
2. ohpm-repo从6.0.1版本开始，新增“编辑用户信息”按钮。

   点击“编辑用户信息”按钮，再点击邮箱或手机号后的勾选框后，即可编辑用户的邮箱或手机号。点击确认修改用户信息，将出现密码输入框，由于管理员修改其他用户的信息是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/6114VFSURYKnPaxj4qTWoA/zh-cn_image_0000002792863474.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=E889BCA245D2E59CA747F3E333F4D5308776C3B5B2E27685AAD7B0F60D32FB90 "单击放大")
3. 点击“编辑类型”按钮，弹出编辑用户类型面板，在此面板中可以修改用户类型成管理员或用户。点击确认修改用户类型，将出现密码输入框，由于管理员修改其他用户的类型是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/fCB7wUUqR5Sdk5U-PfMHUg/zh-cn_image_0000002793023468.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=E095C6924C50E88C530415E711665D2687B2F0192BBF710B566DEF4E6D295260 "单击放大")
4. 点击“重置密码”按钮，弹出重置用户密码面板，在此面板中可以通过点击生成新密码为用户生成随机新密码，并可通过点击复制图标将新密码复制进剪贴板（只有点击**确定**按钮才会重置密码）。点击确认重置密码，将出现密码输入框，由于管理员对其他用户重置密码是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/qK8V6JafSRG1G3XQVwjP2A/zh-cn_image_0000002821823393.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC980FCF73A53891A221D36D1D0288384F67F35FAED45955CB3753680234839E "单击放大")
5. 点击“删除”按钮，弹出删除提示，如果确定删除，需要点击按钮“是”，将出现密码输入框。由于管理员删除用户属于敏感操作，需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/CWcNsOMYSU-kIQxKZXqguQ/zh-cn_image_0000002792863510.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=C551BC0B3BC0E0E5C4319281BDEE70417E5B0D4F593B017C2CD71D03B064B92D "单击放大")

   当被删除的用户是某个三方包的唯一所有者时，禁止被删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/DO8FW-rnQL2e7-zJvDxkqw/zh-cn_image_0000002792863480.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F578DFC52FB5F7FED120C43E3D43ACAEABBB72EAA095BC874AFE13E7A07EC4B "单击放大")
6. 点击搜索框，支持指定用户类型（系统管理员/普通用户）和用户名模糊搜索，搜索页面效果如下图所示（以指定用户类型为系统管理员，用户名为admin为例）：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/hrQc6cKGRW2X2GOe5_Qwvw/zh-cn_image_0000002821823401.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=01B5D77AEF7517A1F896D8FF612E842379B5D2583C58342E4B7C91BFA07B5CF8 "单击放大")
