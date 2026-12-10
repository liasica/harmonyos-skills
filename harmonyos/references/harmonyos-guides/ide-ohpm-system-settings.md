---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-system-settings
title: 系统设置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 系统设置
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:36+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:3ccbb8c1a3c16a3628994bb88606fbcae1464f8841976c68f629897f49e64e23
---

系统设置是ohpm-repo系统层面的管理，当前支持"oh-package.json5检查规则"和"系统安全"两大功能。

## oh-package.json5检查规则

oh-package.json5检查规则是ohpm-repo对上传包的oh-package.json5文件进行校验的规则管理。当前主要针对category，repository和name三个字段设定规则。

**category白名单：**若其为空，系统将不会对category字段进行校验。若配置了值，则category字段的值就必须存在于白名单中。

**repository是否必填**：决定repository字段在oh-package.json5文件中是否必须存在。如果设置为是，那么在上传包时，oh-package.json5文件中就必须包含repository字段。

**name****字段是否必须包含组织名**：oh-package.json5文件中name字段是否必须包含组织名，如果设置为是，则上传包时，name字段必须包含组织名，无组织包名将会上传失败。

页面效果如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/8c_PLxrxR8Gxc4-Jmg0N2g/zh-cn_image_0000002793023560.png?HW-CC-KV=V1&HW-CC-Date=20261210T084736Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2CFE89E6A67C64C8A51F2954C6B0ECC5C38BD01467E2E9158F6C4850CC98676 "单击放大")

## 系统安全

系统安全页面中有两部分配置项：重置系统密钥和配置是否支持匿名访问。页面效果如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/Wci1WhhJQH2GRNkO26gQNw/zh-cn_image_0000002792863584.png?HW-CC-KV=V1&HW-CC-Date=20261210T084736Z&HW-CC-Expire=31536000000&HW-CC-Sign=6393A25E960D911C0626DA12255BB27502BBA50EE424F19B0F4E575EF9AED136 "单击放大")

1. 重置系统密钥

   系统密钥用于重新加密ohpm-repo服务中用户上传的公钥和uplinks的网络代理口令信息。多实例部署ohpm-repo时不支持重置系统密钥。点击重置系统密钥，将出现重置提示，如果确定重置，需要点击按钮“是”，将出现密码输入框，由于重置系统密钥是敏感操作，故需要输入当前登录账户的密码进行再次认证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/sQSJNalRTdy35GYBXo63Yg/zh-cn_image_0000002821823499.png?HW-CC-KV=V1&HW-CC-Date=20261210T084736Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E97A4A60EBAAB94156EC06A3C249ADD5C1B419B77832B53C1A1B1488C39CE9F "单击放大")
2. ohpm-repo匿名访问配置

   ohpm-repo从5.0.5版本开始，支持配置匿名访问功能。默认情况下，ohpm-repo支持匿名访问。如果需要配置不支持匿名访问，需要点击按钮“否”后提交，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/wuhJRlgaSqSAaIx1fJC82A/zh-cn_image_0000002821823497.png?HW-CC-KV=V1&HW-CC-Date=20261210T084736Z&HW-CC-Expire=31536000000&HW-CC-Sign=C36969A27169158C7DC72DCAE98C4B14DFD05BBD9C99D1DE7CBF0D593E031299 "单击放大")

   * 当配置禁用匿名访问后，用户未登录状态下，不能够访问ohpm-repo管理界面首页中的包列表页面和包详情页面，只有登录后才能正常访问；首页也不能注册用户，只有登录选项。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/RLWyQb2DRBK0erJAD-OH1g/zh-cn_image_0000002793023556.png?HW-CC-KV=V1&HW-CC-Date=20261210T084736Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5097FD85472C6C72B8205066FD39595FA347637EE317275A6DC24932AFA721C "单击放大")
   * 配置禁用匿名访问后，当没有在.ohpmrc文件中正确配置AccessToken认证信息时，ohpm没有权限执行需要读权限的install，info和update命令。必须在.ohpmrc文件中正确配置读写/只读AccessToken认证信息。
   * 配置禁用匿名访问后，如果使用ohpm-repo5.0.5版本以前的[认证插件](ide-custom-auth-plugin.md)模板，必须升级认证插件内容，额外添加方法authWithReadOnly，实现只读AccessToken认证方法。
