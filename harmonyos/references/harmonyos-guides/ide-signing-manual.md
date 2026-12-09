---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual
title: 手动签名
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 配置调试签名 > 手动签名
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:17+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:116f32646b2046214d93b6fd24aacdd4f27bf9f38bc20ddffab7ff6a3b4adb55
---

## 功能介绍

HarmonyOS应用/元服务通过数字证书（.cer文件）和Profile文件（.p7b文件）来保证应用/元服务的完整性。在申请调试证书和调试Profile文件前，需要通过DevEco Studio生成密钥（存储在格式为.p12的密钥库文件中）和证书请求文件（.csr文件）。

**基本概念**

* **密钥**：格式为.p12，包含非对称加密中使用的公钥和私钥，存储在密钥库文件中，公钥和私钥用于数字签名和验证。
* **证书请求文件**：格式为.csr，全称为Certificate Signing Request，包含密钥对中的公钥和通用名称、组织名称、组织单位等信息，用于向AppGallery Connect申请数字证书。
* **数字证书**：格式为.cer，由华为AppGallery Connect颁发。
* **Profile文件**：格式为.p7b，包含HarmonyOS应用/元服务的包名、数字证书信息、描述应用/元服务允许申请的证书权限列表，以及允许应用/元服务调试的设备列表（如果应用/元服务类型为Release类型，则设备列表为空）等内容，每个应用/元服务包中均必须包含一个Profile文件。

## 生成密钥和证书请求文件

**DevEco Studio 6.1.0 Beta2及以上版本**

1. 在主菜单栏单击**Build > Generate Key** **and CSR**。
2. 在**Generate Key** **and CSR**界面，可以单击**Select an existing key**选择已有的密钥库文件（存储有密钥的.p12文件），若没有密钥库文件则进行填写。下面以新创建密钥库文件为例进行说明。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/XduhUjChS0OzyhGo_XZcbA/zh-cn_image_0000002792862780.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=C60CCEBAF4F04E7B2E7D13C121718997DC68E47013F4E9F031B02CEBE9BECEB1)
3. 在**Generate Key**窗口，填写密钥库信息后，点击**Next**。
   * **Keystore Name**：填写p12文件名称，仅允许包含字母、数字、下划线（\_）、中划线（-）、句号（.）。
   * **Select file save path**：设置密钥库文件存储路径。
   * **Key store password**：设置密钥库密码，必须由大写字母、小写字母、数字和特殊符号中的两种以上字符的组合，长度至少为8位。请记住该密码，后续签名配置需要使用。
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

     First and last name、Organizational unit、Organization、City or locality、State or province填写要求小于64个字符，不可使用双引号（"）、斜杠（\）、反引号（`）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/8Y1sZlhGSDqoUvQeL1dpPw/zh-cn_image_0000002821822683.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F286B38BB684DFC14C7086BDE0B43F84F71962DEA8DFA78B9B11303E1326C39)
4. 在**Generate** **Certificate Request File (CSR)**窗口，设置CSR文件名和CSR文件存储路径后，点击**Finish**。
   * **CSR File Name**：填写CSR文件名称，仅允许包含字母、数字、下划线（\_）、中划线（-）、句号（.）。
   * **Select file save path**：设置CSR文件存储路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/mxCFN26vR763c8hWsP4JrA/zh-cn_image_0000002792862784.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFC210F82CD3AA8958FE65CC18E409CB9C776427F637262F1910D31C8A57505C)
5. 创建CSR文件成功，可以在存储路径下获取生成的密钥库文件（.p12）、证书请求文件（.csr）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/VyhoNP4-SgG6T9nVXOLERQ/zh-cn_image_0000002793022740.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3BA7F1D308217C6C43FF7EACFA64DC8733CEA72818CF47CF1BBBDAFD6BB7C6A "单击放大")

**DevEco Studio 6.1.0 Beta2以下版本**

1. 在主菜单栏单击**Build > Generate Key** **and CSR**。

   **说明** 

   如果本地已有对应的密钥，无需新生成密钥，可以在**Generate Key**界面中单击下方的Skip跳过密钥生成过程，直接使用已有密钥生成证书请求文件。
