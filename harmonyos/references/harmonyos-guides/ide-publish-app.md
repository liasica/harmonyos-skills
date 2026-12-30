---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app
title: 发布应用到AGC
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 发布应用 > 发布应用到AGC
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:43+08:00
doc_updated_at: 2026-12-29
content_hash: sha256:d2936e4035dc75ec6d16cc539421bfd59611118730e7d1188d171ad8c71e5f3d
---

HarmonyOS通过数字证书（.cer文件）和Profile文件（.p7b文件）等签名信息来保证应用/元服务的完整性，应用/元服务上架到AppGallery Connect（AGC）必须通过签名校验。因此，开发者需要使用发布证书和Profile文件对应用/元服务进行签名后才能发布。

开发者需要准备签名所需的密钥、证书请求文件、发布证书、Profile文件等，在DevEco Studio中完成手动签名和编译构建，然后将生成的软件包上传到AGC。

从26.0.0版本开始，DevEco Studio会在软件包上传至AGC时统一进行签名：无论应用/元服务此前是否已签名，均会重新签名，支持使用AGC自动生成的[云管理证书](../app/agc-help-cloud-cert-0000002572233173.md)，也支持使用开发者自行创建的证书。

从26.0.1版本开始，使用DevEco Studio上传软件包至AGC时，可选择重新签名或不重新签名。重新签名支持使用AGC自动生成的[云管理证书](../app/agc-help-cloud-cert-0000002572233173.md)，也支持使用开发者自行创建的证书。

## 约束与限制

使用Beta版本的DevEco Studio开发的应用无法上架应用市场，仅可用于本地开发调测。如有应用上架的诉求，请使用Release版本进行开发。

## 发布流程

开发者完成HarmonyOS应用/元服务开发后，需要将应用/元服务打包成App Pack（.app文件），用于上架到AppGallery Connect。发布应用/元服务的流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/5-mCMbVQRbiDXnH__PksTg/zh-cn_image_0000002839099123.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=295D8B35E903A657AB08C7C2B33874E5DF40105FE180EDF646514EF2A7D421B2)

## 准备签名文件

### 生成密钥和证书请求文件

HarmonyOS应用/元服务通过数字证书（.cer文件）和Profile文件（.p7b文件）来保证应用/元服务的完整性。在申请数字证书和Profile文件前，需要提前生成密钥（存储在格式为.p12的密钥库文件中）和证书请求文件（.csr文件）。

**基本概念**

* **密钥**：包含非对称加密中使用的公钥和私钥，存储在密钥库文件中，格式为.p12，公钥和私钥对用于数字签名和验证。
* **证书请求文件**：格式为.csr，全称为Certificate Signing Request，包含密钥对中的公钥和公共名称、组织名称、组织单位等信息，用于向AppGallery Connect申请数字证书。
* **数字证书**：格式为.cer，由AppGallery Connect颁发。
* **Profile文件**：格式为.p7b，包含HarmonyOS应用/元服务的包名、数字证书信息、描述应用/元服务允许申请的证书权限列表，以及允许应用/元服务调试的设备列表（如果应用/元服务类型为Release类型，则设备列表为空）等内容，每个应用/元服务包中均必须包含一个Profile文件。

