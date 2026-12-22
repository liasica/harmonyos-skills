---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/appgallery-kit-faq-0019
title: 应用发布签名证书与配置文件常见问题
breadcrumb: FAQ > 应用服务开发 > 应用市场服务（AppGallery Kit） > 常见问题 > 应用发布签名证书与配置文件常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:06+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:fd1eb8b2eaa22c4b81296357b2e7f358346ea1b9ee502c7f247567a1c032e794
---

**Q：使用[指定设备发布](../app/agc-help-internal-test-0000002270709477.md)发布应用，在使用[构建Deeplink实现下载应用](../app/agc-help-internal-test-release-app-0000002260691994.md)生成应用描述文件（例如：manifest.json5，文件名可自定义）时，需要获取描述文件签名（即sign字段），应该如何获取sign的值呢？**

**A：**解决方案如下：

1. 描述文件不是由项目生成，但可以通过应用的module.json5和app.json5文件生成，具体字段可以参考[构建Deeplink实现下载应用](../app/agc-help-internal-test-release-app-0000002260691994.md)说明，并根据实际情况手动填写对应的参数，保存到本地即可。
2. 获取packageHash：对编译打包后的[HAP](../harmonyos-guides/hap-package.md)/HSP安装包文件计算SHA256哈希值，将结果填入manifest.json5的packageHash字段。可使用命令certutil -hashfile PATH SHA256获取，其中PATH表示包路径。
3. 描述文件生成后保存本地，参照如下命令生成描述文件签名sign：

```screen
java -jar manifest-sign-tool-1.0.0.jar -operation sign -mode localjks -inputFile D:old_manifest.json5 -outputFile D:\new_manifest.json5 -keystore D:internaltest.p12 -keystorepasswd Abc123456 -keyaliaspasswd Abc123456 -privatekey internaltest
```

其中：

