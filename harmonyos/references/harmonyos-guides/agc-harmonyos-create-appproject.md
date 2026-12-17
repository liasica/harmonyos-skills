---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-create-appproject
title: 创建HarmonyOS应用工程
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 创建端云一体化开发工程 > 创建HarmonyOS应用工程
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:25+08:00
doc_updated_at: 2026-11-13
content_hash: sha256:334b064763b6821ed1eb0d74a933777aa6a5d2784ba7684a44b8ef6426d1a6ea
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/ZyrRsAp8SXy_nED6RC68pA/zh-cn_image_0000002462973802.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC675A4BF17DD002270B7D2EC18B118E17C00639219A00201C0F8DDD7F33589E)

### 配置工程信息

1. 在工程配置界面，配置工程的基本信息。

   其中，Device type和Enable CloudDev参数不可更改，其他参数请参考[创建一个新的工程](ide-create-new-project.md#section181328285169)内对应的指导进行配置。

   | 参数 | 说明 |
   | --- | --- |
   | Device type | 该工程模板支持的设备类型，目前仅支持手机设备。 |
   | Enable CloudDev | 是否启用云开发。云开发模板默认启用且无法更改。 |

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/NeiOTtgqQnadW7lqlK3ttw/zh-cn_image_0000002547465643.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F74AA2DBA5C64A43CFCE00A7173824FEC440C99333204CE23DDE38A9E744D77)

2. 点击“Next”，开始关联云开发资源。

### 关联云开发资源

为工程关联云开发所需的资源，即将您账号团队在HarmonyOS 开发者中心创建的同包名应用关联到当前工程。具体操作如下：

1. （可选）如您尚未登录DevEco Studio，点击“Sign In”，在弹出的账号登录页面，使用[已实名认证](agc-harmonyos-clouddev-account.md)的华为开发者账号完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/wAXB8NI8S7C4mdrE3Lv0rg/zh-cn_image_0000002214858793.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F6116E1AFEF7A0D74155FCE3F1D3B1A2757E865E48B2B0A91302AE7887F9E93)

   登录成功后，界面将展示账号昵称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/EMM8WmyRRG68EQbt3bOMaw/zh-cn_image_0000002179338404.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBEA88F70AE666EAC3A70CC1AE02FFE75611BC689C1660486F03A4DCC64123F7)
2. 点击“Team”下拉框，选择开发团队。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/wJzgk9vaQX6WihxnGclVyw/zh-cn_image_0000002500639597.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=C04EB52DA8D17C25FD3A3FC57A484538EA883916B0EFD3993CB7835609A724EC)
3. 关联应用。

   选中团队后，系统根据工程Bundle name在该团队中自动查询HarmonyOS 开发者中心的同包名应用。

   * 如查询到应用，选中该应用，点击“Finish”即可。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/YeaP4RsaQQWK2Pno_d-2cw/zh-cn_image_0000002214704349.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C8F03613781AA1E5546CA546CAA4C2C2EC43543EBE24A5323A94DF3FB4DBF10)
   * 如查询到的应用尚未关联任何项目（即为游离应用），则无法选中。请先[将游离应用添加到项目下](agc-harmonyos-create-appproject.md#section152521927193013)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/zDIzegdBS-uddVVe04LNTg/zh-cn_image_0000002179498144.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=312A1B9E710E3273D44D60207C9710DC32FC03F4D8675D39AD900EF4A851283A)
   * 如果查询到的应用所属项目尚未启用数据处理位置，请点击界面提示内的“AppGallery Connect”[设置数据处理位置](../app/agc-help-datalocation-0000001160439813.md)。设置完成后返回DevEco Studio界面，点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/hB7CHlrHQMur37bjbtX5pA/zh-cn_image_0000002495893905.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=08B4AF977CFDC5F580ADE4B3DCC781C8F236DEF4A7F364C9ADD565CFC8215A02)刷新当前APP ID列表，即可看到设置的数据处理位置。

     **注意** 

     + 由于云开发目前仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外），请确保项目启用的数据处理位置包含“中国”。
     + 无论项目启用的默认数据处理位置为哪个站点，后续开发的云服务资源都将部署在“中国”站点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/Rk6Le0ViRLuanr5cbNnosA/zh-cn_image_0000002495893753.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=87AFF4FD45D48ECD176B8555E1A782494AB4AB5937BAD91AAE98A7747D6B359D)
   * 如查询到应用但出现如下提示，表明查询到的应用类型为元服务，与当前工程类型不一致。请修改以确保当前工程与HarmonyOS 开发者中心同包名应用均为HarmonyOS应用类型。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/8QOxsHVtTlKW9NTJDqa2Ng/zh-cn_image_0000002462815550.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=BADBF3BD9FC24B6455E6D5B13FAFD1B9E06796B35956C01F0AF9A9A15D24524A)
   * 如在当前团队中未查询到同包名应用，请先确认填写的包名是否有误。
     + 如包名有误，点击界面提示中的“go back”返回工程信息配置界面进行修改。
     + 如包名无误，则表明当前团队尚未在HarmonyOS 开发者中心创建与当前工程包名相同的应用。您可点击界面提示中的“AppGallery Connect”，[前往HarmonyOS 开发者中心进行补充创建](agc-harmonyos-create-appproject.md#section397317130308)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/LnCrBCgPTd6OWOWQwJ2GiQ/zh-cn_image_0000002214858765.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=A78573D2DD1173A1734B48510DFAE0ACD4A70698F9EE80B361A1A721E23AFFC1)

     完成以上操作后，DevEco Studio即可获取到同包名应用信息。选中应用后，点击“Finish”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/cWh3uUqWSYupSDqAM-u3og/zh-cn_image_0000002214858801.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FE37BB78BA0B436B410444C44F4FB75D9CA9A78EDE27E5AD55E675502B1C8F0)