当前支持通过DevEco Studio和[CertificateTool](ide-publish-app.md#section72897415171)两种方式生成密钥和证书请求文件。

**说明** 

CertificateTool生成密钥和证书请求文件的操作界面与DevEco Studio 6.1.0 Beta2及以上版本一致，文档以DevEco Studio进行说明。

使用CertificateTool生成时，操作界面中各选项的含义和填写要求请参考DevEco Studio 6.1.0 Beta2及以上版本。

**DevEco Studio 6.1.0 Beta2及以上版本**

1. 在主菜单栏单击**Build > Generate Key** **and CSR**。

   **说明** 

   如果本地已有对应的密钥，无需新生成密钥，可以在**Generate Key**界面中单击下方的Skip跳过密钥生成过程，直接使用已有密钥生成证书请求文件。
2. 填写密钥库文件，若已有密钥库文件（存储有密钥的.p12文件），单击**Select an existing key**进行选择。下面以新创建密钥库文件为例进行说明。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/fqH-OUc0QcaZjzmhqzZG8A/zh-cn_image_0000002839179127.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDDEE99D24863DD95C3933DE338A737480B8C347F6EFD67B5B3726E3CE62D9D3)
3. 在**Generate Key**窗口，填写密钥库信息后，点击**Next**。
   * **Keystore Name**：填写p12文件名称，仅允许包含字母、数字、下划线（\_）、中划线（-）、句点（．）。
   * **Select file save path**：设置密钥库文件存储路径。
   * **Key store Password**：设置密钥库密码，必须由大写字母、小写字母、数字和特殊符号中的两种以上字符的组合，长度至少为8位。请记住该密码，后续签名配置需要使用。
   * **Confirm password**：再次输入密钥库密码。
   * **Alias**：密钥别名。请记住该别名，后续签名配置需要使用。
   * **Advance Setting**：密钥库文件的高级设置，选填。
     + **Validity(years)：**选填，证书有效期，建议设置为25年及以上，覆盖应用/元服务的完整生命周期。
     + **First and last name：**选填，通用名称，可填写应用名称或开发者姓名等。
     + **Organizational unit**：选填，组织单位，可填写部门名称或个人开发等。
     + **Organization：**选填，组织名称，可填写公司全称或开发者姓名等。
     + **City or locality：**选填，城市或地区。
     + **State or province：**选填，州或省。
     + **Country code(XX)：**选填，[国家码](../app/agc-help-connect-api-appendix-countrycode-0000002236201362.md)。

     **说明** 

     First and last name、Organizational unit、Organization、City or locality、State or province填写要求小于64个字符，不可使用双引号（"）、单引号（`）、斜杠（\）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/qgAM-QC9RZyypLdxldHFOg/zh-cn_image_0000002810979224.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBFDBA843BA8372119D58E7D633CA9184FE854FA946CEED75386061115D93719)
4. 在**Generate** **Certificate Request File (CSR)**窗口，设置CSR文件名和CSR文件存储路径后，点击**Finish**。
   * **CSR File Name**：填写CSR文件名称，仅允许包含字母、数字、下划线（\_）、中划线（-）、句点（．）。
   * **Select file save path**：设置CSR文件存储路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/plV0u4m8SVm0p5jQtmYtww/zh-cn_image_0000002811139220.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA2849859D024C285BCF8566236D4BDD1081EDD01F6759F7D15C18BF393D374E)
5. 创建CSR文件成功，可以在存储路径下获取生成的密钥库文件（.p12）、证书请求文件（.csr）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/NRO7S806RHyO-urOZfrDiA/zh-cn_image_0000002839099125.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA584DDF9C3F89AD10BF034229F9107F7D45B0C2B3C9A04FE9628A7C46F440D1)

**DevEco Studio 6.1.0 Beta2以下版本**

1. 在主菜单栏单击**Build > Generate Key** **and CSR**。

   **说明** 

   如果本地已有对应的密钥，无需新生成密钥，可以在**Generate Key**界面中单击下方的Skip跳过密钥生成过程，直接使用已有密钥生成证书请求文件。
2. 在**Key Store File**中，可以单击**Choose Existing**选择已有的密钥库文件（存储有密钥的.p12文件）；如果没有密钥库文件，单击**New**进行创建。下面以新创建密钥库文件为例进行说明。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/zywsAn65QzCvEAs0YEeifg/zh-cn_image_0000002839179129.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=626A244461F0176AAD2F4ADF88DFDB470D45F397C6B7F54C196386CDD7A4F7DD "单击放大")
3. 在**Create Key Store**窗口中，填写密钥库信息后，单击**OK**。
   * **Key Store File**：设置密钥库文件存储路径，并填写p12文件名。
   * **Password**：设置密钥库密码，必须由大写字母、小写字母、数字和特殊符号中的两种以上字符的组合，长度至少为8位。请记住该密码，后续签名配置需要使用。
   * **Confirm Password**：再次输入密钥库密码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/bUzm_PuuTAuz38ndjYHPeg/zh-cn_image_0000002810979226.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E4EF1F85C7B9B7297CA39A8D4F23A2D281963F0C7C2B3C67D156F3B529A8020 "单击放大")
