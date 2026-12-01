---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-create-appproject
title: 创建HarmonyOS应用工程
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 创建端云一体化开发工程 > 创建HarmonyOS应用工程
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:06+08:00
doc_updated_at: 2026-11-13
content_hash: sha256:6c819764e2a92ac1baf1f632f68a7c4c6cc16df421a42974a03da2a46a60994e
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/h8KVX2WASae9EsO9yDOdUQ/zh-cn_image_0000002462973802.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=C517692EF4488241878AAD3BEA095D5D0309AB49A001F7322AFF8422D7FD3898)

### 配置工程信息

1. 在工程配置界面，配置工程的基本信息。

   其中，Device type和Enable CloudDev参数不可更改，其他参数请参考[创建一个新的工程](ide-create-new-project.md#section181328285169)内对应的指导进行配置。

   | 参数 | 说明 |
   | --- | --- |
   | Device type | 该工程模板支持的设备类型，目前仅支持手机设备。 |
   | Enable CloudDev | 是否启用云开发。云开发模板默认启用且无法更改。 |

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/JgW3U2fZRSq4t0QLghg0rw/zh-cn_image_0000002547465643.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=D32B8E30CE9010F52E0CDDD79211132523350DDB431203FBD2876E409786D32C)

2. 点击“Next”，开始关联云开发资源。

### 关联云开发资源

为工程关联云开发所需的资源，即将您账号团队在HarmonyOS 开发者中心创建的同包名应用关联到当前工程。具体操作如下：

1. （可选）如您尚未登录DevEco Studio，点击“Sign In”，在弹出的账号登录页面，使用[已实名认证](agc-harmonyos-clouddev-account.md)的华为开发者账号完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/XnTNQLXVRhO4A_kUjckmdg/zh-cn_image_0000002214858793.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDC385358909E54611201878B7B1C5841F3C61CB76918D9EDA65FAE6864C7895)

   登录成功后，界面将展示账号昵称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/_ZNGowFoSfG961r4bk62Yw/zh-cn_image_0000002179338404.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF48386FA520FABBB7428C094EC474EF7D89083E3DE7C4CEDE25D4F317D6AA9E)
2. 点击“Team”下拉框，选择开发团队。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/mFeQY9NBTp-eBHFvotOlfw/zh-cn_image_0000002500639597.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F4512D2377B9777EF8006FE7A6BD877FA8BCEC8B7F8452744118D48A33874B5)
3. 关联应用。

   选中团队后，系统根据工程Bundle name在该团队中自动查询HarmonyOS 开发者中心的同包名应用。

   * 如查询到应用，选中该应用，点击“Finish”即可。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/ojCUGjHXQ6K9n4VSdHxfkQ/zh-cn_image_0000002214704349.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD1F7BFD5CD5FC2FE95CA253CC5F7BCB98EEC8CF1C46F5A6B11FA92A81305120)
   * 如查询到的应用尚未关联任何项目（即为游离应用），则无法选中。请先[将游离应用添加到项目下](agc-harmonyos-create-appproject.md#section152521927193013)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/_rDJDukBS9W3IYAMauLKxQ/zh-cn_image_0000002179498144.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=741A405CCB9CB6D5A7C97FB1E3ECC01CA67C0FF14A26983C58A573D63410DF4C)
   * 如果查询到的应用所属项目尚未启用数据处理位置，请点击界面提示内的“AppGallery Connect”[设置数据处理位置](../app/agc-help-datalocation-0000001160439813.md)。设置完成后返回DevEco Studio界面，点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/UJDYEiIkT3iPoFe53n9G-g/zh-cn_image_0000002495893905.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=6411C1B19E4332C60666A89C8793AAC6670D384BC29D166CAE9DBA3B2F24C388)刷新当前APP ID列表，即可看到设置的数据处理位置。

     **注意** 

     + 由于云开发目前仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外），请确保项目启用的数据处理位置包含“中国”。
     + 无论项目启用的默认数据处理位置为哪个站点，后续开发的云服务资源都将部署在“中国”站点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/J-3vx3gaRQibZpkOtLECMg/zh-cn_image_0000002495893753.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D13DEF91BE2B4CEDB908001EA6D58385A30B2AB016891D143B9359936723BE3)
   * 如查询到应用但出现如下提示，表明查询到的应用类型为元服务，与当前工程类型不一致。请修改以确保当前工程与HarmonyOS 开发者中心同包名应用均为HarmonyOS应用类型。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/I4Wxs-FMTEymHxeFD8iL7w/zh-cn_image_0000002462815550.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=8105A307337859FAA973203AEEB0FD824DBAFAB24C87B509D4A64875A3262084)
   * 如在当前团队中未查询到同包名应用，请先确认填写的包名是否有误。
     + 如包名有误，点击界面提示中的“go back”返回工程信息配置界面进行修改。
     + 如包名无误，则表明当前团队尚未在HarmonyOS 开发者中心创建与当前工程包名相同的应用。您可点击界面提示中的“AppGallery Connect”，[前往HarmonyOS 开发者中心进行补充创建](agc-harmonyos-create-appproject.md#section397317130308)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/3mGnTPjcSAKrqFMyvEFULw/zh-cn_image_0000002214858765.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=D57F4D6FC745E25E24FF28866DA98F7E4A5B11FE3B856D7FDF91E17E2DBEAF1F)

     完成以上操作后，DevEco Studio即可获取到同包名应用信息。选中应用后，点击“Finish”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/9k1xwuLfSdmnrVEOV25I5g/zh-cn_image_0000002214858801.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD3497A2B489AC024574B89BC000FD0D6D76966EF9D1B2673121B763311CDDC5)
