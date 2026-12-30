---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-certification
title: 认证管理
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 认证管理
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:26+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:b52aefea7dff7f65fa2366ed51400641fbc09089890b1ab664eaccfb2100a765
---

当前ohpm-repo的认证方式有证书认证和AccessToken两种方式：

证书认证：在使用ohpm客户端执行publish，unpublish或dist-tags相关命令时，通过嵌入加密SSH证书进行身份验证。

AccessToken认证：将ohpm-repo生成的AccessToken配置到ohpm客户端配置文件中，实现publish、unpublish、dist-tags、info和install等操作的免密认证。

## 证书认证

使用ohpm发布包时，需要先在配置文件.ohpmrc文件中配置publish\_id和key\_path。publish\_id对应发布码，key\_path对应私钥的地址，其详细发布流程见[使用命令行工具发布](ide-ohpm-repo-quickstart.md#section182904013257)。认证管理主要是管理私钥对应的公钥信息，在用户使用ohpm发布包时进行校验。认证管理页面效果如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/BjMHGTx0S660Od01jzNGYg/zh-cn_image_0000002792863614.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=650231ED5A140473D382D92E455D1B1FBE6AAD41799B39FD841CE914CEA1A838 "单击放大")

1. 点击新增，弹出添加公钥面板，可以添加公钥信息。一个用户最多可以添加十条公钥信息。通过配置不同的公钥信息，可以实现多人共享该用户使用ohpm进行发布包操作。页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/NOT9clsrQoWfP_MF5HMJdg/zh-cn_image_0000002821823535.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0C1DF75D88BA9DC6FDA1A042DDBA49DF0E24ABF1BA35D17F5CB3854B3AC9C54 "单击放大")
2. 点击如何生成公钥，可查看公钥生成的说明，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/Rn-p1r20QiGdXlLhGElzEw/zh-cn_image_0000002821823543.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=79C375D4226E9CFFEAC5604C634F2A3C13D8AB10356B92A4A52AE6AFB0B31B03 "单击放大")
3. 点击删除，可以删除已经存在的公钥信息，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/bh2-klv9Q-mIdJQ49U7CJg/zh-cn_image_0000002793023606.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=C12F8D9CE78AAD1FE8931544681951C5A1F467BFCD5AEC9BB63C456AE64044BA "单击放大")

## AccessToken

AccessToken是ohpm-repo 2.1.0版本新引入的认证机制（需配套使用1.6.0及以上版本的ohpm命令行工具），用户通过ohpm-repo界面生成Token，并将其配置至ohpm客户端配置文件中。在与ohpm-repo交互时，客户端会自动附带Token进行身份验证。

该Token分两种权限等级：只读Token允许执行info和install操作；读写Token除了包含只读权限外，还支持publish，unpublish和dist-tags相关操作。每位用户每种权限类型的Token最多可生成10个，首次生成时系统自动复制到剪贴板，后续不再显示完整Token内容。AccessToken页面效果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/uQsqhxoLRUi0d0xDvyLUNQ/zh-cn_image_0000002821823529.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=16E21509FF72E44A09C741A5A984DE2C981764F4B30F7D1CB1FB08400A390434 "单击放大")

1. 点击生成只读Token，ohpm-repo将自动生成一个专用于ohpm客户端进行包信息查询（info）和安装包（install）操作的认证Token，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/zc3RjhlCRZaXF-uPmTYphA/zh-cn_image_0000002793023590.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DC47B97E8B85E1EBA2E6F5D455538D40EA4A7BD72D6A521260B27E9B243E831 "单击放大")
2. 点击生成读写Token，ohpm-repo将自动生成一个专用于ohpm客户端进行包信息查询（info）、安装包（install）、发布包（publish）、下架包（unpublish）和版本标记（dist-tags）操作的认证Token。页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/w5cRoM2wSFuqCfOaBXW9cQ/zh-cn_image_0000002821823547.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=B734F6084F8D68726B6F89545B0A93FBADF9397CF5D37FC917CB97A134D0B96D "单击放大")
3. 点击AccessToken指南，随即显示使用教程，指导如何有效使用和配置AccessToken。页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/mvNZ9zG8T6qyI3zWIF2xcA/zh-cn_image_0000002821743539.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=B41C67A02A3DB4E914505234F2745D2DDA72D13E0410F96397DFCCA6F4F4FE7E "单击放大")
4. 点击删除，删除对应的Token。页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/LPdqQlGOR3Krc58Snc0l5A/zh-cn_image_0000002821823523.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=5655DED33997576BB3E682D884ED8C4C896FEDFD21FD079ADCC2D74F735CE772 "单击放大")
5. AccessToken的使用：
   1. 通过ohpm-repo页面生成Token。
   2. 将Token配置在ohpm客户端的.ohpmrc配置文件中，配置示例如下所示：

      ```codeblock
      //127.0.0.1:8088/repos/ohpm/:_auth=readWriteToken
      //127.0.0.1:8088/repos/ohpm/:_read_auth=readOnlyToken
      ```

      其中//127.0.0.1:8088/repos/ohpm/是您ohpm-repo的registry地址去除协议名的部分，:\_auth和:\_read\_auth分别代表配置为读写Token或只读Token，readWriteToken和readOnlyToken代表Token具体的值。ohpm客户端执行info、install操作会优先使用只读Token，如果只读Token不存在才会使用读写Token。ohpm客户端执行publish、unpublish和dist-tags操作时只会使用读写Token。每种Token最多配置三条。
