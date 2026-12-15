---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-certification
title: 认证管理
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 认证管理
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:36+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:eec30eeafe7d5c6a38e4a31fc5c6a8797118d59413b2aa43d5cd5b4515ee1282
---

当前ohpm-repo的认证方式有证书认证和AccessToken两种方式：

证书认证：在使用ohpm客户端执行publish，unpublish或dist-tags相关命令时，通过嵌入加密SSH证书进行身份验证。

AccessToken认证：将ohpm-repo生成的AccessToken配置到ohpm客户端配置文件中，实现publish、unpublish、dist-tags、info和install等操作的免密认证。

## 证书认证

使用ohpm发布包时，需要先在配置文件.ohpmrc文件中配置publish\_id和key\_path。publish\_id对应发布码，key\_path对应私钥的地址，其详细发布流程见[使用命令行工具发布](ide-ohpm-repo-quickstart.md#section182904013257)。认证管理主要是管理私钥对应的公钥信息，在用户使用ohpm发布包时进行校验。认证管理页面效果如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/dZZaisFDSM2L1ZMvtP91cg/zh-cn_image_0000002792863614.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E419BBF73D279C72132F77FB5A4FDCA5AE122F1E6F60EFF67122166BDBB9CAEF "单击放大")

1. 点击新增，弹出添加公钥面板，可以添加公钥信息。一个用户最多可以添加十条公钥信息。通过配置不同的公钥信息，可以实现多人共享该用户使用ohpm进行发布包操作。页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/ev7rVMzcSO2mqQeiG2iWSg/zh-cn_image_0000002821823535.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1540A3E4455016538EF20C33FAD1552D38D97F88E6FC11C9EE5F24BBABB0FE3E "单击放大")
2. 点击如何生成公钥，可查看公钥生成的说明，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/vaJhE79_QousoJnlcNC-Kw/zh-cn_image_0000002821823543.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=71F43A38469B8D662E1962D0B682AC671F9CBD8222280B235C940ABBA0F9D179 "单击放大")
3. 点击删除，可以删除已经存在的公钥信息，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/_J3TA29URC2OUKet1uLOWA/zh-cn_image_0000002793023606.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EAAF9A14B4AE41F30685D9CC9ABDC4C3DF8B4397B889CD5AD8152DA2A6476C0 "单击放大")

## AccessToken

AccessToken是ohpm-repo 2.1.0版本新引入的认证机制（需配套使用1.6.0及以上版本的ohpm命令行工具），用户通过ohpm-repo界面生成Token，并将其配置至ohpm客户端配置文件中。在与ohpm-repo交互时，客户端会自动附带Token进行身份验证。

该Token分两种权限等级：只读Token允许执行info和install操作；读写Token除了包含只读权限外，还支持publish，unpublish和dist-tags相关操作。每位用户每种权限类型的Token最多可生成10个，首次生成时系统自动复制到剪贴板，后续不再显示完整Token内容。AccessToken页面效果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/QMMRG7X2QruYL7x_xhsY4g/zh-cn_image_0000002821823529.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2757EF8E2303EC2A4FD0E649EFF5C47F50A23474A56FCB6754646F8F33C73E9A "单击放大")

1. 点击生成只读Token，ohpm-repo将自动生成一个专用于ohpm客户端进行包信息查询（info）和安装包（install）操作的认证Token，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/wXOvplyuR7KTHDYosNVnQg/zh-cn_image_0000002793023590.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8FBB116FC45F840556171DD6218FA709B6B03A1DFDB1D064D92579A69BB9B46 "单击放大")
2. 点击生成读写Token，ohpm-repo将自动生成一个专用于ohpm客户端进行包信息查询（info）、安装包（install）、发布包（publish）、下架包（unpublish）和版本标记（dist-tags）操作的认证Token。页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/dMMAE_CKRZa0ObigT6wU7A/zh-cn_image_0000002821823547.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC9952085C3FA010A63110B5A24782DBAA383A33D5A658E1B6FD689BFEB6FF2B "单击放大")
3. 点击AccessToken指南，随即显示使用教程，指导如何有效使用和配置AccessToken。页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/k3NWqAxwT3WUbiugkgOtjA/zh-cn_image_0000002821743539.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C6C0237531020B4BB739DE0FBB50D42A9316C1E6DB42B638D5ACDF3D508C7E7 "单击放大")
4. 点击删除，删除对应的Token。页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/q1Yv0i7sRzKgsjgEZ1b-tw/zh-cn_image_0000002821823523.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E376609ED0B981B72B66F150A1FAA59FAFEEA1668C9120AA1A443B8AC3F817AE "单击放大")
5. AccessToken的使用：
   1. 通过ohpm-repo页面生成Token。
   2. 将Token配置在ohpm客户端的.ohpmrc配置文件中，配置示例如下所示：

      ```codeblock
      //127.0.0.1:8088/repos/ohpm/:_auth=readWriteToken
      //127.0.0.1:8088/repos/ohpm/:_read_auth=readOnlyToken
      ```

      其中//127.0.0.1:8088/repos/ohpm/是您ohpm-repo的registry地址去除协议名的部分，:\_auth和:\_read\_auth分别代表配置为读写Token或只读Token，readWriteToken和readOnlyToken代表Token具体的值。ohpm客户端执行info、install操作会优先使用只读Token，如果只读Token不存在才会使用读写Token。ohpm客户端执行publish、unpublish和dist-tags操作时只会使用读写Token。每种Token最多配置三条。