4. 如您所属的团队尚未签署云开发相关协议，点击协议链接仔细阅读协议内容后，勾选同意协议，点击“Finish”。

   **说明** 

   只有账号持有者和法务角色才有权限签署协议。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/dHb4PfXoRhCh91jsxtzwqQ/zh-cn_image_0000002179498108.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3C45039558C2E762AB845EC04C561590B4B02BD0AAE793B7F3DFE3DE0606728)
5. 进入主开发界面，DevEco Studio执行工程同步操作，端侧工程会自动执行“ohpm install”，云侧工程会自动执行“npm install”，以分别下载端侧和云侧依赖。

   **说明** 

   若云侧执行“npm install”失败，请排查是否尚未[配置NPM代理](ide-environment-config.md#section197296441787)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/NgH0E_aRR6ayJUmEH4rHtA/zh-cn_image_0000002179498148.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=09437F7DCAC196842E9ED06895BAB3D552843F80D5D6F33C7E85D3A32E0B56AA)
6. 在主开发界面，可查看刚刚新建的工程。关于工程的详细目录结构介绍，请参见[端云一体化开发工程目录结构](agc-harmonyos-create-appproject.md#section20250910164411)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/UTtKOICtRTSDXyOsXPX2KQ/zh-cn_image_0000002214704397.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=1605A48BF8B9F1B9E1F4E4755ECA9DF085482D35D8F18EF150949482183E7686)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/SRGTyXIZRk-BVsxrGwqtXw/zh-cn_image_0000002214858825.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=A72E22262BD38C66B10D5A22A55A33DA4CFC9E22194B0378A0860AE63BA88EFD)

### 云开发工程（CloudProgram）

在云开发工程中，您可为您的应用开发云端代码，包括云函数和云数据库服务代码。使用通用云开发模板创建的云开发工程目录结构如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/jTAv72d1Q2ywhWc_FN87tg/zh-cn_image_0000002279845320.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=7358AC2F388683860738DB69166F52C3E77077A106BDFE55380CD5E3D51F0DEA)

* clouddb：云数据库目录，包含数据条目目录（dataentry）、对象类型目录（objecttype）以及云数据库配置文件 （db-config.json）。
  + dataentry：用于存放数据条目文件。

    该目录下一般会根据您选择的云开发模板预置数据条目示例文件。在通用云开发模板工程中，该目录下会预置名为“d\_Post.json”的数据条目示例文件，内含两条示例数据。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/YWVER8O6TK-ffQ1cmOB_wg/zh-cn_image_0000002314788585.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=3665AC90F155099F9E620F3EBEAFA3AA5A6F1E82BB96F159687B033343F8E99A)
  + objecttype：用于存放对象类型文件。

    该目录下一般会根据您选择的云开发模板预置对象类型示例文件。在通用云开发模板工程中，该目录下会预置名为“Post.json”的对象类型示例文件，内含对象类型“Post”的权限、索引、字段名称和字段值等。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/sTWKupMuRluhLPOw9aMgAw/zh-cn_image_0000002179498164.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=48329767D09F62D3E57CB4BCA6D59EE421199C462C196D4FAACDB5BCFD32B937)
  + db-config.json：配置文件，主要包含云数据库工程的配置信息，如默认存储区名称、默认数据处理位置。