4. 如您所属的团队尚未签署云开发相关协议，点击协议链接仔细阅读协议内容后，勾选同意协议，点击“Finish”。

   **说明** 

   只有账号持有者和法务角色才有权限签署协议。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/dm47QZh0TzOSGP6u8y1sVA/zh-cn_image_0000002179498108.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE676B705F0B305323AE78B00C441728B409DC1BBEB7603010D2704D7D499444)
5. 进入主开发界面，DevEco Studio执行工程同步操作，端侧工程会自动执行“ohpm install”，云侧工程会自动执行“npm install”，以分别下载端侧和云侧依赖。

   **说明** 

   若云侧执行“npm install”失败，请排查是否尚未[配置NPM代理](ide-environment-config.md#section197296441787)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/_5fRDQOrRMSB09bqS8qADw/zh-cn_image_0000002179498148.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=E708DFCA584BF18AD511112E68971417A8F4036FD050755D951633EA480AC878)
6. 在主开发界面，可查看刚刚新建的工程。关于工程的详细目录结构介绍，请参见[端云一体化开发工程目录结构](agc-harmonyos-create-appproject.md#section20250910164411)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/k2kq_pJ5QgKBymYiN7Kc4Q/zh-cn_image_0000002214704397.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=795CA9F2C9CCFC512AF741E757FD4BCF5E33676234A462BE31566890092E7FE5)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/vr1Rgq6dQFKWCoqmns2u2A/zh-cn_image_0000002214858825.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D4565A0D163121E178F33E1A83CDDEEE7DC5F11EF09B9BCC8720D417A72461D)

### 云开发工程（CloudProgram）

在云开发工程中，您可为您的应用开发云端代码，包括云函数和云数据库服务代码。使用通用云开发模板创建的云开发工程目录结构如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/Wo7T3LTGRkGQpjial7sOnw/zh-cn_image_0000002279845320.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ED3FB77E3BF30CE9D2BE8B2A9DE4BBB5EEC2E23261A2207551C01B482317B02)

* clouddb：云数据库目录，包含数据条目目录（dataentry）、对象类型目录（objecttype）以及云数据库配置文件 （db-config.json）。
  + dataentry：用于存放数据条目文件。

    该目录下一般会根据您选择的云开发模板预置数据条目示例文件。在通用云开发模板工程中，该目录下会预置名为“d\_Post.json”的数据条目示例文件，内含两条示例数据。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/re342MqsRdyxzkcxIZRuCw/zh-cn_image_0000002314788585.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=20225C31918950895272CBC8D5DF71759ACA1A2205A24EE6187E60157F377108)
  + objecttype：用于存放对象类型文件。

    该目录下一般会根据您选择的云开发模板预置对象类型示例文件。在通用云开发模板工程中，该目录下会预置名为“Post.json”的对象类型示例文件，内含对象类型“Post”的权限、索引、字段名称和字段值等。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/kaXaQwtAQtuStKHRS3ssng/zh-cn_image_0000002179498164.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1049996398C9953C887D496C13339D5F0425878F0C685BD770E37F1EDC523B6)
  + db-config.json：配置文件，主要包含云数据库工程的配置信息，如默认存储区名称、默认数据处理位置。