4. 在**Generate Key** **and CSR**界面中，继续填写密钥信息后，单击**Next**。
   * **Alias**：必填，别名，用于标识密钥名称。请记住该别名，后续签名配置需要使用。
   * **Password**：必填，密码，与密钥库密码保持一致，无需手动输入。
   * **Validity(years)：**选填，证书有效期，建议设置为25年及以上，覆盖应用/元服务的完整生命周期。
   * **First and last name：**选填，通用名称，可填写应用名称或开发者姓名等。字符长度为（0，64），且不可使用（双引号）"、（斜杠）\、（反引号）`。
   * **Organizational unit**：选填，组织单位，可填写部门名称或个人开发等。字符长度为（0，64），且不可使用（双引号）"、（斜杠）\、（反引号）`。
   * **Organization：**选填，组织名称，可填写公司全称或开发者姓名等。字符长度为（0，64），且不可使用（双引号）"、（斜杠）\、（反引号）`。
   * **City or locality：**选填，城市或地区。字符长度为（0，64），且不可使用（双引号）"、（斜杠）\、（反引号）`。
   * **State or province：**选填，州或省。字符长度为（0，64），且不可使用（双引号）"、（斜杠）\、（反引号）`。
   * **Country code(XX)：**选填，[国家码](../app/agc-help-connect-api-appendix-countrycode-0000002236201362.md)。

   **说明** 

   First and last name、Organizational unit、Organization、City or locality、State or province要求：字符长度为（0，64），且不可使用（双引号）"、（斜杠）\、（反引号）`。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/6AZ5JU9zSMW9N2fmq2aw4A/zh-cn_image_0000002811139222.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=D783A498C371F63CAF7D5BEB16606781FF33DCFB912AB56EC021A20B29BA225F)
5. 在**Generate Key** **and CSR**界面，设置CSR文件存储路径和CSR文件名。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/YcUEhC1gTXOkKEcfg0bU4Q/zh-cn_image_0000002839099127.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=40ACCDBF549E50BD1D35AFB475A3FF1B2584DEA1F4079CC933DE42502F3E9CBA "单击放大")
6. 单击**OK**按钮，创建CSR文件成功，可以在存储路径下获取生成的密钥库文件（.p12）和证书请求文件（.csr）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/KErfAF-oQ22fTB5UrGmaUg/zh-cn_image_0000002839179131.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCB8F57B2ECFF0AC14DCE1277C41625ACFC172B48D3AC957D9A801CB50E6E5B2)

### 申请发布证书和发布Profile文件

1. 创建HarmonyOS应用/元服务。在AGC中创建一个HarmonyOS应用/元服务，用于申请发布证书和Profile文件，具体请参考[创建HarmonyOS应用](../app/agc-help-create-app-0000002247955506.md)和[创建元服务](../app/agc-help-create-atomic-service-0000002247795706.md)。
2. 申请发布证书和发布Profile文件。在AGC中申请、下载发布证书和Profile文件，具体请参考[申请发布证书](../app/agc-help-release-cert-0000002283336729.md)和[申请发布Profile](../app/agc-help-release-profile-0000002248341090.md)。
3. 申请完发布证书和发布Profile文件后，请在DevEco Studio中进行签名。

   **说明** 

   * 如果是本地安装应用的签名，需要[申请Developer ID证书](../app/hdc-developerid-cert-0000002794640291.md)和[Developer ID发布Profile](../app/hdc-developerid-profile-0000002765044148.md)。
   * 如果申请元服务的签名证书，在“创建应用”操作时，“是否元服务”选项请选择“**是**”。
   * 使用发布证书和发布Profile文件进行手动签名，只能用来打包应用上架，不能用来运行调试工程。

## 配置签名信息

使用制作的私钥（.p12）文件、在AppGallery Connect中申请的证书（.cer）文件和Profile（.p7b）文件，在DevEco Studio配置工程的签名信息，构建携带发布签名信息的APP。

在**File >** **Project Structure >** **Project > Signing Configs** **> default**界面中，取消勾选“Automatically generate signature”和“Associate with registered application”，分别配置密钥(.p12文件)、Profile(.p7b文件)和数字证书(.cer文件)的路径等信息。

