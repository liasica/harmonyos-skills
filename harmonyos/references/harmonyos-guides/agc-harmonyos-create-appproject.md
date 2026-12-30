---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-create-appproject
title: 创建HarmonyOS应用工程
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 创建端云一体化开发工程 > 创建HarmonyOS应用工程
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:27+08:00
doc_updated_at: 2026-11-13
content_hash: sha256:325538542e40c71ff6bc6b5114e1f910ceaf04d1b286e69ea4b1db8b598b362f
---

## 新建工程

### 前提条件

* 您已完成[开发准备工作](agc-harmonyos-clouddev-prerequisite.md)。
* 您已使用[已实名认证](agc-harmonyos-clouddev-account.md)、且注册地为中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）的华为开发者账号登录DevEco Studio。
* 请确保您的华为开发者账号无欠款，账户欠费将导致云存储服务开通失败。

### 选择模板

1. 选择以下任一种方式，打开工程创建向导界面。
   * 如果当前未打开任何工程，可以在DevEco Studio的欢迎页点击“Create Project”开始创建一个新工程。
   * 如果已经打开了工程，可以在菜单栏选择“File > New > Create Project”来创建一个新工程。
2. 在“Application”页签，选择合适的云开发模板，然后点击“Next”。

   **说明** 

   当前仅支持通用云开发模板（[CloudDev]Empty Ability）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/qpnBXDZFTliCR01ntd8Z3w/zh-cn_image_0000002462973802.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD22430365670F59B250D6CB7AF2AEFA2862AD10C638E9EDDAF19220048880B9)

### 配置工程信息

1. 在工程配置界面，配置工程的基本信息。

   其中，Device type和Enable CloudDev参数不可更改，其他参数请参考[创建一个新的工程](ide-create-new-project.md#section181328285169)内对应的指导进行配置。

   | 参数 | 说明 |
   | --- | --- |
   | Device type | 该工程模板支持的设备类型，目前仅支持手机设备。 |
   | Enable CloudDev | 是否启用云开发。云开发模板默认启用且无法更改。 |

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/4GIbcwYGT_K9ZukqEI5YaQ/zh-cn_image_0000002547465643.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=21000E016724DA245939E9162E148BCF1DED1BC6E97C65A5C7BBBDF1020AB732)

2. 点击“Next”，开始关联云开发资源。

### 关联云开发资源

为工程关联云开发所需的资源，即将您账号团队在HarmonyOS 开发者中心创建的同包名应用关联到当前工程。具体操作如下：

1. （可选）如您尚未登录DevEco Studio，点击“Sign In”，在弹出的账号登录页面，使用[已实名认证](agc-harmonyos-clouddev-account.md)的华为开发者账号完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/Cax_3vZHSi276Qu-V5lb1g/zh-cn_image_0000002214858793.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A6DB94BCE4C8A46BDA5D80083FCD1365EAE4222F984C6EC3D0EDB81F164E816)

   登录成功后，界面将展示账号昵称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/LlOA3fU6RMqMtWCEJ4Ttjw/zh-cn_image_0000002179338404.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=96CB3083D3C084C823077EA8D189D97FC3CA5AC57B6705BDFB42B85F0056FE7B)