2. 在**Key store file**中，可以单击**Choose Existing**选择已有的密钥库文件（存储有密钥的.p12文件）；如果没有密钥库文件，单击**New**进行创建。下面以新创建密钥库文件为例进行说明。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/WRt7zpGTRymoLFweHsIMzA/zh-cn_image_0000002793022744.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=8579CAC7FACC4E86E8C6FBB94D2A44E0588BB8878031F0ED382096FA3C1D4796)
3. 在**Create Key Store**窗口，填写密钥库信息后，单击**OK**。
   * **Key store file**：设置密钥库文件存储路径，并填写p12文件名。
   * **Password**：设置密钥库密码，必须由大写字母、小写字母、数字和特殊符号中的两种以上字符的组合，长度至少为8位。请记住该密码，后续签名配置需要使用。
   * **Confirm password**：再次输入密钥库密码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/1VZfXWYXQfapS3D6ZiYptA/zh-cn_image_0000002821742683.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=02664F871D8C31C99326DA142B4F81E08DD391BA18CF8BE6400CB16446E32C07)
4. 在**Generate Key** **and CSR**界面，继续填写密钥信息后，单击**Next**。
   * **Alias**：必填，别名，用于标识密钥名称。请记住该别名，后续签名配置需要使用。
   * **Password**：必填，密码，与密钥库密码保持一致，无需手动输入。
   * **Validity(years)：**选填，证书有效期，建议设置为25年及以上，覆盖应用/元服务的完整生命周期。
   * **First and last name：**选填，通用名称，可填写应用名称或开发者姓名等。
   * **Organizational unit**：选填，组织单位，可填写部门名称或个人开发等。
   * **Organization：**选填，组织名称，可填写公司全称或开发者姓名等。
   * **City or locality：**选填，城市或地区。
   * **State or province：**选填，州或省。
   * **Country code(XX)：**选填，[国家码](../app/agc-help-connect-api-appendix-countrycode-0000002236201362.md)。

   **说明** 

   First and last name、Organizational unit、Organization、City or locality、State or province要求：字符长度为（0，64），且不可使用双引号（"）、斜杠（\）、反引号（`）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/u01oZx4SSOiEMHUf8OpLbA/zh-cn_image_0000002793022748.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=F22665CF7A55534F56666CD31D195D17DCCE0C645D3A8687245E1A810801EF44)
5. 在**Generate Key** **and CSR**界面，设置CSR文件存储路径和CSR文件名。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/TRQA_U36Q1qqP1hg9rCGqw/zh-cn_image_0000002821822685.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=C85ABA2BDA718C9021D068CA70C0ECFB0214EF9E1B7A71024E936146489B08E7)
6. 单击**Finish**，创建CSR文件成功，可以在存储路径下获取生成的密钥库文件（.p12）、证书请求文件（.csr）和material文件夹（存放密码加密材料等）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/gjMNCtWvQQ65h-Ns8W3dew/zh-cn_image_0000002793022752.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=2307E6D4F617F7CEC1DD145EBDABA2B5291236C04F5758FE290D92CDA0BECD50)

## 申请调试证书

使用上述生成的证书请求文件（.csr），在AGC中申请和下载调试证书，将生成的证书保存至本地，供申请调试Profile文件使用，具体请参考[申请调试证书](../app/agc-help-debug-cert-0000002283256797.md)。

**说明** 

如您未在AGC中注册该应用，申请前需要在AGC中注册，具体请参考[创建HarmonyOS应用](../app/agc-help-create-app-0000002247955506.md)。

## 申请调试Profile文件和添加权限信息