* **Store File**：选择密钥库文件，文件后缀为.p12。
* **Store Password**：输入密钥库密码。
* **Key Alias**：输入密钥的别名信息。
* **Key Password**：输入密钥的密码。
* **Sign Alg**：签名算法，固定为SHA256withECDSA。
* **Profile File**：选择申请的发布Profile文件，文件后缀为.p7b。
* **Certpath File**：选择申请的发布数字证书文件，文件后缀为.cer。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/kZEEcLLYTqWUNUYlvGebTw/zh-cn_image_0000002810979228.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DA5E68AD03911856300E5CB9ADFA3082A9F6BF4F780AE980560E08AFCAD417F "单击放大")

设置完签名信息后，单击**OK**进行保存，然后使用DevEco Studio生成APP，请参考[编译构建.app文件](ide-publish-app.md#section11797175915103)。

## 编译构建.app文件

**须知** 

应用上架时，要求应用包类型为Release类型。

1. 单击**Build > Build Hap(s)/APP(s) > Build APP(s)**，等待编译构建生成应用包。

   **说明** 

   构建模式是<Default>时，构建APP包，默认Release模式；构建HAP/HSP/HAR包，默认Debug模式。更多说明请参考[构建模式](ide-hvigor-compilation-options-customizing-guide.md#section192461528194916)。
2. 编译构建完成后，可以在工程目录**build > outputs > {product}**下，获取应用包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/ahb_pfYpQUSm35aGG6LrGg/zh-cn_image_0000002811139224.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=902CA4F3629305AC13EC956638498F416DD3B25825EAE3A23FF3FCAA21E3F561)

## 上传软件包

开发者可通过[AppGallery Connect上传软件包](../doccenter-submission/agc-help-release-app-upload-pkg-0000002277983368.md)，也可通过DevEco Studio上传软件包。从DevEco Studio 5.0.5.200版本开始，支持在DevEco Studio内上传应用软件包。

### 26.0.1及以上版本

**约束与限制**

* 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。
* 该功能将会把您的应用包传至AppGallery Connect用于测试或上架。为了您的信息安全，请勿上传带有个人敏感信息的数据（如密码、源代码、私钥、调试安装包、业务日志等信息）。
* 仅支持上传工程build/outputs目录下的软件包，上传前请确保工程已构建App包。

**操作步骤**

1. 在DevEco Studio菜单栏，点击**Build > Upload Product。**若未登录，请点击**Sign in**登录华为开发者账号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/SnBpz81gTCC6IGivpJaKMA/zh-cn_image_0000002839099129.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=82BD094C6E67EEA8618536471EB264B6E8545ABC0C83DD4353D98B0F1A7CCE08)
2. 登录成功后，返回DevEco Studio进入软件包上传界面，确认用户名称和团队信息，在当前工程已构建的App包列表中选择需要上传的软件包，点击**Distribute App**开始上传。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/Q4Mn_VQvSROVLM14Zrg-1Q/zh-cn_image_0000002839179133.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9C55D5998FCD60EBC8B4D00595B8A5DC10E0389F1895F17F98DBCCEF0FEE4BF)
3. 选择所需的上传类型，上传类型包含AppGallery Connect、Testing Only、Custom三种，然后点击**Next**。
   * **AppGallery Connect**：将软件包上传到AGC用于测试和发布，同时上传符号表信息。
   * **Testing Only**：将软件包上传到AGC用于测试，同时上传符号表信息。
   * **Custom**：自定义上传配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/lWOJqeBgSi6-5jQBGhvCsg/zh-cn_image_0000002810979230.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CFC5909D3CD2F67FD60BF4A449ACDFA5EC43C646423F54E3AB40878A676CBBE)