2. 点击“Team”下拉框，选择开发团队。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/PrnnzbbTSwOKRkr-BdaDjQ/zh-cn_image_0000002500639597.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=60D31298F7F0203967CA179D13E387DB7BF099F2575F2E5566C8F65435EE2E9B)
3. 关联应用。

   选中团队后，系统根据工程Bundle name在该团队中自动查询HarmonyOS 开发者中心的同包名应用。

   * 如查询到应用，选中该应用，点击“Finish”即可。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/SMWpFyEsQoCDIQEFFEfS5A/zh-cn_image_0000002214704349.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AE22C4415B0C0D7AA886A072F39D8E0A839035ECCD472DA55FD936AA8729E06)
   * 如查询到的应用尚未关联任何项目（即为游离应用），则无法选中。请先[将游离应用添加到项目下](agc-harmonyos-create-appproject.md#section152521927193013)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/BzfZcEm9Q5iLyfDN0oz6zQ/zh-cn_image_0000002179498144.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=5341C53BF4B5196C61B81327BBF504D6546392A4BC288C752B6DBA5FD2AD5F9E)
   * 如果查询到的应用所属项目尚未启用数据处理位置，请点击界面提示内的“AppGallery Connect”[设置数据处理位置](../app/agc-help-datalocation-0000001160439813.md)。设置完成后返回DevEco Studio界面，点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/3KHXCuW_R0KxRAkFsw2BGA/zh-cn_image_0000002495893905.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E2F14C18FFB72051EF9AF281BEBB9806C64761C9413BF9DF172E555DBEAA8E7)刷新当前APP ID列表，即可看到设置的数据处理位置。

     **注意** 

     + 由于云开发目前仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外），请确保项目启用的数据处理位置包含“中国”。
     + 无论项目启用的默认数据处理位置为哪个站点，后续开发的云服务资源都将部署在“中国”站点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/T6vokeQdQNCY3eUi5okVHA/zh-cn_image_0000002495893753.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DB6907D6CD6DA49FD988F3EA5D7EDF8142C77F9473D352820AD3502C468D1E4)
   * 如查询到应用但出现如下提示，表明查询到的应用类型为元服务，与当前工程类型不一致。请修改以确保当前工程与HarmonyOS 开发者中心同包名应用均为HarmonyOS应用类型。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/z1f-kexrS66g0D4W3ITNkg/zh-cn_image_0000002462815550.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=227BE75034D4AB5B04D2A757708370335F7BCBBE253E00FEB377DAECB769A1D9)
   * 如在当前团队中未查询到同包名应用，请先确认填写的包名是否有误。
     + 如包名有误，点击界面提示中的“go back”返回工程信息配置界面进行修改。
     + 如包名无误，则表明当前团队尚未在HarmonyOS 开发者中心创建与当前工程包名相同的应用。您可点击界面提示中的“AppGallery Connect”，[前往HarmonyOS 开发者中心进行补充创建](agc-harmonyos-create-appproject.md#section397317130308)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/EKFFuPnkQxGWVlfyPbnCPw/zh-cn_image_0000002214858765.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=055D8B83624411407DB7D189BA972369DEEF0675B5B5373FEF531D96838E6F6F)

     完成以上操作后，DevEco Studio即可获取到同包名应用信息。选中应用后，点击“Finish”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/hoSn90uTRoKzQ9Ibr_Ri2g/zh-cn_image_0000002214858801.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EE8235D35204804352F9C0DC7BA3C820B78AE05B6FB3050708A50AD67308227)
4. 如您所属的团队尚未签署云开发相关协议，点击协议链接仔细阅读协议内容后，勾选同意协议，点击“Finish”。

   **说明** 

   只有账号持有者和法务角色才有权限签署协议。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/yRnQhtSMSX6uIi7Nk1fPOw/zh-cn_image_0000002179498108.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=8435F796E53D9C4A25049CB5A067844F256AB9912F6B16706AB181D9F30B3D41)
5. 进入主开发界面，DevEco Studio执行工程同步操作，端侧工程会自动执行“ohpm install”，云侧工程会自动执行“npm install”，以分别下载端侧和云侧依赖。

   **说明** 

   若云侧执行“npm install”失败，请排查是否尚未[配置NPM代理](ide-environment-config.md#section197296441787)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/01P-o6TAQx68wxBaMieT-A/zh-cn_image_0000002179498148.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8726EBE46E562892786EDBC42FE728BB8065E442717CAB84BFFDCDED75F8E2E)
6. 在主开发界面，可查看刚刚新建的工程。关于工程的详细目录结构介绍，请参见[端云一体化开发工程目录结构](agc-harmonyos-create-appproject.md#section20250910164411)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/0oZUped4QpOzWz1RynR6_g/zh-cn_image_0000002214704397.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B66AB46309A6891F2949C886F7D2EAB264A7E529DD5592052F0E38CAADC5E20)

## 工程初始化配置

当您成功创建工程并关联云开发资源后，DevEco Studio会为您的工程自动执行一些初始化配置。

### 自动开通云开发服务

DevEco Studio为工程关联的项目自动开通云函数、云数据库、云存储等云开发服务，您可在“Notifications”窗口查看服务开通状态。

**说明** 

* 如服务开通失败，您可通过[CloudDev云开发管理面板](agc-harmonyos-clouddev-console.md)快捷进入HarmonyOS 开发者中心进行手动开通。
* 如云存储服务自动开通与手动开通均失败，可能是账户欠费导致。请您[检查账户是否余额不足](../app/agc-help-set-balance-notify-0000002247531780.md)，[补齐欠款](../AppGallery-connect-Guides/agc-account-recharge-0000001126625360.md)后再前往HarmonyOS 开发者中心进行手动开通。

## 端云一体化开发工程目录结构

端云一体化开发工程主要包含端开发工程（Application）与云开发工程（CloudProgram）。

### 端开发工程（Application）

端开发工程主要用于开发应用端侧的业务代码，使用通用云开发模板创建的端开发工程目录结构如下图所示。

“Application/cloud\_objects”模块用于存放云对象的端侧调用接口类，“src/main/ets/pages”目录下包含了云存储、云数据库和云函数页面，其他目录文件介绍请参见[工程目录结构](ide-project-structure.md)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/1sQzoTAlQy6h-zTm1MwHwQ/zh-cn_image_0000002214858825.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCF60CB8147D5D8040BCBF8FBD75D94D373EC1EFC921C81D193D32C8F9D7C618)

### 云开发工程（CloudProgram）

在云开发工程中，您可为您的应用开发云端代码，包括云函数和云数据库服务代码。使用通用云开发模板创建的云开发工程目录结构如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/f6Jh98M0RnGB7ZUSvvoqRQ/zh-cn_image_0000002279845320.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=B511481D0453F50B52CC7C55E6B50455C4268893BA6B6CCD8A0D352AC61A5D69)