1. （可选）如需使用ACL权限，在AGC中[申请ACL权限](../app/agc-help-apply-acl-0000002394212138.md)。同时，在DevEco Studio配置文件中添加权限信息。

   **说明** 

   * 若应用因特殊场景要求使用受限开放权限，请务必在此步骤进行申请，否则应用将在审核时被驳回。受限开放权限可申请的特殊场景请参考[受限开放权限](restricted-permissions.md)。
   * 确保应用申请受限开放权限时提供的场景和功能信息准确。如果应用内使用的受限开放权限超出您申请的范围，或申请权限后使用的功能和场景超出可使用的范围，将影响应用上架。

   在需要使用权限的模块的module.json5（Stage模型）/config.json（FA模型）文件中添加“requestPermissions”/“reqPermissions”字段，并在字段下添加对应的权限名等信息，以在Stage模型工程中增加"ohos.permission.ACCESS\_DDK\_USB"权限为例。

   ```screen
   {
     "module": {
       "requestPermissions": [{
         "name": "ohos.permission.ACCESS_DDK_USB",
       }],
     }
   }
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/RX54WRDCSnugMZ3OX2RUyw/zh-cn_image_0000002821742693.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=E66B7047DBBA52A88703EB0F735190D9D93AFDE781FFB5E8F54F0899958B026C)
2. 使用上述生成的调试证书，在AGC中申请和下载Profile，将生成的Profile保存至本地，供配置签名使用，具体请参考[申请调试Profile](../app/agc-help-debug-profile-0000002248181278.md)。

## 配置签名信息

1. 在**File >** **Project Structure >** **Project > Signing Configs**窗口中，取消勾选“Automatically generate signature”和“Associate with registered application”，分别配置密钥(.p12文件)、Profile(.p7b文件)和数字证书(.cer文件)的路径等信息，配置完毕后点击**Apply**。
   * **Store file**：选择密钥库文件，文件后缀为.p12，该文件为[生成密钥和证书请求文件](ide-signing-manual.md#section1245916381106)中生成的.p12文件。
   * **Store password**：输入密钥库密码，该密码与[生成密钥和证书请求文件](ide-signing-manual.md#section1245916381106)中填写的密钥库密码保持一致。
   * **Key alias**：输入密钥的别名信息，与[生成密钥和证书请求文件](ide-signing-manual.md#section1245916381106)中填写的别名保持一致。
   * **Key password**：输入密钥的密码，与[生成密钥和证书请求文件](ide-signing-manual.md#section1245916381106)中填写的**Store Password**保持一致。
   * **Sign alg**：签名算法，固定为SHA256withECDSA。
   * **Profile file**：选择[申请调试Profile和添加权限信息](ide-signing-manual.md#section201901445352)中生成的Profile文件，文件后缀为.p7b。
   * **Certpath file**：选择[申请调试证书](ide-signing-manual.md#section294112511046)中生成的数字证书文件，文件后缀为.cer。

   **说明** 

   * Store file、Profile file、Certpath file三个字段支持配置相对路径，以项目根目录为起点，配置文件所在位置的路径名称。
   * 密钥库文件、密钥库密码、密钥别名、密钥密码、Profile文件、数字证书文件必须配套使用，否则会导致签名失败。若失败请根据报错信息进行修改，再进行签名。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/6HG3IWadSP26XpOGgHgLJQ/zh-cn_image_0000002821742689.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=7017532745F82A86DB9C294752D97EF5236B2913C0443FADC6FC82E5E6143403)
2. 配置完成后查看签名信息。

   方式一：配置完成后，将鼠标悬停在**Provisioning Profile: DevEco Manage Profile**后![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/CdbYE8woRhGL7N6AhLV93g/zh-cn_image_0000002792862776.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=81E230B30364A4AC71B8F00A4A52988A93C0F50A1749C614FBE5E5C981A61C86)，可查看证书有效期、包名（bundle name）、企业名称（common name）、ACL权限（acl）、开放能力（capability）相关信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/xSqws2SUTHmNHU2Kcv-R8g/zh-cn_image_0000002792862772.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BDA0EBB9CF3139C62FC42B812096A19215232533B8C3B69C043EDA840B70DE9)

   方式二：26.0.1之前版本，进入工程级build-profile.json5文件，在“signingConfigs”下查看到配置成功的签名信息。从26.0.1版本开始，根据${default}所在的签名文件（build-profile.json5/sign-config.json5）进行查看。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/DotBBIC0SqGXH-vQEqQIeg/zh-cn_image_0000002821742681.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C31B3E5D27920011B5D2E64490B466778F335ACA6F246551549D6BC03EEEFD2 "单击放大")
