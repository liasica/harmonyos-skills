---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-user-management
title: 用户管理
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 用户管理
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:35+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:af89d663fee4d208332a9fc0bb84b1e176671b454eacb8fa64eaa38f75afeaa9
---

用户管理页面可以新增用户、编辑用户信息、修改用户类型、重置用户密码，删除用户和搜索用户，页面效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/Phj8kXJhSnCWMRohGzRdjg/zh-cn_image_0000002810589912.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA035CD7E01CCFC606455B102C494202B3459CD35285A54541B73588162C4614 "单击放大")

1. 点击“新增”按钮，弹出新增用户面板，输入用户名（必填）、密码（必填）、邮箱（可选）和手机号（可选），新增用户首次登录将强制重置密码。填完用户信息后点击新增即可添加一个新用户，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/zM6PAnuLTqOsSSA9CCkcOQ/zh-cn_image_0000002838589819.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=3556B65E1EA1A9A38C9097ECF62EEB0F7FA1779432F60C86D0A301E169F41193 "单击放大")
2. ohpm-repo从6.0.1版本开始，新增“编辑用户信息”按钮。

   点击“编辑用户信息”按钮，再点击邮箱或手机号后的勾选框后，即可编辑用户的邮箱或手机号。点击确认修改用户信息，将出现密码输入框，由于管理员修改其他用户的信息是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/B3OhRFtcSA2iODJ6vtHKVA/zh-cn_image_0000002838709835.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=2906889E1DC31ECB2E1D05B77154D544D6E34120F2E680BC93486D3ADA409D93 "单击放大")
3. 点击“编辑类型”按钮，弹出编辑用户类型面板，在此面板中可以修改用户类型成管理员或用户。点击确认修改用户类型，将出现密码输入框，由于管理员修改其他用户的类型是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/o8o9_DJDQdmdZ3QS83AeaQ/zh-cn_image_0000002838589813.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3DF9906383CFE4051188190C6590736F53C042B43C43EFC5EB94F3988F65368 "单击放大")
4. 点击“重置密码”按钮，弹出重置用户密码面板，在此面板中可以通过点击生成新密码为用户生成随机新密码，并可通过点击复制图标将新密码复制进剪贴板（只有点击**确定**按钮才会重置密码）。点击确认重置密码，将出现密码输入框，由于管理员对其他用户重置密码是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/MpzQINM_T7mQYJTTXP06jg/zh-cn_image_0000002810589900.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F5989FACDD48998C9CE9F4265B21D454344E87432DB4C80DA9C33782354D44A "单击放大")
5. 点击“删除”按钮，弹出删除提示，如果确定删除，需要点击按钮“是”，将出现密码输入框。由于管理员删除用户属于敏感操作，需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/mBUDjgAXRjCorO3KUIjnvA/zh-cn_image_0000002838709829.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE076CAF56E67F3A4D90BDA023787A94A3D8CABA97372CC6D30F47858EE18B07 "单击放大")

   当被删除的用户是某个三方包的唯一所有者时，禁止被删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/9ttdeve2SK69YOHssNbvHA/zh-cn_image_0000002810429922.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=62C5E7FEB269EFBDA2A6160F6D9F3C64FC1F16890473D772E7867EEE95A2C798 "单击放大")
6. 点击搜索框，支持指定用户类型（系统管理员/普通用户）和用户名模糊搜索，搜索页面效果如下图所示（以指定用户类型为系统管理员，用户名为admin为例）：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/UY_Rn673Q9KpWDilqzg_9Q/zh-cn_image_0000002810429916.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E56A6ABA4202956AF1FAFFF0A4016C370FB0E4FA57C8CD89CBE85E8ADEADA45 "单击放大")
