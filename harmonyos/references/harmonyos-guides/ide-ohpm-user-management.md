---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-user-management
title: 用户管理
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 用户管理
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:36+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:5a796ae88f19990d1c2b6d617f0c1360121aecc18241fbda20cb52b6cec8b2ec
---

用户管理页面可以新增用户、编辑用户信息、修改用户类型、重置用户密码，删除用户和搜索用户，页面效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/Eo2e3V3JQwqkTVLHpGP7vQ/zh-cn_image_0000002793023460.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EB1C86395B1904B7BF3DA337E95300EA25A1CFB6D697E4BBEF0F7FF8A13D2CD "单击放大")

1. 点击“新增”按钮，弹出新增用户面板，输入用户名（必填）、密码（必填）、邮箱（可选）和手机号（可选），新增用户首次登录将强制重置密码。填完用户信息后点击新增即可添加一个新用户，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/xj9vCRTqSaCNBZ-al944bg/zh-cn_image_0000002793023464.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=95EFAC0AD7603358CE9F3FE1919FAAE56F6F0FE9832F652F010A0ACF83DCE8D6 "单击放大")
2. ohpm-repo从6.0.1版本开始，新增“编辑用户信息”按钮。

   点击“编辑用户信息”按钮，再点击邮箱或手机号后的勾选框后，即可编辑用户的邮箱或手机号。点击确认修改用户信息，将出现密码输入框，由于管理员修改其他用户的信息是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/p0hXbtiESoenlDdKB3cwBw/zh-cn_image_0000002792863474.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B60EFB7CBC7E0A33636A300E6C8F4F4B3249B05E2B7D733990AEF69BB1F3F76 "单击放大")
3. 点击“编辑类型”按钮，弹出编辑用户类型面板，在此面板中可以修改用户类型成管理员或用户。点击确认修改用户类型，将出现密码输入框，由于管理员修改其他用户的类型是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/z6AcC8FtRaa88qCBa2t7Fg/zh-cn_image_0000002793023468.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=5469EAA0333C610CD5B89731D40094289AC3F7D1494A848B8BAF9767F8306C99 "单击放大")
4. 点击“重置密码”按钮，弹出重置用户密码面板，在此面板中可以通过点击生成新密码为用户生成随机新密码，并可通过点击复制图标将新密码复制进剪贴板（只有点击**确定**按钮才会重置密码）。点击确认重置密码，将出现密码输入框，由于管理员对其他用户重置密码是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/VWE3Dke6TH-Xp9jGv8h6vQ/zh-cn_image_0000002821823393.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=8273F677DA80811551873B8E8356B93B03F4E79A8AFC26B500580018AC5E6A28 "单击放大")
5. 点击“删除”按钮，弹出删除提示，如果确定删除，需要点击按钮“是”，将出现密码输入框。由于管理员删除用户属于敏感操作，需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/u1X3qK_iTaGBQegtVQNtvQ/zh-cn_image_0000002792863510.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=90D43A735458170A6C321EC3519E346C0711EE04DFC46677F7BCDD89A4754563 "单击放大")

   当被删除的用户是某个三方包的唯一所有者时，禁止被删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/aQ76i3XjTEqUCrx8CNLgWQ/zh-cn_image_0000002792863480.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF7FD667E7AB444E0A89B6FE8A68BB74A6D8F861C5EBF1C3D539A44B90BF1F37 "单击放大")
6. 点击搜索框，支持指定用户类型（系统管理员/普通用户）和用户名模糊搜索，搜索页面效果如下图所示（以指定用户类型为系统管理员，用户名为admin为例）：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/QMo9ZBjaR9i84fT6kx20hQ/zh-cn_image_0000002821823401.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E713FE085510E9075C0653ECED0D78FDDB870B17B14F63BF44F902686797F83B "单击放大")
