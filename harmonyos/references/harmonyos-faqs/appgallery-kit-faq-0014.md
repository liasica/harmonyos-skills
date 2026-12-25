---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/appgallery-kit-faq-0014
title: In-house应用发布与安装问题排查
breadcrumb: FAQ > 应用服务开发 > 应用市场服务（AppGallery Kit） > 常见问题 > In-house应用发布与安装问题排查
category: harmonyos-faqs
scraped_at: 2026-12-25T08:08:14+08:00
doc_updated_at: 2026-12-24
content_hash: sha256:199f87fe2653cec1e4d1e172ab13e34f91e6e589277db72393d9207efee886b7
---

**Q：一般来讲，HarmonyOS应用需要上架应用市场才可以进行安装。对于仅在企业内部分发的应用，如何实现不上架应用市场也能分发？**

**A**：具体操作步骤如下：

1. 完成账号的注册和实名认证，获取分发资格。详细的操作步骤可参考[准备工作](../app/agc-help-inhouse-0000002281532696.md#section6267104872410)。

   **说明** 

   为避免权限冲突，需要重新申请In-house账号，不可与用于上架应用市场的普通开发者账号混用。

   In-house账号用于调试或发布In-house应用，不可用于调试或发布需上架华为应用市场的应用。
2. 申请[In-house发布证书](../app/agc-help-inhouse-cert-0000002248337770.md)和[In-house发布Profile](../app/agc-help-inhouse-profile-0000002283340021.md)。
3. [编译打包应用](../app/agc-help-inhouse-0000002281532696.md#section16967123194110)。

   **说明** 

   In-house应用仅支持编译HAP和应用内HSP包。

4. [构建Deeplink实现下载应用](../app/agc-help-inhouse-0000002281532696.md#section74503017418)。
   * 将编译得到的各个HAP/HSP包上传至您的服务器或第三方云上，获取HAP/HSP包下载URL，下载URL建议以"https"开头。
   * 基于应用信息生成应用描述文件。
   * 将生成的应用描述文件上传至您的服务器或第三方云上，并获取该文件的下载URL。
   * 将应用描述文件URL构建成Deeplink用于下载应用。

     **说明** 

     Deeplink仅支持页面点击行为触发拉起，不支持地址栏输入Deeplink拉起或HTML头文件自动拉起。

     仅支持华为浏览器拉起，且从华为浏览器拉起的所有行为，均需判断是否有用户点击行为，确认用户点击才允许拉起。

     Deeplink格式：store://enterprise/manifest?url=https://xxx.xxx/xxx.json5。
   * 服务器提供应用描述文件和安装包的https下载链接，并且下载链接中的域名不支持IP地址。
   * 应用描述文件和安装包的下载链接，均需要支持通过HEAD方式请求返回文件大小。
   * 自签证书需安装对应的CA证书，且有效期不超过13个月，超期请及时更换。
   * 服务器需支持分片下载能力。

5. 使用过程中可以参考[下载错误码](../app/agc-help-inhouse-0000002281532696.md#section13508931122415)和[安装错误码](../app/agc-help-inhouse-0000002281532696.md#section1569344319598)进行问题分析。

**Q：应用无法安装，提示：安装包解析失败，无法验证应用。请联系开发者获取更多帮助（错误码：99999），如何排查？**

**A：**可以通过以下两点进行分析：

1. 检查描述文件的JSON格式是否有误，确保文件内容是JSON格式，无额外字符或者字段。
2. 检查packageHash值是否正确，确保使用certutil -hashfile PATH SHA256获取，其中PATH表示包路径。

**Q：In-house应用，已配置icons链接，为什么下载的时候显示还是默认图标？**

**A：**描述文件中的icons字段中两个图标字段"normal"和"large"链接需一致，且需要以https开头。

**Q：In-house应用在编译构建HAP时能否将多个module打包到HAP包中？**

**A：**如果这些module的构建产物是HAP或HSP包，则无法将它们打包进同一个HAP包中。需要单独编译成HAP或HSP包，然后分别配置下载链接、生成应用描述文件并上传至服务器。如果module是har模块，编译时会被应用直接打入包体中，不需要单独编译发布。

**Q：在In-house的描述文件和[指定设备发布](../app/agc-help-internal-test-0000002270709477.md)描述文件有什么区别，其中的sign（描述文件签名）字段是否需要配置？**

**A：**In-house的描述文件和指定设备发布的描述文件配置项基本一致。但指定设备发布必须要配置sign（描述文件签名）字段，不配置应用无法下载安装。In-house发布描述文件中sign字段是可选的，不配置不会影响应用下载安装。

**Q：In-house应用安装报错：提示无法验证，需要联网验证才可运行。日志信息：{"rtnDesc":"TSMS ts verify failed.","rtnCode":636001}，是什么原因？**

**A：**时间未同步导致。证书验证时，需要确保客户端本地时间和服务器时间同步，才可以验证安装。

**Q：构建类型为Release/Debug的App包配合调试签名，能否通过HDC命令安装？**

**A：**可以。在build-profile.json5文件中将app/products/buildOption/packOptions/appWithSignedPkg配置为true，生成带签名的App包后，使用命令行hdc install xxx-signed.app进行安装。

**Q：In-house证书编译的Release包能否通过HDC命令安装？**

**A：**不支持。In-house证书属于发布证书的一种，不允许通过HDC命令直接安装到本地。HDC仅限于开发活动阶段的应用程序安装调试，不建议扩散到普通消费者场景。

**Q：In-house应用的双升单场景能否实现数据迁移？**

**A：**可以。双升单之后应用不会自动下载，需要用户点击应用图标以后，跳转到对应的链接下载，下载安装完成后会进行数据迁移。

**Q：内网环境下，异地测试人员无法通过命令行安装应用，如何实现下载安装？**

**A：**可以通过以下两种方式实现：

1. 参考[指定设备发布](../app/agc-help-internal-test-0000002270709477.md)，通过内网Wi-Fi走Deeplink方式拉起下载，并配置对应的访问关系。
2. 使用In-house发布方式，将应用包及应用描述文件上传至内网服务器，测试人员通过Deeplink下载安装。需注意测试版本与实际发布版本保持一致。

**Q：In-house应用能否在其他设备上离线安装？**

**A：**企业应用仅支持在搭载了HarmonyOS电脑专业版、企业版的擎云系列设备上分发安装。

**Q：In-house应用通过Deeplink在PC端安装报错10009，如何处理？**

**A：**错误码10009表示modules字段值不符合规则，即实际安装设备与描述文件不符。可先排查问题设备是否为PC，而不是MatePad Edge类二合一平板（deviceType为tablet而非2in1）或其他非PC设备。排查时可让用户提供“设置>关于本机”页面的截图，根据截图中的型号名称等信息确认设备类型。若问题设备为PC，在应用描述文件的deviceType字段中添加2in1设备类型，然后重新上传描述文件即可；如需支持手机、平板设备，需在modules配置文件的deviceTypes字段中进行添加。安装报错可参考[下载错误码](../app/agc-help-inhouse-0000002281532696.md#section13508931122415)进行排查。

**Q：In-house账号能否用于定向应用发布？**

**A：**In-house账号只能发布In-house应用，不支持定向应用发布。如需定向应用发布，请更换非In-house账号，具体可参考[定向应用发布](../app/agc-help-private-release-0000002353433008.md#section1348983711465)。

**Q：In-house发布时访问下载链接报错10015，如何处理？**

**A：**请排查域名配置是否正确，确保下载链接的域名已在服务器端正确配置且可正常访问。更多错误码信息可参考[下载错误码](../app/agc-help-inhouse-0000002281532696.md#section13508931122415)。

**Q：In-house应用的发布证书丢失如何处理？**

**A：**需要废除旧证书并重新申请新的发布证书和Profile，具体步骤如下：

1. 在证书列表中找到对应的发布证书，点击"废除"按钮将其删除。废除前请确保该证书未被其他应用使用，否则会影响其他应用的签名。
2. 在DevEco Studio中重新生成证书请求文件（CSR），然后前往HarmonyOS 开发者中心申请新的[In-house发布证书](../app/agc-help-inhouse-cert-0000002248337770.md)，并下载新的证书文件和对应的签名库文件。
3. 在HarmonyOS 开发者中心中申请新的[In-house发布Profile](../app/agc-help-inhouse-profile-0000002283340021.md)，关联新申请的发布证书。
4. 在DevEco Studio中配置新的签名信息（包括新证书和Profile），然后重新编译生成应用包。
5. 使用新生成的应用包在HarmonyOS 开发者中心提交新版本上架。

   **说明** 

   旧证书废除后，之前安装的应用将无法更新，需要卸载后重新安装使用新证书签名的应用。

**Q：多个不同开发主体的应用能否部署到同一台服务器进行In-house发布？如何处理账号申请和打包？**

**A：**In-house发布的服务器本质是静态文件下载服务器，不校验应用的开发主体，因此不同主体开发的应用可以共存于同一台服务器。各开发主体独立完成账号申请、证书签名和打包，签名后的应用包统一上传至同一台服务器供内部用户下载安装。服务器仅承担文件托管和下载分发职责，不参与签名流程。同一个开发者账号下，多个应用可以共用同一个In-house发布证书进行打包，但每款应用需要单独申请对应的Profile文件，Profile（.p7b文件）与包名强绑定，创建Profile时必须选择对应的应用名。

**Q：In-house应用上架是否需要经过应用市场审核？是否需要提供账号密码或应用录屏之类的操作？**

**A**：In-house应用不走应用市场分发，不需要经过应用市场审核，但需要完成In-house应用发布相关账号及应用权限申请，具体可参考[发布In-house应用](../app/agc-help-inhouse-0000002281532696.md)。

**Q：企业内部应用（内网使用，不接入公网），使用MDM分发，还需要申请In-house发布资格吗？**

**A：**不需要。企业内部应用通过MDM（EMM控制台）分发时，无需申请In-house发布资格。[MDM分发](../harmonyos-guides/mdm-kit-guide.md)和[In-house发布](../app/agc-help-inhouse-0000002281532696.md)是HarmonyOS生态下两条相互独立的企业应用分发路径：

1. In-house发布（企业内部分发）：应用包上传至企业自有服务器或第三方云，员工通过Deeplink下载安装。该路径需要提前完成In-house发布资格申请（专用开发者账号+权限审核），使用“[组织内部发布证书](../app/agc-help-inhouse-cert-0000002248337770.md)+[组织内部发布Profile](../app/agc-help-inhouse-profile-0000002283340021.md)”签名。
2. MDM分发（企业管理分发）：通过EMM控制台向受管设备推送应用（可按设备SN指定，支持设备重置后自动下载部署）。该路径使用“[企业MDM应用发布证书](../app/agc-help-enterprise-mdm-cert-0000002283256801.md)+[企业MDM应用发布Profile](../app/agc-help-enterprise-mdm-profile-0000002248341094.md)”签名，无需In-house发布资格。应用选择MDM分发方式时，按企业MDM发布证书体系签名即可，与In-house发布资格无关。

**Q：In-house应用通过Deeplink下载报错10006，如何处理？**

**A**：该问题由应用描述文件中的字段名称及取值格式不符合规格导致，可按以下方式处理：

1. 将应用描述文件中的compatibleSdkVersion写成minAPIVersion，两者基本等同，key值变化后原字段无法被识别，正确配置示例：

   ```json
   "minAPIVersion": "5.0.5(17)",
   "targetAPIVersion": "26.0.0"
   ```
2. 自动生成的targetAPIVersion字段值格式为"26.0.0(26)"，不符合规格要求，需去掉其中的(26)，写成"26.0.0"。
3. 上述修改需在基于应用信息生成的应用描述文件中进行，而不是直接修改build-profile.json5文件中的参数，具体可参考[构建Deeplink实现下载应用](../app/agc-help-internal-test-release-app-0000002260691994.md)。更多错误码信息可参考[下载错误码](../app/agc-help-inhouse-0000002281532696.md#section13508931122415)。

**Q：In-house发布安装时经常出现安装失败报错10020，但是重试就可以成功安装，是什么原因？**

**A**：该问题由云侧服务器在处理In-house分发下载安装请求时出现瞬时异常导致，并非应用包本身问题（如签名、Profile、包格式等）。重试即可恢复。若重试仍失败且packageHash配置正确，则可能是网络问题导致安装包下载不完整，可再次重试下载安装。详细的错误码描述可参考[安装错误码](../app/agc-help-inhouse-0000002281532696.md#section1569344319598)。