* cloudfunctions：云函数目录，包含各个云函数/云对象子目录。每个子目录下包含了云函数/云对象的配置文件、入口文件、依赖文件等。

  该目录下一般会根据您选择的云开发模板预置示例函数。通用云开发模板工程下预置了一个用于生成UUID的示例云对象“id-generator”，您可按需使用、修改或删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/Ld6JJn5uR6i9lWlogeKRjQ/zh-cn_image_0000002179498100.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B2E39B850C98B4BABB10D5486521D00A890FF984ECDA2BDC6447BA9F1073856)
* node\_modules：工程同步时执行“npm install”生成，包含“typescript”和“@types/node”公共依赖。
* cloud-config.json：云开发工程配置文件，包含应用名称与ID、项目名称与ID、启用的数据处理位置、支持的设备类型等。
* package.json：定义了“typescript”和“@types/node”公共依赖。
* package-lock.json：工程同步时执行“npm install”生成，记录当前状态下实际安装的各个npm package的具体来源和版本号。

## （可选）HarmonyOS 开发者中心应用管理

### 从DevEco Studio补充创建同包名应用

如创建工程时，发现尚未在HarmonyOS 开发者中心创建与工程包名相同的应用，可进行补充创建。

1. 点击界面提示内的“AppGallery Connect”，浏览器打开HarmonyOS 开发者中心页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/BZTFzWqBQu22hx7ksW9cYg/zh-cn_image_0000002214858733.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD8D5F214E6A84758FC0E4A0937E1F19B7BDCABEC53292EEC66894A6848754CF)
2. 在“应用开发基础信息”页面，填写待创建的应用信息，完成后点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/PRfMKu-GS6aVZi0NVSC_Uw/zh-cn_image_0000002312627449.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE9C1411D724A8C87AAC685643EF2C7C22756BB36B775D99E86A28E293096218)

   | 参数 | 说明 |
   | --- | --- |
   | 应用类型 | 创建的HarmonyOS应用形态，默认与您本地工程类型保持一致，不可更改。 |
   | 应用名称 | 应用在华为应用市场详情页展示的名称。 |
   | 应用包名 | 从DevEco Studio中带入自动填充，且不可更改。 |
   | 应用分类 | 请选择普通应用或游戏类应用。  说明：  应用分类设置后不支持修改，请谨慎选择。 |
3. 进入“所属项目信息”页面，为应用选择所属的项目后点击“下一步”。
   * 如需将应用添加到已有项目，点击下拉框进行选择。
   * 如需将应用添加到新项目，直接在框中填写新项目名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/ZotgBuLcThC9BFTsVoAcuA/zh-cn_image_0000002312628981.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DFC3B9CAAAEAD414C51165EFB44BBCF20C485F6B573DEBACAF71EB2C6008E03)
