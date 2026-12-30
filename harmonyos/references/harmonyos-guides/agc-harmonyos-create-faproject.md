---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-create-faproject
title: 创建元服务工程
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 创建端云一体化开发工程 > 创建元服务工程
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:27+08:00
doc_updated_at: 2026-11-13
content_hash: sha256:29b836a6c4a66c296fed91b841db3ad6e70766c020a188bafb9ecc42c42fcbe2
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
2. 点击“Atomic Service”页签，选择合适的云开发模板，然后点击“Next”。

   **说明** 

   当前仅支持通用云开发模板（[CloudDev]Empty Ability）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/QuyzAMm8SdO5DTVxj2OU4Q/zh-cn_image_0000002495751689.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=920632A8008A61DCEA08B4CC219997664ED73126C8F2C36EB12F053C87763DCD)

### 关联云开发资源

为工程关联云开发所需的资源，即将您账号团队在HarmonyOS 开发者中心创建的元服务关联到待创建工程。具体操作如下：

1. （可选）如您尚未登录DevEco Studio，点击“Sign In”，在弹出的账号登录页面，使用[已实名认证](agc-harmonyos-clouddev-account.md)的华为开发者账号完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/zPgg2NRrTk6JRfoxiYkX4A/zh-cn_image_0000002214858877.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=069F18D72815C98DBE697CC3F2D4F8C1CE84385A9037024A391D3D6D083402AF)

   登录成功后，界面将展示账号昵称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/MkXdW7WNRQGUBL5CtJSh4g/zh-cn_image_0000002179498232.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=D90357F083EDE12E503DD32E63FF64737875FEE72D49D15FC266258551A8A161)
2. 选择已登录账号下的APP ID，以关联HarmonyOS 开发者中心的元服务。
   * 从APP ID下拉列表中选中所需的APP ID后，界面会展示该元服务在HarmonyOS 开发者中心的名称、所属项目、包名与数据处理位置。确认无误后，点击“Next”。

     **说明** 

     元服务包名为自动生成，格式为固定前缀与appid的组合（com.atomicservice.[appid]）。不符合命名规范的包名无法在APP ID下拉列表中展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/4COpEBs0TKSHRNg40DtYGw/zh-cn_image_0000002496005713.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=992BD8F49D0C070ECD4FF1D975CA9ABBB6CB1435F167C896E1635522E0278871)
   * 当出现以下场景时，您可点击“Register App ID”，[前往HarmonyOS 开发者中心补充创建元服务](agc-harmonyos-create-faproject.md#section397317130308)。创建成功后返回DevEco Studio界面，即可看到新建的元服务信息。
     + APP ID框为空，即当前账号尚未在HarmonyOS 开发者中心创建任何元服务。
     + 您需为待创建工程关联一个新的元服务。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/DhcutG0BR9yT0kGzZtTbjQ/zh-cn_image_0000002214858837.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=A75B2DCA83982ABA67EA851BBA09C5AF7018C03226090959EBC45D89D4EC8C64)
   * 如查询到的元服务尚未关联任何项目，则无法选中。请先[将游离元服务添加到项目下](agc-harmonyos-create-faproject.md#section152521927193013)，再返回DevEco Studio界面操作。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/C4Ap4_qTQpCj75ZCpDWm0w/zh-cn_image_0000002462648052.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA025FB329844764894328329A71A2EE624B35D6E486DFCFACA0139106F8B7B6)
   * 如果查询到的元服务所属项目尚未启用数据处理位置，请点击界面提示内的“AppGallery Connect”[设置数据处理位置](../app/agc-help-datalocation-0000001160439813.md)。设置完成后返回DevEco Studio界面，点击“Refresh”刷新当前APP ID列表，即可看到设置的数据处理位置。

     **注意** 

     + 由于云开发目前仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外），请确保项目启用的数据处理位置包含“中国”。
     + 无论项目启用的默认数据处理位置为哪个站点，后续开发的云服务资源都将部署在“中国”站点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/2DcvaXaFSSGZduo0niVuhw/zh-cn_image_0000002462747966.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB0A79F7967F50D94FB261404387DDC2C939CE149F4FCD77042E3B1A320CF545)

### 配置工程信息

1. 进入工程配置界面，配置工程的基本信息。

   其中，Device type和Enable CloudDev参数不可更改，其他参数请参考[创建元服务工程](../atomic-guides/atomic-service-create-project.md)内对应的指导进行配置。

   | 参数 | 说明 |
   | --- | --- |
   | Device type | 该工程模板支持的设备类型，目前仅支持手机设备。 |
   | Enable CloudDev | 是否启用云开发。云开发模板默认启用且无法更改。 |

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/ehFY7e_yRdKTU9aJtKhmmA/zh-cn_image_0000002547471367.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AC404D70A1BC279D883FA374ADE4C36F29352D7710D62412A2A9BA22D775752)