* clouddb：云数据库目录，包含数据条目目录（dataentry）、对象类型目录（objecttype）以及云数据库配置文件 （db-config.json）。
  + dataentry：用于存放数据条目文件。

    该目录下一般会根据您选择的云开发模板预置数据条目示例文件。在通用云开发模板工程中，该目录下会预置名为“d\_Post.json”的数据条目示例文件，内含两条示例数据。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/2Gz9NckFQ1SDdLbO_DSlxw/zh-cn_image_0000002314788585.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=E052F4A5E219BBDDF4065D3ACF4253F708819728221BD926703C8B1BFD9ED01F)
  + objecttype：用于存放对象类型文件。

    该目录下一般会根据您选择的云开发模板预置对象类型示例文件。在通用云开发模板工程中，该目录下会预置名为“Post.json”的对象类型示例文件，内含对象类型“Post”的权限、索引、字段名称和字段值等。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/KZReiT8NS9uiLjonSlIuBw/zh-cn_image_0000002179498164.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=36570279B470AF5C60AA4498C691A05A3C1AD29BD112E75AEB4BF97F38F5B4FB)
  + db-config.json：配置文件，主要包含云数据库工程的配置信息，如默认存储区名称、默认数据处理位置。
* cloudfunctions：云函数目录，包含各个云函数/云对象子目录。每个子目录下包含了云函数/云对象的配置文件、入口文件、依赖文件等。

  该目录下一般会根据您选择的云开发模板预置示例函数。通用云开发模板工程下预置了一个用于生成UUID的示例云对象“id-generator”，您可按需使用、修改或删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/1FnX2Ky7SlCxrU9WceReIw/zh-cn_image_0000002179498100.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8CCF6BD55A40B613BAAE812E4A192E9D3E251405DC43FBDD1381DC3D0416A30)
* node\_modules：工程同步时执行“npm install”生成，包含“typescript”和“@types/node”公共依赖。
* cloud-config.json：云开发工程配置文件，包含应用名称与ID、项目名称与ID、启用的数据处理位置、支持的设备类型等。
* package.json：定义了“typescript”和“@types/node”公共依赖。
* package-lock.json：工程同步时执行“npm install”生成，记录当前状态下实际安装的各个npm package的具体来源和版本号。

## （可选）HarmonyOS 开发者中心应用管理

### 从DevEco Studio补充创建同包名应用

如创建工程时，发现尚未在HarmonyOS 开发者中心创建与工程包名相同的应用，可进行补充创建。

1. 点击界面提示内的“AppGallery Connect”，浏览器打开HarmonyOS 开发者中心页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/hjLvSZEwR_OH1sKbR7xtnA/zh-cn_image_0000002214858733.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=01F736A6590A0BC0D729EB0BCDE34A1B32848C8EA3D5E8C5B291AA17866628B8)
2. 在“应用开发基础信息”页面，填写待创建的应用信息，完成后点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/Gq2rtOjjR0iC4-oICHFGRw/zh-cn_image_0000002312627449.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0CB48E3E57913BF4943C1D287EF3B6DD6E7E28D5E10606071E14A06F187D396)

   | 参数 | 说明 |
   | --- | --- |
   | 应用类型 | 创建的HarmonyOS应用形态，默认与您本地工程类型保持一致，不可更改。 |
   | 应用名称 | 应用在华为应用市场详情页展示的名称。 |
   | 应用包名 | 从DevEco Studio中带入自动填充，且不可更改。 |
   | 应用分类 | 请选择普通应用或游戏类应用。  说明：  应用分类设置后不支持修改，请谨慎选择。 |
3. 进入“所属项目信息”页面，为应用选择所属的项目后点击“下一步”。
   * 如需将应用添加到已有项目，点击下拉框进行选择。
   * 如需将应用添加到新项目，直接在框中填写新项目名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/x0dnOGP3RumRPuZNQZ-t0w/zh-cn_image_0000002312628981.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2F26145967703B322BF5CC60AE8ADD5C28115C2BB8B9E8DAFCA4B05D198A5E0)