4. 检查应用是否已在AGC注册或关联待发布的应用，未注册或未关联待发布的应用可在DevEco Studio中创建或关联。
   * 应用未在AGC注册，在窗口中配置应用名称、应用包名等信息，创建应用和发布应用，点击**Next**。
     + **Project**：项目名称，可创建新项目或选择团队已有项目。
     + **App type**：应用类型，从软件包中获取。
     + **App name**：应用名称。
     + **App package name**：应用包名，从软件包中获取。
     + **App category**：应用分类。
     + **Device Type**：设备类型。
     + **Language**：默认语言。

     各选项更多说明请参考[创建HarmonyOS应用](../doccenter-getting-started/agc-help-create-app-0000002247955506.md)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/sFcAjMFZQj2sVrB0J_q3KA/zh-cn_image_0000002811139226.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=D24A557A997A64A55EF1D55068B44AE25D6CB1A9D5663464B012F94B1F966B12)
   * 应用在AGC已注册但未关联创建待发布的应用，在窗口中配置**App name**（应用名称）、**App package name**（应用包名）、**Device Type**（设备类型）、**Language**（默认语言），点击**Next**，会同步在AGC上关联创建待发布的应用。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/JcgMpHoeRHytfgZJbn1r3Q/zh-cn_image_0000002839099131.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=D33CCD94DBA03356B35EF9379A33AC513AE147489A9A434558CBDFB066367B22)
   * 应用已在AGC注册并且已关联创建待发布的应用，选择**AppGallery Connect**或**Testing Only**的上传类型，会跳转至[步骤5](ide-publish-app.md#li9394131015012)选择软件包签名方式；选择**Custom**上传类型，会跳转至[步骤6](ide-publish-app.md#li107347590213)配置软件包的使用场景。
5. 选择软件包签名方式。
   * **Auto-sign and upload**：使用云管理证书和Profile，对应用重新签名后，上传至AGC。点击**Next**，会跳转至[步骤9](ide-publish-app.md#li1622222093211)查看软件包上传结果。
   * **Upload directly to AppGallery Connect**：不对应用重新签名，直接上传至AGC。点击**Next**，会跳转至[步骤8](ide-publish-app.md#li237845911450)检查软件包信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/_JXzG1xaT66Mx-711N9mbQ/zh-cn_image_0000002839179135.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=6401FF9D5BDCF8965A48811F289F2F2D3FEBCA1FD18C363560EC5789A7F2F114)
6. 配置软件包的使用场景，然后点击**Next**。
   * **Upload to AppGallery Connect for test and publish**：上传的软件包用于测试和发布。
   * **Upload to AppGallery Connect for test**：上传的软件包用于测试。
   * **Re-sign：**对软件包重新签名。
   * **Manage Build Version**：自动管理构建版本，Build Version值由AGC计算后更新。仅当勾选Re-sign选项时，可配置。
   * **Upload Symbol table**：上传符号表。

   若未勾选**Re-sign**，点击**Next**会跳转至[步骤8](ide-publish-app.md#li237845911450)检查软件包信息；若勾选**Re-sign**，点击**Next**会跳转至[步骤7](ide-publish-app.md#li3921152121718)进入签名配置界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/PnowkcQVQ8-CvPi25C6_zw/zh-cn_image_0000002810979232.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=281D110031763FC2CD83BA17ED4DEBFD3874DD841E4203C6FAC7C64B613C741E)
7. 选择签名管理方式。
   * **Automatically manage signing**：自动管理签名，使用云管理证书和Profile，对应用重新签名。
   * **Manually manage signing**：手动管理签名，开发者自行配置签名信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/0EypbUYKTdGoKuey2OPB4g/zh-cn_image_0000002811139228.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=9117F15B131E0127EF0A931DB001A2CD97C7578DB36002FC78F94BB19B4D193E)

   手动管理签名时，在Distribution Certificate选择**Create Certificate**（创建证书）或**Import Certificate**（导入证书），在Distribution Profile选择**Import Profile**（导入Profile）或**Download Profile**（下载Profile）。
   * **创建或导入证书**

     创建证书，操作界面如下，各选项含义和填写要求请参考[生成密钥和证书请求文件](ide-publish-app.md#section1079214271414)。创建完成后，在AGC申请[发布Profile](../app/agc-help-release-profile-0000002248341090.md)。

     导入证书，则需要导入本地已有的密钥库文件（.p12的密钥库文件）和证书（.cer文件）。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/jBtCpQV0RNSIhMG1ooP12Q/zh-cn_image_0000002839099133.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=77F49910BEA8417E1D4048C126D4501DE0CA9C6698750F7915154F06944811FC)
   * **导入或下载Profile**

     导入Profile，在本地选择与证书匹配的.p7b文件，或在AGC下载Profile后导入。

     下载Profile，开发者可以选择.p7b文件，选择后会从AGC下载到本地。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/bPubUjcLTRSm0sx6pFeeYw/zh-cn_image_0000002839179137.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FB626AAD79584C0F781E0D99BA9A5BEA8B21B32C868A6B21B1F5B2108B10DA2)
8. 检查软件包信息后，点击**Upload**上传软件包。

   如果[步骤6](ide-publish-app.md#li107347590213)勾选Re-sign并签名成功，在选择的软件包路径下会生成后缀为re-signed.app的软件包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/rUD7oHm0RtaPfXGrRL1BYg/zh-cn_image_0000002810979234.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=845A293D3CBE9A8AC428CE79EAFABEB275B4C3DBD77A2465293153BB774D1762)
9. 上传软件包成功后，点击**AppGallery Connect**可进入AGC查看软件包上传记录和检测结果，具体请参考[上传软件包](../app/agc-help-release-app-upload-pkg-0000002277983368.md)。点击**OK**，关闭上传页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/E4PokjCgS4OCF-3vHg6wJg/zh-cn_image_0000002811139230.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5571C6F137F2125A5F94877662FE7344F49C8BC84665B10580911206D6F58E7)

### 26.0.0版本

**约束与限制**

* 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。
* 该功能将会把您的应用包传至AppGallery Connect用于测试或上架。为了您的信息安全，请勿上传带有个人敏感信息的数据（如密码、源代码、私钥、调试安装包、业务日志等信息）。
* 仅支持上传工程build/outputs目录下的软件包，上传前请确保工程已构建App包。

**操作步骤**

1. 在DevEco Studio菜单栏，点击**Build > Upload Product。**若未登录，请点击**Sign in**登录华为开发者账号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/WmLa9IaET6yvAGc-TKbJFQ/zh-cn_image_0000002839099135.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FA7BDA9EC7FB10A4EC8359DE9ABCFB1EED2F9032C63898212B5EBF3EE68BA33)
2. 登录成功后，返回DevEco Studio进入软件包上传界面，确认用户名称和团队信息，在当前工程已构建的App包列表中选择需要上传的软件包，点击**Distribute App**开始上传。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/l3MLEXTKRli5ZnKY90Oqow/zh-cn_image_0000002839179139.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=49D61A292BFC1EC5346D72BA920F379CFEF998ED339B10A7A0C9C2F51ED47F9D)
3. 选择所需的上传类型，上传类型包含AppGallery Connect、Testing Only、Custom三种，然后点击**Next**。
   * **AppGallery Connect**：使用云管理证书和Profile，对应用重新签名；将软件包上传到AGC用于测试和发布，同时上传符号表信息。
   * **Testing Only**：使用云管理证书和Profile，对应用重新签名；将软件包上传到AGC用于测试，同时上传符号表信息。
   * **Custom**：自定义上传配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/tNnDkIC5TCSui-eIoiLDug/zh-cn_image_0000002810979236.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=1860AB5F1F1525E63848215F528E1AEA9AA3D3E7ACA0477C17205DE1F48DB685)
