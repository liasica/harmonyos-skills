---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-create-appproject
title: 创建HarmonyOS应用工程
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 创建端云一体化开发工程 > 创建HarmonyOS应用工程
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:37+08:00
doc_updated_at: 2026-11-13
content_hash: sha256:2dddefc42f5d2513230d33853594e87ea9dc822f948e90860c04e00da0fb83ab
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/51RjhDPsRGS8cbPnbTrWrQ/zh-cn_image_0000002462973802.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF31373B98BFD1F902F8A64C4D7B670168B90A59C2B17E25F38E098E7F4FB10D)

### 配置工程信息

1. 在工程配置界面，配置工程的基本信息。

   其中，Device type和Enable CloudDev参数不可更改，其他参数请参考[创建一个新的工程](ide-create-new-project.md#section181328285169)内对应的指导进行配置。

   | 参数 | 说明 |
   | --- | --- |
   | Device type | 该工程模板支持的设备类型，目前仅支持手机设备。 |
   | Enable CloudDev | 是否启用云开发。云开发模板默认启用且无法更改。 |

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/gfFLkbxOR3W3wu4A5XA2vA/zh-cn_image_0000002547465643.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=38DFB19FB59436E9DB1652191CB05509D43BFAA0A118F9CC7ACDCF56C0B94C3B)

2. 点击“Next”，开始关联云开发资源。

### 关联云开发资源

为工程关联云开发所需的资源，即将您账号团队在HarmonyOS 开发者中心创建的同包名应用关联到当前工程。具体操作如下：

1. （可选）如您尚未登录DevEco Studio，点击“Sign In”，在弹出的账号登录页面，使用[已实名认证](agc-harmonyos-clouddev-account.md)的华为开发者账号完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/quoyxwpLRxWixaPQtYwzSQ/zh-cn_image_0000002214858793.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8586C43B574A22CFE90B60D67DEC981C947CDF55CC7BA21FFBABCA2CAFB27FC)

   登录成功后，界面将展示账号昵称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/QhdPTuX1RyCPwhTnWzVKMQ/zh-cn_image_0000002179338404.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=057FB20621134CC1A65426965F9C05C41E213EA50EB19A90CC157AAC10142BFB)
2. 点击“Team”下拉框，选择开发团队。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/oHLmiKQbT_ul0ni4MM5omQ/zh-cn_image_0000002500639597.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=7309934D00A62174A2A23940CF9AD9AA8618C1DA6B8FA41F381653B441C31750)
3. 关联应用。

   选中团队后，系统根据工程Bundle name在该团队中自动查询HarmonyOS 开发者中心的同包名应用。

   * 如查询到应用，选中该应用，点击“Finish”即可。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/owILpq9MQQWsP8afukna3w/zh-cn_image_0000002214704349.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BAE8ACA0E66DCC1B71F8E4EAF3675E02D32B7EFE35C33E2ED21B3F98C60EBD4)
   * 如查询到的应用尚未关联任何项目（即为游离应用），则无法选中。请先[将游离应用添加到项目下](agc-harmonyos-create-appproject.md#section152521927193013)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/_2cL8lakQr6Cafdzb9RP6g/zh-cn_image_0000002179498144.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=77E8D16EADD13E73BA92DC8AFDCF85C7EF92C6231AE5EFC81CA9B023CC3C5D6A)
   * 如果查询到的应用所属项目尚未启用数据处理位置，请点击界面提示内的“AppGallery Connect”[设置数据处理位置](../app/agc-help-datalocation-0000001160439813.md)。设置完成后返回DevEco Studio界面，点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/7T9RZ-uESVO_hfwZtdxFQA/zh-cn_image_0000002495893905.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=42312C8CC74A17CC342119FEBFAFD7B0EA510A46845DBC44DE5C53F1C80C08A7)刷新当前APP ID列表，即可看到设置的数据处理位置。

     **注意** 

     + 由于云开发目前仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外），请确保项目启用的数据处理位置包含“中国”。
     + 无论项目启用的默认数据处理位置为哪个站点，后续开发的云服务资源都将部署在“中国”站点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/Gg7hX6-8SGCq8KxTXjYcwQ/zh-cn_image_0000002495893753.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=95C15F0205E641CAE09B8C465E5598E35AF33F733B9CAAA29891A7A5391B7C5A)
   * 如查询到应用但出现如下提示，表明查询到的应用类型为元服务，与当前工程类型不一致。请修改以确保当前工程与HarmonyOS 开发者中心同包名应用均为HarmonyOS应用类型。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/IblJF1rAQw2oK4oSpIG9DQ/zh-cn_image_0000002462815550.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AAAE98761B09E2803038D2D4E2493C31983ADD03D90108EEA0A6890EACE0CA7)
   * 如在当前团队中未查询到同包名应用，请先确认填写的包名是否有误。
     + 如包名有误，点击界面提示中的“go back”返回工程信息配置界面进行修改。
     + 如包名无误，则表明当前团队尚未在HarmonyOS 开发者中心创建与当前工程包名相同的应用。您可点击界面提示中的“AppGallery Connect”，[前往HarmonyOS 开发者中心进行补充创建](agc-harmonyos-create-appproject.md#section397317130308)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/eorCL_TQQTOOBKkY15C4ZQ/zh-cn_image_0000002214858765.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DBE5C7A53D00C41D89C15A71DE364B60500CAB026C922327864B31E25632AC8)

     完成以上操作后，DevEco Studio即可获取到同包名应用信息。选中应用后，点击“Finish”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/m7IUhDP5TaOQGcqDOpZbvA/zh-cn_image_0000002214858801.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=5906DFCEDFE20EC249F2A4AC69BBB80CF3F39AD2A3A331D2DC98A4E807FCA882)
