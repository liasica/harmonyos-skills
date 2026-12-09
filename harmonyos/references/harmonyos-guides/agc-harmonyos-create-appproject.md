---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-create-appproject
title: 创建HarmonyOS应用工程
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 创建端云一体化开发工程 > 创建HarmonyOS应用工程
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:09+08:00
doc_updated_at: 2026-11-13
content_hash: sha256:feb4b5ba84938cf79e0b72abb4fc06760cc635f79c5439da7b59e2288e8bb71d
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/4RLHWQmATr-Oo5OyIf_DwA/zh-cn_image_0000002462973802.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=8307CA13CBF1B882B9245B8829684B83325D61A782EE4C571E040A6BFC979608)

### 配置工程信息

1. 在工程配置界面，配置工程的基本信息。

   其中，Device type和Enable CloudDev参数不可更改，其他参数请参考[创建一个新的工程](ide-create-new-project.md#section181328285169)内对应的指导进行配置。

   | 参数 | 说明 |
   | --- | --- |
   | Device type | 该工程模板支持的设备类型，目前仅支持手机设备。 |
   | Enable CloudDev | 是否启用云开发。云开发模板默认启用且无法更改。 |

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/UQXavskLSBicex7I9OfSuw/zh-cn_image_0000002547465643.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AF527D2797EF48D41A0BD951F1A6D0544A92EE60CEA9F056F133E241F16B5E9)

2. 点击“Next”，开始关联云开发资源。

### 关联云开发资源

为工程关联云开发所需的资源，即将您账号团队在HarmonyOS 开发者中心创建的同包名应用关联到当前工程。具体操作如下：

1. （可选）如您尚未登录DevEco Studio，点击“Sign In”，在弹出的账号登录页面，使用[已实名认证](agc-harmonyos-clouddev-account.md)的华为开发者账号完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/u_rbqHsRTJKKU7y_CIa6aQ/zh-cn_image_0000002214858793.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BFFAFF467AB71C4B2BA24493E726E8FBEB8D8B42DB60C1596E77B4F03A1CD69)

   登录成功后，界面将展示账号昵称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/BRgyi6yBQa6ZIJqymeL9dQ/zh-cn_image_0000002179338404.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=D423FA31A5252A38C7F4DF20033AD098AB7C44200FC69E57E1A997646842C961)
2. 点击“Team”下拉框，选择开发团队。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/WYl0rmscT7-jAQYDSh5OOw/zh-cn_image_0000002500639597.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A08375B7E4D1FAFE0C856F267B11B93C3948429239F7535CDBB1FD46DD768FE)
3. 关联应用。

   选中团队后，系统根据工程Bundle name在该团队中自动查询HarmonyOS 开发者中心的同包名应用。

   * 如查询到应用，选中该应用，点击“Finish”即可。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/pOVVGZnOQuOCJOiOck2_8Q/zh-cn_image_0000002214704349.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A925DC87E46C1544D49C480CA32C391412E9FE199926C32A0A211D66C951A95)
   * 如查询到的应用尚未关联任何项目（即为游离应用），则无法选中。请先[将游离应用添加到项目下](agc-harmonyos-create-appproject.md#section152521927193013)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/7RObijCjRmqwlPAoq8-J2A/zh-cn_image_0000002179498144.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CE8443B682C82069B09C01ACCA02072B8A1EF4ABB5C7E3CC69C0191F896E7F6)
   * 如果查询到的应用所属项目尚未启用数据处理位置，请点击界面提示内的“AppGallery Connect”[设置数据处理位置](../app/agc-help-datalocation-0000001160439813.md)。设置完成后返回DevEco Studio界面，点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/b24qzr-MRleZVlo7xU9EMQ/zh-cn_image_0000002495893905.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=28C890EBF67A820EE864FAD50704D1B8A3A9D610F0371A190424C733EE9F30B6)刷新当前APP ID列表，即可看到设置的数据处理位置。

     **注意** 

     + 由于云开发目前仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外），请确保项目启用的数据处理位置包含“中国”。
     + 无论项目启用的默认数据处理位置为哪个站点，后续开发的云服务资源都将部署在“中国”站点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/-zMZsj7fSBKT5YYligx3CA/zh-cn_image_0000002495893753.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F7454112FA19CAAC581102412EEE741E3690E478247BA852A5F977EC6960A09)
   * 如查询到应用但出现如下提示，表明查询到的应用类型为元服务，与当前工程类型不一致。请修改以确保当前工程与HarmonyOS 开发者中心同包名应用均为HarmonyOS应用类型。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/Sf1bpEhRTeyEN_di2mjqUw/zh-cn_image_0000002462815550.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=B485DC88C1FF09EA9251E2ABAA842BE5A1E66CAD49E37385A254A2DC04615BC2)
   * 如在当前团队中未查询到同包名应用，请先确认填写的包名是否有误。
     + 如包名有误，点击界面提示中的“go back”返回工程信息配置界面进行修改。
     + 如包名无误，则表明当前团队尚未在HarmonyOS 开发者中心创建与当前工程包名相同的应用。您可点击界面提示中的“AppGallery Connect”，[前往HarmonyOS 开发者中心进行补充创建](agc-harmonyos-create-appproject.md#section397317130308)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/jSLcbUuzQ1622JhRNCDNsg/zh-cn_image_0000002214858765.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=E44313A86FC2B8CAFC4617B491FEC0CE0A0E4F273297038297CC31D7D1F169D1)

     完成以上操作后，DevEco Studio即可获取到同包名应用信息。选中应用后，点击“Finish”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/BBqw0jybQKaq_ahIlXtz6g/zh-cn_image_0000002214858801.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=97E2A95B83875BEA2AEF66486FC4C237AF25D349A1332A00CCBBC5320FAE2B83)