4. 检查应用是否已在AGC注册或关联待发布的应用，未注册或未关联待发布的应用可在DevEco Studio中创建或关联。
   * 应用未在AGC注册，在窗口中配置应用名称、应用包名等信息，创建应用和发布应用，点击**Next**。
     + **Project**：项目名称，可创建新项目或选择团队已有项目。
     + **App type**：应用类型，从软件包中获取。
     + **App name**：应用名称。
     + **App package name**：应用包名，从软件包中获取。
     + **App category**：应用分类。
     + **Device Type**：设备类型。
     + **Language**：默认语言。

     各选项更多说明请参考[创建HarmonyOS应用](../doccenter-getting-started/agc-help-create-app-0000002247955506.md)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/u0-BGibGT46wA3nvB2IQlg/zh-cn_image_0000002811139232.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCC2194286441A1D42906B034EBC0925F4D5CD3F0574764219E9B7F77EDFF589)
   * 应用在AGC已注册但未关联创建待发布的应用，在窗口中配置**App name**（应用名称）、**App package name**（应用包名）、**Device Type**（设备类型）、**Language**（默认语言），点击**Next**，会同步在AGC上关联创建待发布的应用。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/LFqIKb2KRbORAy8Lo4Hm0g/zh-cn_image_0000002839099137.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4C06FD49E540DA0784B137522EF6D3D64EEBDDE3E2293F3F4FE4E6EEBDF2BC6)
   * 应用已在AGC注册并且已关联创建待发布的应用，选择**AppGallery Connect**或**Testing Only**的上传类型，会跳转至[步骤8](ide-publish-app.md#li2176112416131)查看软件包上传结果；选择**Custom**上传类型，进入下一步配置软件包的使用场景。
5. 选择Custom上传类型，点击**Next**，进入签名配置界面。使用场景如下：
   * **Upload to AppGallery Connect for test and publish**：上传的软件包用于测试和发布。
   * **Upload to AppGallery Connect for test**：上传的软件包用于测试。
   * **Upload Symbol table**：上传符号表。
   * **Manage Build Version**：自动管理构建版本，Build Version值由AGC计算后更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/B0xGD4G-S_2ZrUQWVGF9kw/zh-cn_image_0000002839179141.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBB35B1FAFD88BA53736981B562056BE72D4021D024B943AB14B011139B0391A)