4. 如您所属的团队尚未签署云开发相关协议，点击协议链接仔细阅读协议内容后，勾选同意协议，点击“Finish”。

   **说明** 

   只有账号持有者和法务角色才有权限签署协议。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/phxBbAOWTxe75zMnV9SZbg/zh-cn_image_0000002179498108.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=33C23474E9F7D14536DC398407E1B7A7B8A586C45C69D2ED2EC4D4688EA9125C)
5. 进入主开发界面，DevEco Studio执行工程同步操作，端侧工程会自动执行“ohpm install”，云侧工程会自动执行“npm install”，以分别下载端侧和云侧依赖。

   **说明** 

   若云侧执行“npm install”失败，请排查是否尚未[配置NPM代理](ide-environment-config.md#section197296441787)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/QE_r7O2dS2quL2UNYvHfbA/zh-cn_image_0000002179498148.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC5624CC822A599C1D3560683A2010A1A55FF6F0274C3B1F400E4BAF3C98CCFB)
6. 在主开发界面，可查看刚刚新建的工程。关于工程的详细目录结构介绍，请参见[端云一体化开发工程目录结构](agc-harmonyos-create-appproject.md#section20250910164411)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/0j1dXoxPSPGXeGyDfV-odA/zh-cn_image_0000002214704397.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8C9C5D17C656177E20FFB1C112E743BD9C1565167733E66260CE500D7E4BF8F)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/pC4Asf5ZRoe7vTP0hvdoxg/zh-cn_image_0000002214858825.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=675AAEF8201CF79735382E5C61C35233997A96838B8435EB49E6E0390D89855B)

### 云开发工程（CloudProgram）

在云开发工程中，您可为您的应用开发云端代码，包括云函数和云数据库服务代码。使用通用云开发模板创建的云开发工程目录结构如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/kmZaxxo4QyCseRR7jsRySg/zh-cn_image_0000002279845320.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=08128CDE209199CD1FBA5F1CCAC39940BF739929925A753B5E917AF2804C17FD)

* clouddb：云数据库目录，包含数据条目目录（dataentry）、对象类型目录（objecttype）以及云数据库配置文件 （db-config.json）。
  + dataentry：用于存放数据条目文件。

    该目录下一般会根据您选择的云开发模板预置数据条目示例文件。在通用云开发模板工程中，该目录下会预置名为“d\_Post.json”的数据条目示例文件，内含两条示例数据。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/l01ALMQiTOWhRFfz2ZF6rA/zh-cn_image_0000002314788585.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD9CC92C0D47F5BE152B52443ABEB631D8DDA73876C4766A33983773812C0507)
  + objecttype：用于存放对象类型文件。

    该目录下一般会根据您选择的云开发模板预置对象类型示例文件。在通用云开发模板工程中，该目录下会预置名为“Post.json”的对象类型示例文件，内含对象类型“Post”的权限、索引、字段名称和字段值等。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/BndvYcSMShGhA_vXoWeGkw/zh-cn_image_0000002179498164.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B96431AEB93A7BC24E29D12826F068ED8758D53CA937AD5123DBBF4FCF021F3)
  + db-config.json：配置文件，主要包含云数据库工程的配置信息，如默认存储区名称、默认数据处理位置。