4. 如您所属的团队尚未签署云开发相关协议，点击协议链接仔细阅读协议内容后，勾选同意协议，点击“Finish”。

   **说明** 

   只有账号持有者和法务角色才有权限签署协议。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/9LhJAETRTb2ZIyb1PLaKGA/zh-cn_image_0000002179498108.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C4AD4CC7140A179B249255114BBACE9151ABBAF57682339A7C87DFFFF18D14A)
5. 进入主开发界面，DevEco Studio执行工程同步操作，端侧工程会自动执行“ohpm install”，云侧工程会自动执行“npm install”，以分别下载端侧和云侧依赖。

   **说明** 

   若云侧执行“npm install”失败，请排查是否尚未[配置NPM代理](ide-environment-config.md#section197296441787)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/BObgYFlZSPunm1kEX-kreg/zh-cn_image_0000002179498148.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=17A49BA4A002C48C7251501AB91BBE32C2558A0A71C71C1FEDD7D6B34CFBD7C9)
6. 在主开发界面，可查看刚刚新建的工程。关于工程的详细目录结构介绍，请参见[端云一体化开发工程目录结构](agc-harmonyos-create-appproject.md#section20250910164411)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/VdO-XnHGQYifJjBbB3kZ_A/zh-cn_image_0000002214704397.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD7C4E13F692FADE50D3E5AB4D6D9130C3CC01DE907617F1479E3624C5EC796F)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/QOr-gPk0TFiMDnQtPCoaeA/zh-cn_image_0000002214858825.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=A28699F782371BA7DA3D006F5A5F1633CA2DBE01AABA1C8328B5D85FAAFD8610)

### 云开发工程（CloudProgram）

在云开发工程中，您可为您的应用开发云端代码，包括云函数和云数据库服务代码。使用通用云开发模板创建的云开发工程目录结构如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/7Yh_kOgVSs20SYpDZeF2bw/zh-cn_image_0000002279845320.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DD2108539297F2A5938E01C54D3F43577D45DDC5463953DD2A8A68F109338BB)

* clouddb：云数据库目录，包含数据条目目录（dataentry）、对象类型目录（objecttype）以及云数据库配置文件 （db-config.json）。
  + dataentry：用于存放数据条目文件。

    该目录下一般会根据您选择的云开发模板预置数据条目示例文件。在通用云开发模板工程中，该目录下会预置名为“d\_Post.json”的数据条目示例文件，内含两条示例数据。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/cs9xescASfKzQRVDl5nbHQ/zh-cn_image_0000002314788585.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=03C89D8E33CFBDE3494B950E28B29929BADB75C50A2DCC7C0A9BA2968DB02EE4)
  + objecttype：用于存放对象类型文件。

    该目录下一般会根据您选择的云开发模板预置对象类型示例文件。在通用云开发模板工程中，该目录下会预置名为“Post.json”的对象类型示例文件，内含对象类型“Post”的权限、索引、字段名称和字段值等。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/MUMiwDS0THuFk-wn_mHlEA/zh-cn_image_0000002179498164.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFC6EF6611D0E81D8C8E14ECF3BDFC8BAD1D6CBDB51C44BFDF366064693EA85D)
  + db-config.json：配置文件，主要包含云数据库工程的配置信息，如默认存储区名称、默认数据处理位置。