2. 点击“Finish”，进入主开发界面，DevEco Studio执行工程同步操作，端侧工程会自动执行“ohpm install”，云侧工程会自动执行“npm install”，以分别下载端侧和云侧依赖。

   **说明** 

   若云侧执行“npm install”失败，请排查是否尚未[配置NPM代理](ide-environment-config.md#section197296441787)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/00LZhPP_SVi1TMau5fVrmg/zh-cn_image_0000002214858865.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=F267FBAC7BC37CDC7D8796EB56F44E194F30BF56D46A4F4D26F346716B1FB072)
3. 在主开发界面，可查看刚刚新建的工程。关于工程的详细目录结构介绍，请参见[端云一体化开发工程目录结构](agc-harmonyos-create-faproject.md#section20250910164411)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/OC7iFUhYRhOvFcozdYNcgg/zh-cn_image_0000002214704493.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=872C65C472507D8CE0974F084D7E1CFD155D1830B684CDD01E3938B4CCFAF4A3)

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

“Application/cloud\_objects”模块用于存放云对象的调用接口类，“src/main/ets/pages”目录下包含了云存储、云数据库和云函数页面，其他目录文件介绍请参见[工程目录结构](ide-project-structure.md)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/mnqIBQGAQU2AObZFDCun0Q/zh-cn_image_0000002179498204.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=6941AF408088138A59B48E535A707831761D0D2BC58D82D7946CBDB1E65D9092)

### 云开发工程（CloudProgram）

在云开发工程中，您可为您的元服务开发云端代码，包括云函数和云数据库服务代码。使用通用云开发模板创建的云开发工程目录结构如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/0E4ndDNeRzG5Od6zCPZUDQ/zh-cn_image_0000002279948894.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=44F25DC52C1ACBFCBFDC0F361BBA454314CEA22EBF886EAA0992D6B0B33F0F09)

* clouddb：云数据库目录，包含数据条目目录（dataentry）、对象类型目录（objecttype）以及云数据库配置文件 （db-config.json）。
  + dataentry：用于存放数据条目文件。

    该目录下一般会根据您选择的云开发模板预置数据条目示例文件。在通用云开发模板工程中，该目录下会预置名为“d\_Post.json”的数据条目示例文件，内含两条示例数据。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/5gZE6hFgSIe_803TsXpWmQ/zh-cn_image_0000002314788585.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BD19B68BC77ECDFF38474F110DFB6E4294BAA3F6A436429556FB3255AB516F0)
  + objecttype：用于存放对象类型文件。

    该目录下一般会根据您选择的云开发模板预置对象类型示例文件。在通用云开发模板工程中，该目录下会预置名为“Post.json”的对象类型示例文件，内含对象类型“Post”的权限、索引、字段名称和字段值等。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/vJSGz3FlRBa6m7oDTeS5hg/zh-cn_image_0000002179498164.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC045B22BEFBAFF6DCE0F5F14003DD87ECF42CA7E8A559B84170A6B71264C41B)
  + db-config.json：配置文件，主要包含云数据库工程的配置信息，如默认存储区名称、默认数据处理位置。
* cloudfunctions：云函数目录，包含各个云函数/云对象子目录。每个子目录下包含了云函数/云对象的配置文件、入口文件、依赖文件等。

  该目录下一般会根据您选择的云开发模板预置示例函数。通用云开发模板工程下预置了一个用于生成UUID的示例云对象“id-generator”，您可按需使用、修改或删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/ueR2QPhyS1Gr_uDxfee5Uw/zh-cn_image_0000002179498100.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=75B1208A54B5403E12F167E3F37653412C85374171F7531730B268F76A65D055)
* node\_modules：工程同步时执行“npm install”生成，包含“typescript”和“@types/node”公共依赖。
* cloud-config.json：云开发工程配置文件，包含应用名称与ID、项目名称与ID、启用的数据处理位置、支持的设备类型等。
* package.json：定义了“typescript”和“@types/node”公共依赖。
* package-lock.json：工程同步时执行“npm install”生成，记录当前状态下实际安装的各个npm package的具体来源和版本号。

## （可选）HarmonyOS 开发者中心元服务管理

### 从DevEco Studio补充创建元服务