4. 进入“云开发数据处理位置”页面，设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击“启用”。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/pcuv7o0cTryJvF7eU3bj9A/zh-cn_image_0000002312516673.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BC7A60EB59B4D1C02BF6B4DABCF37F4FF5C4F3041AF306EA63241DABE1740C2)
     2. 仔细阅读提示框的文字说明后，在“启用”栏为您的项目勾选一个或多个数据处理位置，并在“设为默认”栏将其中一个设置为默认数据处理位置。

        **注意** 

        启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/3zmmD_T8SyWwMzIU2ZJojQ/zh-cn_image_0000002214858805.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=3360B65EFF3683A44F1C25036772A070AE4B6964F7A2FA481284056189121201)
   * 如项目已设置过数据处理位置，可点击“管理”启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/MdMvN-eMSVe7bieeGTK62w/zh-cn_image_0000002312630869.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=79B418E014CE784285DC9DAA2C78D8EE2EA7117E6591D859573BA80F02A4A691)
5. 点击“确认”，应用创建完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/_ApmlgibTAufvBSfgJRZ7A/zh-cn_image_0000002214858821.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA1A5AC0E4465EF527A95CA3AE7A410FE1F3E8964C9D7B10223D4D27C2CE0531)
6. 返回DevEco Studio，可看到界面已获取并展示了刚刚创建的应用信息。若不展示，可点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/0WoZ1PVRRaS6aysyeICRlA/zh-cn_image_0000002500745449.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C13D04D5379FA3104AD620E95D0A7BE3E1F2C202E63EE454E3E2FC75C0E5745)刷新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/ojLq2juOSZ-cDxDOBLRSkA/zh-cn_image_0000002179338492.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=4111A9024DFC9904C1215B151B6DDE101312EFBE42E9CD2F071FA4559F17C17E)

### 将游离应用添加到项目下

游离应用指未关联任何项目的应用。创建工程时，如需要关联的应用为游离应用，则您需要将该应用添加到您的项目下。

**注意** 

应用与项目的关联关系一旦创建则无法再修改，请谨慎操作。

1. 点击“Not associated yet”，或点击界面下方提示内的“AppGallery Connect”，可打开HarmonyOS 开发者中心“开发与服务”页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/b_NExioKRNWslKmeISfSGw/zh-cn_image_0000002214704437.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=466DAC5C55E67511E55A527168170BD685EC246D266BCA4E83070F83F3B1E441)
2. 点击选择希望为应用关联的项目，或者点击“添加项目”新建一个项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/GKH0Ei9XSau3tQHDUnAV9Q/zh-cn_image_0000002496495517.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=510B45AE9D44256C7063C527369FA3219E60423CD63598141552CB907B68F502)
3. 如选择了新建一个项目，设置项目名称，点击“确认”。

   如选择了已有项目，则忽略此步骤。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/wBlx4o9bR1mFC5c2hnmHWA/zh-cn_image_0000002214704389.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=D632A82F626DAE18E4B674A48BB674010421B8595001D42405F302FA3AB56EF4)
4. 设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击“启用”。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/lAFo5tNqQvWX5yCGjpM9Gg/zh-cn_image_0000002214704417.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=49DE10DFD07886B9B985E14C404E6A07229C344FBFB57D690AE58AA32DBE99E8)
     2. 仔细阅读提示框的文字说明后，在“启用”栏为您的项目勾选一个或多个数据处理位置，并在“设为默认”栏将其中一个设置为默认数据处理位置。

        **注意** 

        启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/8pA5godSR_6vq27L4-esVA/zh-cn_image_0000002179338436.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=45B1DB84EE576D826C1A7ACB370C7A80947C021BB0C91A78318B8E57F152C537)
   * 如项目已设置过数据处理位置，可点击“管理”启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/pOKH-r4tQ82hKO_jU84M8g/zh-cn_image_0000002179338464.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE607108CA0A5E25CFE24514A60F9EDEE90552A41202CE8C4E21A2EF02FC35C2)
5. 点击“确认”，应用成功关联项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/j_LXqM5YRraryxWuDqUl2A/zh-cn_image_0000002179498200.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=45CC4C5A76AB669B4AD809112C1B571608BFC6E8A8876A1D0A01A012BF23D3C8)
6. 返回DevEco Studio，可看到应用已关联上了项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/FFHL0vvrRaWdzTZFxZzy0w/zh-cn_image_0000002214858777.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=A21C78CF6FF9070712AC48E9EEEE95F6E18461C0B9374796A3D0879AF9ADB115)