* cloudfunctions：云函数目录，包含各个云函数/云对象子目录。每个子目录下包含了云函数/云对象的配置文件、入口文件、依赖文件等。

  该目录下一般会根据您选择的云开发模板预置示例函数。通用云开发模板工程下预置了一个用于生成UUID的示例云对象“id-generator”，您可按需使用、修改或删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/eczN57tIT9uyyDOfUWdZJQ/zh-cn_image_0000002179498100.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=63CFC7F2C488C957AEE53558AA0302ADCAC2D12BA41E36981E1013A6DA6AA2FD)
* node\_modules：工程同步时执行“npm install”生成，包含“typescript”和“@types/node”公共依赖。
* cloud-config.json：云开发工程配置文件，包含应用名称与ID、项目名称与ID、启用的数据处理位置、支持的设备类型等。
* package.json：定义了“typescript”和“@types/node”公共依赖。
* package-lock.json：工程同步时执行“npm install”生成，记录当前状态下实际安装的各个npm package的具体来源和版本号。

## （可选）HarmonyOS 开发者中心应用管理

### 从DevEco Studio补充创建同包名应用

如创建工程时，发现尚未在HarmonyOS 开发者中心创建与工程包名相同的应用，可进行补充创建。

1. 点击界面提示内的“AppGallery Connect”，浏览器打开HarmonyOS 开发者中心页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/BugcgGU_R2yUmZTu6p9Gkg/zh-cn_image_0000002214858733.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=E71B0F60AD0868FA3D9A76D31D44946EA6C602495ABFCA75912FB6D533129ACF)
2. 在“应用开发基础信息”页面，填写待创建的应用信息，完成后点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/Ra7tSYPCTEmMyxaTtTta2w/zh-cn_image_0000002312627449.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5515481A16AC14010DBC1CC4126BA3AD7D6270FE3DAB6DD3C9EC2CC870704B0)

   | 参数 | 说明 |
   | --- | --- |
   | 应用类型 | 创建的HarmonyOS应用形态，默认与您本地工程类型保持一致，不可更改。 |
   | 应用名称 | 应用在华为应用市场详情页展示的名称。 |
   | 应用包名 | 从DevEco Studio中带入自动填充，且不可更改。 |
   | 应用分类 | 请选择普通应用或游戏类应用。  说明：  应用分类设置后不支持修改，请谨慎选择。 |
3. 进入“所属项目信息”页面，为应用选择所属的项目后点击“下一步”。
   * 如需将应用添加到已有项目，点击下拉框进行选择。
   * 如需将应用添加到新项目，直接在框中填写新项目名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/mkVnOAWRTcS1e-ftFJYTWQ/zh-cn_image_0000002312628981.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3198ED0746D2B868342D4152390284F97FD7FCABFAF4EAF26F0B357B1C038E1)
