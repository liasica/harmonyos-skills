---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-user-management
title: 用户管理
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 用户管理
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:36+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:1860738fd3b9ed36d642c7c5bf91342606b3ee5764fe29e45fa07e74fddc2d68
---

用户管理页面可以新增用户、编辑用户信息、修改用户类型、重置用户密码，删除用户和搜索用户，页面效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/OeN79QF7TVeTfXPMQKho-g/zh-cn_image_0000002793023460.png?HW-CC-KV=V1&HW-CC-Date=20261210T084736Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAC72B3E4E5C10237DA151807F9BA58F5AAE7560FFB9DD42C643542D34DBE5D9 "单击放大")

1. 点击“新增”按钮，弹出新增用户面板，输入用户名（必填）、密码（必填）、邮箱（可选）和手机号（可选），新增用户首次登录将强制重置密码。填完用户信息后点击新增即可添加一个新用户，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/sGnO8j-nT6SvZ2j5xSDd5A/zh-cn_image_0000002793023464.png?HW-CC-KV=V1&HW-CC-Date=20261210T084736Z&HW-CC-Expire=31536000000&HW-CC-Sign=526B55A52C3DA96F17BD7E53CFCA651C025CC536760FF6F64F8D78C43FCA20DC "单击放大")
2. ohpm-repo从6.0.1版本开始，新增“编辑用户信息”按钮。

   点击“编辑用户信息”按钮，再点击邮箱或手机号后的勾选框后，即可编辑用户的邮箱或手机号。点击确认修改用户信息，将出现密码输入框，由于管理员修改其他用户的信息是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/9eB__YIXTL-34sNw9L1jJg/zh-cn_image_0000002792863474.png?HW-CC-KV=V1&HW-CC-Date=20261210T084736Z&HW-CC-Expire=31536000000&HW-CC-Sign=8256845114261735DF18FF589169E0DB255132B127247FE5731AB810D6372EB1 "单击放大")
3. 点击“编辑类型”按钮，弹出编辑用户类型面板，在此面板中可以修改用户类型成管理员或用户。点击确认修改用户类型，将出现密码输入框，由于管理员修改其他用户的类型是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/22YE04eHSi6ii-CyPRnozA/zh-cn_image_0000002793023468.png?HW-CC-KV=V1&HW-CC-Date=20261210T084736Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7AF7EB5373371435FB32088E11070542C871941EA7BE563B33E0B7FA32C00E9 "单击放大")
4. 点击“重置密码”按钮，弹出重置用户密码面板，在此面板中可以通过点击生成新密码为用户生成随机新密码，并可通过点击复制图标将新密码复制进剪贴板（只有点击**确定**按钮才会重置密码）。点击确认重置密码，将出现密码输入框，由于管理员对其他用户重置密码是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/8ha8ecCMQe6SCzdwCoHiuQ/zh-cn_image_0000002821823393.png?HW-CC-KV=V1&HW-CC-Date=20261210T084736Z&HW-CC-Expire=31536000000&HW-CC-Sign=09248F7EFAABB51C0ABF18C3FFD68887207674B7B0FD6857EB00FCA0942FD5E5 "单击放大")
5. 点击“删除”按钮，弹出删除提示，如果确定删除，需要点击按钮“是”，将出现密码输入框。由于管理员删除用户属于敏感操作，需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/hhfUO-YYSAiYeo7bgjxR9Q/zh-cn_image_0000002792863510.png?HW-CC-KV=V1&HW-CC-Date=20261210T084736Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EF3B83C84671BB18B4D10F2D8F0C0DC1E46258D8721D479E09E57096D6AF400 "单击放大")

   当被删除的用户是某个三方包的唯一所有者时，禁止被删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/-nlPe-1SSjSpYjrb4Ar7Sw/zh-cn_image_0000002792863480.png?HW-CC-KV=V1&HW-CC-Date=20261210T084736Z&HW-CC-Expire=31536000000&HW-CC-Sign=E58C956AF5782CC4506CE8035FFEBCC1A710CF57BE0B8F1C5A269B8D08601EC7 "单击放大")
6. 点击搜索框，支持指定用户类型（系统管理员/普通用户）和用户名模糊搜索，搜索页面效果如下图所示（以指定用户类型为系统管理员，用户名为admin为例）：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/0CbIiNihRU66MFvnF6FBGA/zh-cn_image_0000002821823401.png?HW-CC-KV=V1&HW-CC-Date=20261210T084736Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AB80D0C189084276CF407718A146088C4B55E2B81150DE97DCF3C3257C73BDF "单击放大")