1. operation为操作类型，生成签名时为sign，验证签名时为verify；
2. mode为获取签名的模式，本地为localjks，远端为remote，参考示例选择localjks；
3. inputFile为需要生成签名描述文件路径，参考示例为D:old\_manifest.json5；
4. outputFile为输出的带sign的描述文件路径，参考示例为D:\new\_manifest.json5；
5. keystore为p12密钥文件路径，对应[生成密钥和证书请求文件](../harmonyos-guides/ide-publish-app.md#section1079214271414)中的keystore Name(\*.p12)，参考示例为D:internaltest.p12；
6. keystorepasswd为密钥文件密码，对应[生成密钥和证书请求文件](../harmonyos-guides/ide-publish-app.md#section1079214271414)的Key store Password，参考示例为Abc123456；
7. keyaliaspasswd为私钥的密码，对应[生成密钥和证书请求文件](../harmonyos-guides/ide-publish-app.md#section1079214271414)的Key password，参考示例为Abc123456；
8. privatekey为私钥的别名，对应[生成密钥和证书请求文件](../harmonyos-guides/ide-publish-app.md#section1079214271414)的Alias，参考示例为internaltest；
9. keystorepasswd、keyaliaspasswd和privatekey并非固定值，需替换为生成密钥和证书请求文件时设置的实际值。

   **说明** 

   执行operation指令时，其中old\_manifest.json5的sign字段无需填写，生成的new\_manifest.json5会自动补充，以下为执行前后示例：

   old\_manifest.json5：

   "sign": "描述文件签名"

   new\_manifest.json5：

   "sign": "MEUCIEl\*\*\*\*4AVZyWFc="

   **须知** 

   低版本的JDK会限制加密强度并产生报错，需要升级JDK到1.8.0.3\*或更高版本（不包括java11的版本）。

**Q：指定设备发布时提示错误码10019：描述文件验签失败，如何处理？**

**A：**检查描述文件的签名密钥与安装包的签名密钥，确保二者保持一致。使用签名工具进行本地验证，获取签名后的描述文件（如manifest.json5），执行如下命令进行验签：

```screen
java -jar manifest-sign-tool-1.0.0.jar -operation verify -inputFile C:xxxmanifest.json5 -keystore C:xxxinternaltest.p12 -keystorepasswd internaltest
```

其中operation为操作类型，验证签名时为verify；inputFile为需要验签的manifest.json5文件路径；keystore为p12密钥文件路径；keystorepasswd为密钥文件密码。manifest-sign-tool-1.0.0.jar可通过[验签工具](https://gitee.com/arkin-internal-testing/internal-testing)获取。特别注意安装包有多产物和多签名密钥的情况，需确保描述文件签名时使用的签名密钥p12和安装包使用的签名密钥一致。更多内容可参考[文档](https://developer.huawei.com/consumer/cn/blog/topic/03227263850098410)。

**Q：在Mac环境下执行签名命令时提示缺少jar包，如何处理？**

**A：**在Mac环境下使用manifest-sign-tool-1.0.0.jar生成签名时，可能会缺少部分依赖的jar包。需要手动补齐缺失的jar包后重新执行签名命令即可正常生成。

**Q：每次生成的描述文件中sign值都不同，是否正常？**

**A：**每次生成的sign值不同属于正常现象。签名过程中包含时间戳等信息，因此每次执行签名命令生成的sign值都是唯一的。只要使用相同的签名密钥，生成的描述文件均可通过验签。

**Q：每次重新打包后是否需要重新生成packageHash和sign？**

**A：**需要。packageHash是对HAP/HSP文件计算SHA256得到，每次打包都会变化。sign由包含packageHash在内的多个字段参与计算生成，因此每次打包后packageHash变化会导致sign必须重新生成。必须先更新packageHash，再生成sign。生成sign使用的.p12密钥文件必须与安装包的签名密钥保持一致，否则验签失败报错10019。

**Q：指定设备发布构建Deeplink实现下载应用的配置信息中有sign字段，而发布In-house应用构建Deeplink实现下载应用的配置信息中没有sign字段，是什么原因？**

**A：**指定设备发布与[发布In-house应用](../app/agc-help-inhouse-0000002281532696.md)虽然存在部分复用的情况，但两者场景完全不一样，从申请证书、是否绑定设备、验证、体验等方面都存在区别。指定设备发布通过sign字段进行签名认证，发布In-house应用通过联网验证进行签名认证。因此，指定设备发布必须要配置sign字段，不配置应用无法下载安装。关于sign字段是否必填可参考[常见FAQ](../doccenter-dev-faq/faqs-appgallery-80.md#section1428915141692)。

**Q：预置应用使用了自定义签名和HarmonyOS 开发者中心证书打包，同时开发中需要调用定时任务、闹钟等依赖APPID的系统能力。是否需要先在HarmonyOS 开发者中心创建应用？**

**A：**是的，需要先在HarmonyOS 开发者中心创建应用以获取APPID。

APPID是应用开发与发布的关键要素，是识别应用的唯一标识。

无论应用是否上架华为应用市场，都必须在HarmonyOS 开发者中心中创建HarmonyOS应用，以此生成合法且唯一的APPID。

参考文档：[创建HarmonyOS应用](../app/agc-help-create-app-0000002247955506.md)。

**Q：重新生成发布profile（发布配置文件）的应用，是否可以覆盖安装之前发布的应用？**

**A：**重新生成profile发布的应用，安装不会受到影响，是可以覆盖安装之前发布的应用。

**Q：发布profile重新添加ACL（访问控制列表）权限后是否需要更换数字证书（.cer）？**

**A：**发布profile重新添加ACL权限不会影响数字证书（.cer），所以不用更换数字证书，但是profile需要重新下载使用。

**Q：HarmonyOS开发者中心平台cer证书被删除，导致profile证书失效，本地csr（证书签名请求）文件也被删除，重新生成一套新的证书会影响已上架的版本吗？**

**A：**APPID不变的情况下重新生成一套证书不会影响应用升级。如果APPID发生变化则需要确保密钥库文件（.p12）不变。

**Q：HarmonyOS开发者中心平台重新生成profile成功后有下载按钮，为什么一段时间后刷新网页下载按钮消失？**

**A：**出于对开发者信息安全的考虑，profile证书仅更新当天可下载。

**Q：CSR更新是否支持覆盖安装？**

**A：**CSR更新后支持覆盖安装，但需满足以下三个前提条件：1. APPID不变；2. 新签名证书指纹与设备上已安装应用的签名证书指纹一致；3. profile文件同步更新。

**Q：更新整套证书（CSR、p12、p7b）后是否会影响线上老用户从应用市场升级应用？**

**A：**更新整套证书发布新版本不会影响老用户从应用市场升级应用，但需满足包名、APPID、分发类型一致。