如创建元服务工程时，发现尚未在HarmonyOS 开发者中心创建对应的元服务，可直接从DevEco Studio进行补充创建。

1. 点击“Register App ID”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/Di5RMOP3SAi7Y1zOwmBfgw/zh-cn_image_0000002214704425.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF97626AD84AA10BD69672C785D4B72F18460E43E0135E16895A852D5FD05D87)
2. 在弹窗中填写待创建的元服务信息后，点击“OK”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/PeIlHD93QDumffYVO8-UVQ/zh-cn_image_0000002496008473.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=9565EEF711C3D4FDA9D9F6E21388AB83143399F086ACDDFF9478A63E183E46ED)

   | 参数 | 说明 |
   | --- | --- |
   | Project | 为当前元服务选择所属的项目。可以输入一个新项目名称，或在下拉框中选择已有项目。 |
   | App type | 应用形态。默认为“AtomicService”，不支持修改。 |
   | App name | 元服务在华为应用市场详情页展示的名称。 |
   | App category | 应用分类。元服务暂不支持游戏类别，请选择“App”。  说明：  应用分类设置后不支持修改，请谨慎选择。 |
3. 返回DevEco Studio界面，可查看到刚刚创建的元服务的名称及APP ID、所属项目及项目ID、包名、数据处理位置。

   **说明** 

   若元服务关联的是一个新建项目或者尚未启用数据处理位置的已有项目，则还会提示尚未启用数据处理位置，参考[上文](agc-harmonyos-create-faproject.md#li58931263712)处理即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/vxoc3oazT1a3djbtZg6yZg/zh-cn_image_0000002463542130.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=A53F0BD03099AFA613D8764FECF31F6B37E05787ACDC68F03CA2C9C88E208F70)

### 将游离元服务添加到项目下

游离元服务指未关联任何项目的元服务。创建工程时，如需要关联的元服务为游离状态，则您需要将该元服务添加到您的项目下。

**注意** 

元服务与项目的关联关系一旦创建则无法再修改，请谨慎操作。

1. 点击“Not associated yet”，或点击界面下方提示内的“AppGallery Connect”，可打开HarmonyOS 开发者中心“开发与服务”页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/vb5CEwaRQYaO61CSbX8ATw/zh-cn_image_0000002495887153.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=32F2A2F99772DE2317C85DE445303D57258D45D9A8261E5EBABDDF249AD6CF0D)
2. 点击选择希望为元服务关联的项目，或者点击“添加项目”新建一个项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/ClGK4y7jTbiIxMthAaR87w/zh-cn_image_0000002463616410.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EB32E27F22E02053DC3CEFD9592B414732F3E66345B173B53D8487B3055779C)
3. 如选择了新建一个项目，设置项目名称，点击“确认”。

   如选择了已有项目，则忽略此步骤。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/JDi_7HepRJu3bqa7xBWdEA/zh-cn_image_0000002179498244.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFE32ABE6AA1F3B1154346EC8BD0D8D8B72705006C8C02E78586B6B8E56881C5)
4. 设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击“启用”。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/wJSuYBNOTyCgXD3IESHBPA/zh-cn_image_0000002179338536.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF654CB854EE273CB29308F5B1628B951588499A8AB208F984A6189EAE264398)
     2. 仔细阅读提示框的文字说明后，在“启用”栏为您的项目勾选一个或多个数据处理位置，并在“设为默认”栏将其中一个设置为默认数据处理位置。

        **注意** 

        启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/Dv_6jZfVRaWQxMkBQuL7Jg/zh-cn_image_0000002179498220.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6CDA61406DA5B22EAF74E956981003652EA3D64EEDFDD35EA081014DD392B98)
   * 如项目已设置过数据处理位置，可点击“管理”启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/C1Fo7sGRTXaIMxLMyLEhgA/zh-cn_image_0000002179338548.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA93CFDC40BF955058227EB83132969A66046669E3C6D9907F1D4F4C4523D477)
5. 点击“确认”，元服务成功关联项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/qjK_NF_gT1S2oG8gCP6Ylw/zh-cn_image_0000002214858853.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACCECDF702CE2DCCC7C4FB882464926280BEEBA04B22A45773FFA1A5BC014A1D)
6. 返回DevEco Studio，点击“Refresh”刷新，可看到元服务已关联上了项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/l8uhYZFiTiK1KRv__TwKrw/zh-cn_image_0000002509136865.png?HW-CC-KV=V1&HW-CC-Date=20261230T011627Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE9881A02FE06071CBACE207E2DF93B25F70CFA1D44F380296C423BE5222D518)