* cloudfunctions：云函数目录，包含各个云函数/云对象子目录。每个子目录下包含了云函数/云对象的配置文件、入口文件、依赖文件等。

  该目录下一般会根据您选择的云开发模板预置示例函数。通用云开发模板工程下预置了一个用于生成UUID的示例云对象“id-generator”，您可按需使用、修改或删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/NisJ8kYPQ56jfcEzeDgmqw/zh-cn_image_0000002179498100.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=964B1AC2C10BA3A40DD39183B51D7F91B4A85AAA956B9D873F1B3C4C25D8E954)
* node\_modules：工程同步时执行“npm install”生成，包含“typescript”和“@types/node”公共依赖。
* cloud-config.json：云开发工程配置文件，包含应用名称与ID、项目名称与ID、启用的数据处理位置、支持的设备类型等。
* package.json：定义了“typescript”和“@types/node”公共依赖。
* package-lock.json：工程同步时执行“npm install”生成，记录当前状态下实际安装的各个npm package的具体来源和版本号。

## （可选）HarmonyOS 开发者中心应用管理

### 从DevEco Studio补充创建同包名应用

如创建工程时，发现尚未在HarmonyOS 开发者中心创建与工程包名相同的应用，可进行补充创建。

1. 点击界面提示内的“AppGallery Connect”，浏览器打开HarmonyOS 开发者中心页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/MT8jP4ICSJG_HKMcsR73LQ/zh-cn_image_0000002214858733.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA809EAA68398324B18998D918B693F597EFBB3781CB0F9E095FAF50943E1F40)
2. 在“应用开发基础信息”页面，填写待创建的应用信息，完成后点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/q07cn_uvSQ-qS_0b3rJ6qg/zh-cn_image_0000002312627449.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3C18BB110C63D1E256D1761CFACEFE4B403B879DC5B12EAB771A29546D99FA2)

   | 参数 | 说明 |
   | --- | --- |
   | 应用类型 | 创建的HarmonyOS应用形态，默认与您本地工程类型保持一致，不可更改。 |
   | 应用名称 | 应用在华为应用市场详情页展示的名称。 |
   | 应用包名 | 从DevEco Studio中带入自动填充，且不可更改。 |
   | 应用分类 | 请选择普通应用或游戏类应用。  说明：  应用分类设置后不支持修改，请谨慎选择。 |
3. 进入“所属项目信息”页面，为应用选择所属的项目后点击“下一步”。
   * 如需将应用添加到已有项目，点击下拉框进行选择。
   * 如需将应用添加到新项目，直接在框中填写新项目名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/qNlSKyS6RmyndKG0NanhLw/zh-cn_image_0000002312628981.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=72D2E518EA604ED3472DADC3A40D13B98AAA3C707874A47ED6A0032408D046BD)