4. 进入“云开发数据处理位置”页面，设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击“启用”。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/T3-GymIcR1SBrlhD9X6Scw/zh-cn_image_0000002312516673.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C3BF8AB77FF41A1F4C52B059195349144AC9793C45C571F0EB0450839A030AC)
     2. 仔细阅读提示框的文字说明后，在“启用”栏为您的项目勾选一个或多个数据处理位置，并在“设为默认”栏将其中一个设置为默认数据处理位置。

        **注意** 

        启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/BvTOYGL_RFyUWEoq1QBxnA/zh-cn_image_0000002214858805.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=62F521A283639903B74AC366CBE06B8070716C6AD53EA27043699201C4635AB0)
   * 如项目已设置过数据处理位置，可点击“管理”启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/3i6LPMVeTiqHlnbC__nq6Q/zh-cn_image_0000002312630869.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=B814EFC07A1DAF07E30940697EDE65228E8D35ACC91F5D8D86F101E2E86D312F)
5. 点击“确认”，应用创建完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/5TkKzw9RQiS4daKSXwSawA/zh-cn_image_0000002214858821.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=474AD03AC1CFAA9BC67055D804021F40A23543D2F5870E38E853C22F8B5F3E72)
6. 返回DevEco Studio，可看到界面已获取并展示了刚刚创建的应用信息。若不展示，可点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/AOKYoFuHQaqUKI48d-OK1g/zh-cn_image_0000002500745449.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C87139A4A3EF412E3449DB50C44730EFF8BC1223960B8919FFD851E0BDAD738)刷新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/xb_FPtLFQUyQY9Veg_lKgg/zh-cn_image_0000002179338492.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEF0D4178867BD34209E8A8589786EAC5900F75A05D721B3B6A3511C0040E9CC)

### 将游离应用添加到项目下

游离应用指未关联任何项目的应用。创建工程时，如需要关联的应用为游离应用，则您需要将该应用添加到您的项目下。

**注意** 

应用与项目的关联关系一旦创建则无法再修改，请谨慎操作。

1. 点击“Not associated yet”，或点击界面下方提示内的“AppGallery Connect”，可打开HarmonyOS 开发者中心“开发与服务”页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/d8QL6gCAQuK_OKqKw3saJA/zh-cn_image_0000002214704437.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBE995893F643BC04C73AC9BB5761B1C35C3AA6F0424F940A95261EAB0B7AA76)
2. 点击选择希望为应用关联的项目，或者点击“添加项目”新建一个项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/8cs9P2m5Q6qur4ChIcSK-w/zh-cn_image_0000002496495517.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=5989541642CCB295BFBFDD4DDCD22465811E80210412019718B10D45EFA984CF)
3. 如选择了新建一个项目，设置项目名称，点击“确认”。

   如选择了已有项目，则忽略此步骤。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/XSF3pr1UTZa7IPGVA4BdjA/zh-cn_image_0000002214704389.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=84C1B187FF721DC7E17797B60D2BC839F9A2D9AF574AE42E12126ED0F5394301)
4. 设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击“启用”。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/lfjKx1QOQly8rs25qEQh-g/zh-cn_image_0000002214704417.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=01CAB8D2DDE35C1A51765CB8602E636B78FBD509790627040F441BBA2B78908D)
     2. 仔细阅读提示框的文字说明后，在“启用”栏为您的项目勾选一个或多个数据处理位置，并在“设为默认”栏将其中一个设置为默认数据处理位置。

        **注意** 

        启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/YPwq7TrRTv6Z6NqxF85RQQ/zh-cn_image_0000002179338436.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EF14E6678984C096C6588724C3867B53640E39C366DEDF2DF90D7902ADC3697)
   * 如项目已设置过数据处理位置，可点击“管理”启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/UCaKRhkwRD6bKND-pJUd4w/zh-cn_image_0000002179338464.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=38879AA698A407B77EBD050F46F3E81F83B4A59A29131165AB8A980B8B8D55B4)
5. 点击“确认”，应用成功关联项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/PRyaPo7uSUyFQv91gAJ89g/zh-cn_image_0000002179498200.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C2A7B72B8C9CF5D7105112C12C881960C6167C5E6B89B7C80F229EE62A04838)
6. 返回DevEco Studio，可看到应用已关联上了项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/XvJGb3iXShG-GAt2k4ipfw/zh-cn_image_0000002214858777.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F54D07A24AADB969F0D40EA36FFC38CAE18745EDCCC154E67A27BF5BC008F2B)