* cloudfunctions：云函数目录，包含各个云函数/云对象子目录。每个子目录下包含了云函数/云对象的配置文件、入口文件、依赖文件等。

  该目录下一般会根据您选择的云开发模板预置示例函数。通用云开发模板工程下预置了一个用于生成UUID的示例云对象“id-generator”，您可按需使用、修改或删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/V8r0qTPSQK6-KUm8oQRn_Q/zh-cn_image_0000002179498100.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2BC4E9EBEC87C5BC87D7D5BB245F008C490FB684E596D1508DED0BCB4BF07F1)
* node\_modules：工程同步时执行“npm install”生成，包含“typescript”和“@types/node”公共依赖。
* cloud-config.json：云开发工程配置文件，包含应用名称与ID、项目名称与ID、启用的数据处理位置、支持的设备类型等。
* package.json：定义了“typescript”和“@types/node”公共依赖。
* package-lock.json：工程同步时执行“npm install”生成，记录当前状态下实际安装的各个npm package的具体来源和版本号。

## （可选）HarmonyOS 开发者中心应用管理

### 从DevEco Studio补充创建同包名应用

如创建工程时，发现尚未在HarmonyOS 开发者中心创建与工程包名相同的应用，可进行补充创建。

1. 点击界面提示内的“AppGallery Connect”，浏览器打开HarmonyOS 开发者中心页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/nclZZ2yDSAmp_fThgYH8eA/zh-cn_image_0000002214858733.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=58F1D7C8E2F1098133AB548DAB2C16D09321F3CE652D33574465011AA05B50B8)
2. 在“应用开发基础信息”页面，填写待创建的应用信息，完成后点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/ek5Ub7F6QzuvPyz1rPKx6g/zh-cn_image_0000002312627449.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FE221321729C55C6B20FEE8D47EC20B0FD2743CE903797983D7A5CADB5E3C72)

   | 参数 | 说明 |
   | --- | --- |
   | 应用类型 | 创建的HarmonyOS应用形态，默认与您本地工程类型保持一致，不可更改。 |
   | 应用名称 | 应用在华为应用市场详情页展示的名称。 |
   | 应用包名 | 从DevEco Studio中带入自动填充，且不可更改。 |
   | 应用分类 | 请选择普通应用或游戏类应用。  说明：  应用分类设置后不支持修改，请谨慎选择。 |
3. 进入“所属项目信息”页面，为应用选择所属的项目后点击“下一步”。
   * 如需将应用添加到已有项目，点击下拉框进行选择。
   * 如需将应用添加到新项目，直接在框中填写新项目名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/laX4IFeJRk-qgRlLP-Yg2A/zh-cn_image_0000002312628981.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=414485A2C3680C86FF6F21A99CDE0ED536C12E1C3FE1EFD1035EC75576A028D4)
