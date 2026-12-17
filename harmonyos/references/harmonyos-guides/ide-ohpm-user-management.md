---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-user-management
title: 用户管理
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 用户管理
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:24+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:a1db4ec4446f8261c3cfe2de907b0cd2f1c8093977bf296cf8bd382dc172417b
---

用户管理页面可以新增用户、编辑用户信息、修改用户类型、重置用户密码，删除用户和搜索用户，页面效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/YTDfJGBcSn-28uaqHutSyA/zh-cn_image_0000002793023460.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B2577365BE6E0543B76B3FB8868D94835EDD92AB543F1885DC58A0A7529B00A "单击放大")

1. 点击“新增”按钮，弹出新增用户面板，输入用户名（必填）、密码（必填）、邮箱（可选）和手机号（可选），新增用户首次登录将强制重置密码。填完用户信息后点击新增即可添加一个新用户，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/CtrGPr5oQXu_Scm_vQbYUg/zh-cn_image_0000002793023464.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B897CBEDC620A07035853BEE712861B88BD94DD61A18DC16896C7AF285150AC "单击放大")
2. ohpm-repo从6.0.1版本开始，新增“编辑用户信息”按钮。

   点击“编辑用户信息”按钮，再点击邮箱或手机号后的勾选框后，即可编辑用户的邮箱或手机号。点击确认修改用户信息，将出现密码输入框，由于管理员修改其他用户的信息是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/q1VVonaqRsimZJy8UPyy7A/zh-cn_image_0000002792863474.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=626DAD97B56CF7A6A500920C2CDD57E96D6EDB5695A2FE8740F9A6143E5FF095 "单击放大")
3. 点击“编辑类型”按钮，弹出编辑用户类型面板，在此面板中可以修改用户类型成管理员或用户。点击确认修改用户类型，将出现密码输入框，由于管理员修改其他用户的类型是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/bvAV4Ks0TnGJPOgz3aqb7w/zh-cn_image_0000002793023468.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D67722A7F35D871A31843965FAFE77CA4FCFCBC2F0BF7C37A01CBE989320F7E "单击放大")
4. 点击“重置密码”按钮，弹出重置用户密码面板，在此面板中可以通过点击生成新密码为用户生成随机新密码，并可通过点击复制图标将新密码复制进剪贴板（只有点击**确定**按钮才会重置密码）。点击确认重置密码，将出现密码输入框，由于管理员对其他用户重置密码是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/2hkCVIK6S8a4OPf5jDJwEw/zh-cn_image_0000002821823393.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=740F48B8F675C807EA81CFC1BAA914A9C10C9F85B2BC61F8251515E9E4497BAE "单击放大")
5. 点击“删除”按钮，弹出删除提示，如果确定删除，需要点击按钮“是”，将出现密码输入框。由于管理员删除用户属于敏感操作，需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/iydEihubS0Sz59gNuzmOnQ/zh-cn_image_0000002792863510.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA071BE49D1D685223EA9598C899FB05C8B60134CF3BE6A63947E19CACE63767 "单击放大")

   当被删除的用户是某个三方包的唯一所有者时，禁止被删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/IHG3eLkcTx-tiny6rwIKIA/zh-cn_image_0000002792863480.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=37DF124CDCB09C8B2610F2BD9671A1A4F78179704DCBAB0157B21E23742D18A8 "单击放大")
6. 点击搜索框，支持指定用户类型（系统管理员/普通用户）和用户名模糊搜索，搜索页面效果如下图所示（以指定用户类型为系统管理员，用户名为admin为例）：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/Atf94TiIROScByrDnV0_6A/zh-cn_image_0000002821823401.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4886330CC4D4FDF4A0EB4DB51A869F3A6C4563EA29B9A293D2FBB9F4295A9A8 "单击放大")