4. 进入“云开发数据处理位置”页面，设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击“启用”。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/KUd-3lvXS6K7Zds4DiTMsw/zh-cn_image_0000002312516673.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=F723B75D118E6B5C05D054B79CF32C312ADD9C8320EE73A41AD2A02E5FB987CC)
     2. 仔细阅读提示框的文字说明后，在“启用”栏为您的项目勾选一个或多个数据处理位置，并在“设为默认”栏将其中一个设置为默认数据处理位置。

        **注意** 

        启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/g0x05uvkQXmG5pn_x7OqgQ/zh-cn_image_0000002214858805.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=C16A09B7AADE3728968D400D866E628F35684446B7A55C6AE7DA5C222E519B8B)
   * 如项目已设置过数据处理位置，可点击“管理”启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/kifOHcTiTIq5-01Fy2-3TQ/zh-cn_image_0000002312630869.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5A1C2853914731DE6D946F32E3F4C7030E8C10C7CD5CEA670F8CB4CAC33C5BC)
5. 点击“确认”，应用创建完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/iBk4h0DxRE2vP6Yy1np5kg/zh-cn_image_0000002214858821.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDA62A39AB23D8F3241E6AC844DE336220363B13975CFED2C9C026B40BE3E2C0)
6. 返回DevEco Studio，可看到界面已获取并展示了刚刚创建的应用信息。若不展示，可点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/JGESe7-8SISzcxB61UbT_Q/zh-cn_image_0000002500745449.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FE4AB9181ACC0DD2D0F73BC634DA4AFA70BB0930EFCBA35D27881EF5AC690E3)刷新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/rJnzBYrQQGOV1XxClkGAuA/zh-cn_image_0000002179338492.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6902BFA4810EFA2D74EA4956D803FE8E73EC1914551AC6A15CBD2EB606F0161)

### 将游离应用添加到项目下

游离应用指未关联任何项目的应用。创建工程时，如需要关联的应用为游离应用，则您需要将该应用添加到您的项目下。

**注意** 

应用与项目的关联关系一旦创建则无法再修改，请谨慎操作。

1. 点击“Not associated yet”，或点击界面下方提示内的“AppGallery Connect”，可打开HarmonyOS 开发者中心“开发与服务”页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/8d_005EqRcmJWEzMZOShdg/zh-cn_image_0000002214704437.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=24B9EEA5EAD7EBB94442E96368E2147D50E4D5197436E228481812A29DFCC2B2)
2. 点击选择希望为应用关联的项目，或者点击“添加项目”新建一个项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/sJWj-7H5Rz2lBzEOvmOBUA/zh-cn_image_0000002496495517.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=10E9CAB22D42D2E3343275BFF787DDB917CC4DE0B2719CB033C9500840D01791)
3. 如选择了新建一个项目，设置项目名称，点击“确认”。

   如选择了已有项目，则忽略此步骤。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/gtQNQJ69SEW-XLwYBaRXWw/zh-cn_image_0000002214704389.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=C39E9CEB3AC5B3F9F3ED3F6AF28721B3DF3ADA78D71CD9CFF262C70859B0FD37)
4. 设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击“启用”。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/poMHCzU0StiIh8WvNnVNWQ/zh-cn_image_0000002214704417.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AFC5F83659211B9D4F5C2A1CEA48ED6E9E2B66FF4E856C53EA5C5DEEFCEF60B)
     2. 仔细阅读提示框的文字说明后，在“启用”栏为您的项目勾选一个或多个数据处理位置，并在“设为默认”栏将其中一个设置为默认数据处理位置。

        **注意** 

        启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/qnaUs7ozS8uPJfLmFKT41g/zh-cn_image_0000002179338436.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9358976ABA0AF04D31F13D260E97DF7708400AE1F5164EA59D9E3C894D1483D)
   * 如项目已设置过数据处理位置，可点击“管理”启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/eMF9PDrySY2gMOGlQYM9mA/zh-cn_image_0000002179338464.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DB65A75D43B491C25C79379F986F1AF3B61C4B3F6AA5648F37D14C64EA47434)
5. 点击“确认”，应用成功关联项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/kU20O2IyQuawOg4UcsAetQ/zh-cn_image_0000002179498200.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A96389EEFF84F367BF3F93231E213BF09ED24623A6B07C249FCC850B0B1296C)
6. 返回DevEco Studio，可看到应用已关联上了项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/dMgY6uxGS7yESKyb8JQLjQ/zh-cn_image_0000002214858777.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=164C91B56B1DEFA341BCB7F976D4D4DC06326EF954A88967E8674DD9B31B05B1)