4. 进入“云开发数据处理位置”页面，设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击“启用”。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/55VYXbiwRR6aUZp9x4bu0w/zh-cn_image_0000002312516673.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=22DF8BF7FB881D2CA3F4AF9170EB064EFDFAF9E05DE50498760D09A24E0F3EE3)
     2. 仔细阅读提示框的文字说明后，在“启用”栏为您的项目勾选一个或多个数据处理位置，并在“设为默认”栏将其中一个设置为默认数据处理位置。

        **注意** 

        启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/LpzA0jP7T26NJRbKb1gtBA/zh-cn_image_0000002214858805.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=544F38CCB964122C22728482E17B2D8FF0145076B4452425AF8A64A3B0D714C6)
   * 如项目已设置过数据处理位置，可点击“管理”启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/eSeKI6CwSCKaHZr68ihS5g/zh-cn_image_0000002312630869.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=46C0790E389488C6A6797446671BEA38BE92B6207F19F7908AFFD59BA0F2E78D)
5. 点击“确认”，应用创建完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/SJZUeM6FQzW1nKgml3cp_Q/zh-cn_image_0000002214858821.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=49A1CD05787A9EC05962230D2F77B6C043CF8827BDD73414A4AE2096F31D09DC)
6. 返回DevEco Studio，可看到界面已获取并展示了刚刚创建的应用信息。若不展示，可点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/QuhO3XzqR6mptrkUQ0dUog/zh-cn_image_0000002500745449.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5B9CD89A0218C2D7C17BAFDCF8753A0D756B77A6EA0E46F8861416BBF958C9E)刷新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/cALCCasEQ0mV-eGvEmoUmg/zh-cn_image_0000002179338492.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F4EB275928BE78583AA533EEF8FCEC7BB2EA07A5A8574877690047E0DAD4433)

### 将游离应用添加到项目下

游离应用指未关联任何项目的应用。创建工程时，如需要关联的应用为游离应用，则您需要将该应用添加到您的项目下。

**注意** 

应用与项目的关联关系一旦创建则无法再修改，请谨慎操作。

1. 点击“Not associated yet”，或点击界面下方提示内的“AppGallery Connect”，可打开HarmonyOS 开发者中心“开发与服务”页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/qtrYkbqLTrm6TPFYcseQQg/zh-cn_image_0000002214704437.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=C498EBA6FEBA2BBB8EB5832B986464F0D76299A606F51B88686B2C3A1E48061A)
2. 点击选择希望为应用关联的项目，或者点击“添加项目”新建一个项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/-FWqDxjpQ3OhqgpGd7FaYg/zh-cn_image_0000002496495517.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC164B809A6AA6FB1461B0F5EC731FA87C6976922A7B464C39C2C39E48000AF0)
3. 如选择了新建一个项目，设置项目名称，点击“确认”。

   如选择了已有项目，则忽略此步骤。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/R3ZnlBQYRTW2N8tQVfPpzg/zh-cn_image_0000002214704389.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=565D00C76075E7389F6216292E444AACB586B064DDB61315CE1B82D940577E73)
4. 设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击“启用”。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/FjcefjRYRgyGEnp8uaupqQ/zh-cn_image_0000002214704417.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B4C8273BE45C1B899C80A05238C7BE7BB6A5850D13F6A61520EC3AD2BF4FDC2)
     2. 仔细阅读提示框的文字说明后，在“启用”栏为您的项目勾选一个或多个数据处理位置，并在“设为默认”栏将其中一个设置为默认数据处理位置。

        **注意** 

        启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/m3naDqQJQvCyxsoPliJNmw/zh-cn_image_0000002179338436.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=20DD09E2802469545975BF27C137D0F5B3C1AD7C203A0C1B237A0B4B30E48C32)
   * 如项目已设置过数据处理位置，可点击“管理”启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/CvP151DTSj-l891YORM_oQ/zh-cn_image_0000002179338464.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E46A2A878C9DEDD9AFF47D99BA7CF19187A6A10E3E212E8F8F7D08950AB5453)
5. 点击“确认”，应用成功关联项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/Exc9Uob0SJGUhmVm0VL2KQ/zh-cn_image_0000002179498200.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC7BBC27B3A2CC4A94043C2BB090296E5562B35044A385E099CAFE4307F8248B)
6. 返回DevEco Studio，可看到应用已关联上了项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/qpvKET3iQ0Kq3sL6orWNig/zh-cn_image_0000002214858777.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D80866F9614B42AF18F0FABD213FA803453651087D75DF82E8B754A9BC892E9)