6. 选择签名管理方式。
   * **Automatically manage signing**：自动管理签名，使用云管理证书和Profile，对应用重新签名。
   * **Manually manage signing**：手动管理签名，开发者自行配置签名信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/pr8Fn8wIS_aCKsijdVPbOQ/zh-cn_image_0000002810979238.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=7962505DC9DB31F0B8F4AFCC15BB20F3840EB3AE7D98B6369E1FA05B5EED88D0)

   手动管理签名时，在Distribution Certificate选择**Create Certificate**（创建证书）或**Import Certificate**（导入证书），在Distribution Profile选择**Import Profile**（导入Profile）和**Download Profile**（下载Profile）。
   * **创建或导入证书**

     创建证书，操作界面如下，各选项含义和填写要求请参考[生成密钥和证书请求文件](ide-publish-app.md#section1079214271414)。创建完成后，在AGC申请[发布Profile](../app/agc-help-release-profile-0000002248341090.md)。

     导入证书，则需要导入本地已有的密钥库文件（.p12的密钥库文件）和证书（.cer文件）。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/E0-0pGBOR7a7m3c397TlEA/zh-cn_image_0000002811139234.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4B4DE5C9649D137B3B1E36B4ABDB96EBAC5A78BA241AE9CF066E35AE23699F4)
   * **导入或下载Profile**

     导入Profile，在本地选择与证书匹配的.p7b文件，或在AGC下载Profile后导入。

     下载Profile，开发者可以选择.p7b文件，选择后会从AGC下载到本地。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/ASiMffRCRROi6_BMAdoSiQ/zh-cn_image_0000002839099139.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=A09CC792CD7FDA45DEB41C6CA75B5B7BB05A28A513FFB1D92D94DDE246E274CF)
7. 签名成功后，在选择的软件包路径下会生成"re-signed.app"为后缀的软件包，检查软件包信息，点击**Upload**上传软件包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/vJmYHCwcSiWEBCOiH9CmfA/zh-cn_image_0000002839179143.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=55560419426A2B18E7FBEE047EBAD627D12EB06A508470D45B2A029B94AD611B)
8. 上传软件包成功后，点击**AppGallery Connect**可进入AGC查看软件包上传记录和检测结果，具体请参考[上传软件包](../app/agc-help-release-app-upload-pkg-0000002277983368.md)。点击**OK**，关闭上传页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/eaZpG2ERSCa8_t7JDXL-Qg/zh-cn_image_0000002810979240.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=82DEECC597F0EBE73C2D9C7EB811AF06FB21163862482D4E3B3369647B73F94F)

### 26.0.0以下版本

DevEco Studio 5.0.5.200版本开始，支持在DevEco Studio内上传应用软件包。上传软件包前，请先[创建应用](../app/agc-help-create-app-0000002247955506.md)。

**约束与限制**

* 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。
* 该功能将会把您的应用包传至AppGallery Connect用于测试或上架。为了您的信息安全，请勿上传带有个人敏感信息的数据（如密码、源代码、私钥、调试安装包、业务日志等信息）。
* 仅Build Mode为Release的应用支持上传软件包，且确保软件包已配置Release签名。

**操作步骤**