4. 进入“云开发数据处理位置”页面，设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击“启用”。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/XNZgAtbmTPSEXUm2ZLQhbQ/zh-cn_image_0000002312516673.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=3607AA8D5E57D9747CBF600BC43224CA202F33DE580254E9F1D25F23184B05BF)
     2. 仔细阅读提示框的文字说明后，在“启用”栏为您的项目勾选一个或多个数据处理位置，并在“设为默认”栏将其中一个设置为默认数据处理位置。

        **注意** 

        启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/mApw03XfS6apM_rgIBBJZQ/zh-cn_image_0000002214858805.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C8DB047180DE60922CCDFBC76BA33148D3F5E36C38D45062D663286091E1064)
   * 如项目已设置过数据处理位置，可点击“管理”启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/iNXmk71NQ0qDMnt7xxF7pw/zh-cn_image_0000002312630869.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=51FC71E94B14A74567AEAF0336A93EC3DA84B24C5D803154414E7830D9154576)
5. 点击“确认”，应用创建完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/m0ydFh3GQteQi22vGbkkxw/zh-cn_image_0000002214858821.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=165EDDBA5CC3C0279E65D7E2F8FF9976994F2D2CDAAF4052EE44005F998BB97D)
6. 返回DevEco Studio，可看到界面已获取并展示了刚刚创建的应用信息。若不展示，可点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/_zKkZbljQ9qQfGnfBViQ4g/zh-cn_image_0000002500745449.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE5DF5A9A8770FC4D516562CEDBB4248BC6120C295573CECC06C84C208A127C7)刷新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/N0iwKYOwSQGA1E_DN8Sg-w/zh-cn_image_0000002179338492.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B3667D0147E106D29A6241555196F979507D4BC916613E74AB54F01A80500BA)

### 将游离应用添加到项目下

游离应用指未关联任何项目的应用。创建工程时，如需要关联的应用为游离应用，则您需要将该应用添加到您的项目下。

**注意** 

应用与项目的关联关系一旦创建则无法再修改，请谨慎操作。

1. 点击“Not associated yet”，或点击界面下方提示内的“AppGallery Connect”，可打开HarmonyOS 开发者中心“开发与服务”页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/M1tvDIHYTdW84FRagYl9cw/zh-cn_image_0000002214704437.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=717C8C3F042779955D2F1AC1DB372FFA2C806AD6F537555E1F5EF28810507B4D)
2. 点击选择希望为应用关联的项目，或者点击“添加项目”新建一个项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/s4lIG0pqRlm8ELseVENdog/zh-cn_image_0000002496495517.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=84865582A10BD3B597D726CAA5877C1CB9266AB1DBA1A5C3F866019D81F05B07)
3. 如选择了新建一个项目，设置项目名称，点击“确认”。

   如选择了已有项目，则忽略此步骤。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/3BTCKkv5RgC8Nf5eEP53-w/zh-cn_image_0000002214704389.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=892A0346149F56BD60ED1852EC95BD9DD54B64E0B3F04ED0C46DB53696A031FB)
4. 设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击“启用”。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/P2y5XzdGQpilWXpLTUDBcQ/zh-cn_image_0000002214704417.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=C54063F02F1B792FE96B908C5984E098D6329EFD48DA3027B128AC6A832B2DD1)
     2. 仔细阅读提示框的文字说明后，在“启用”栏为您的项目勾选一个或多个数据处理位置，并在“设为默认”栏将其中一个设置为默认数据处理位置。

        **注意** 

        启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/crtE81dnQxuxKZrXKgrTxw/zh-cn_image_0000002179338436.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=58E062B64F437D28A863E0C9DEE3AFBA02D5C8583B5837C54AADD8823258AF9F)
   * 如项目已设置过数据处理位置，可点击“管理”启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/-nPpfUeWRzSW7NmJjtFLGw/zh-cn_image_0000002179338464.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=75F0519CD15115419146907DABA25F8E1A48BC890F92B5ACBC8BD09B06AA3A73)
5. 点击“确认”，应用成功关联项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/CD_N8c3TQQ2Uwa4u8XMgFQ/zh-cn_image_0000002179498200.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=C16BD65B9E2E8FBB43FFA276D745583AC3F713F179D3869497255383AD2EAB53)
6. 返回DevEco Studio，可看到应用已关联上了项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/J_0_P00BSY6H2H8CwURAqA/zh-cn_image_0000002214858777.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=44A74806B1285BABEA2EA992A2B9A49CD0DE25623DBE3EA16C018EBDDB978CAF)