1. 在DevEco Studio菜单栏，点击**Build > Upload Product。**若未登录，请点击**Sign in**登录华为开发者账号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/7LKWiBrYSz-ptsn6lh7G_g/zh-cn_image_0000002811139236.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=D09ADD1403F08DA8E3DFE64C36ED9CB4482DFED4800BE6FBA57AF11F04481FFF "单击放大")
2. 登录成功后，返回DevEco Studio进入软件包上传界面。确认当前工程的product信息，选择需要上传的软件包类型，点击**OK**开始上传。
   * 若当前上传的软件包仅做测试发布，请选择**Generate app package and upload it to AppGallery Connect for test**。
   * 若软件包需要在全网正式发布，请选择**Generate app package and upload it to AppGallery Connect for test and publish**。

   **说明** 

   * 如需上传符号表信息，请勾选**Upload your app's symbols**选项。
   * 上传的product可以通过点击DevEco Studio编辑区域右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/q9AhW_OoT9OHG65YXniAfA/zh-cn_image_0000002839099141.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=735870E18258425FA1656B64BDE99F18F9E9A90A193974BBBA19778539A82745)图标进行查看及切换。
   * 可通过app.json5中bundleName/versionName字段修改当前product对应的包名/版本号信息。必须使用当前开发者账号下已在AppGallery注册且真实存在的包名。
   * Build Version值由AGC计算后回传填入。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/L2eqc43SQ6eegc-W_4MDaQ/zh-cn_image_0000002839179145.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=0351036ECEA9021B17705EEE38F7A338236EFBD23E50D356C2786DAEC4D57F87)
3. 上传完成后，出现云测试的结果，点击**View Full result in AppGallery Connect**可进入AGC查看软件包上传记录和检测结果，具体请参考[上传软件包](../app/agc-help-release-app-upload-pkg-0000002277983368.md)。点击**Close**关闭上传页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/dxcRfEOgQSutwjZlzkuhjA/zh-cn_image_0000002810979242.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD2DC9C86737F5822324A3DADBC8D421634E70515C8D956EA010CCB89D260BD3)

## 发布.app文件到应用市场

将HarmonyOS应用/元服务打包成.app文件后上架到应用市场，发布详细操作指导请参考[发布HarmonyOS应用](../app/agc-help-release-app-0000002271695230.md)或[发布元服务](../app/agc-help-release-atomic-0000002327731065.md)。

## 附录

### CertificateTool下载

| 平台 | 包名 | 版本号 | SHA256校验码 | 更新时间 |
| --- | --- | --- | --- | --- |
| Windows(64-bit) | [certificate-tool-windows-x64-1.0.0.1.zip](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_package_901_9/92/v3/aqVWHUspRTO9BJKZ-5NULQ/certificate-tool-windows-x64-1.0.0.1.zip?HW-CC-KV=V1&HW-CC-Date=20260420T021601Z&HW-CC-Expire=315360000&HW-CC-Sign=71B0174C33B7E64463BA3D3E0530998CF4FDEB56D80C6F177BAED3E8E7488750) | 1.0.0.1 | dee6c2ae3b300fd7450bbeb2aadd96f1099ee5235ae627afcfad9b3ed3ded7da | 2026/04/20 |
| Mac(64-bit) | [certificate-tool-mac-x64-1.0.0.1.zip](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_package_901_9/bc/v3/l9egptIHRIyxS4tM_SPzuQ/certificate-tool-mac-x64-1.0.0.1.zip?HW-CC-KV=V1&HW-CC-Date=20260420T021701Z&HW-CC-Expire=315360000&HW-CC-Sign=A3B7F4BA42F7790DDA25A916B3EEFDDA52C905DCCE85D362AF4A576F152FFC67) | 1.0.0.1 | 8afc53e6714cb7e8840114065012b5f706c265c056491c240e5433be311bf084 | 2026/04/20 |
| Mac(ARM64) | [certificate-tool-mac-arm64-1.0.0.1.zip](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_package_901_9/90/v3/TeaUV0NbSvSx15zqhZRY0Q/certificate-tool-mac-arm64-1.0.0.1.zip?HW-CC-KV=V1&HW-CC-Date=20260420T021801Z&HW-CC-Expire=315360000&HW-CC-Sign=604E5AA8AFCCE2FF2127308E0F94B0830DB8E52C24DFF0AA5E0118E55EAAA878) | 1.0.0.1 | 07283684624b11c2db0c2ce2654729b5114b3085df68736a43967eda247a7b4e | 2026/04/20 |
