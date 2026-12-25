---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/iap-kit-faqs-0004
title: 华为应用内支付沙盒测试常见问题排查
breadcrumb: FAQ > 应用服务开发 > 应用内支付服务（IAP Kit） > 常见问题 > 华为应用内支付沙盒测试常见问题排查
category: harmonyos-faqs
scraped_at: 2026-12-25T08:08:13+08:00
doc_updated_at: 2026-12-24
content_hash: sha256:600732e6e9bbf7a99e775081faa2d8274863053f3baf5586b50b9a3470b3adf9
---

**Q：HarmonyOS应用沙盒测试环境下进行订单token校验返回错误提示{"responseCode":"1001880886","responseMessage":"IWT verification failed!"}怎么解决？**

**A**：可以按照如下方式进行排查：

* 支付服务开关验证：检查HarmonyOS 开发者中心控制台是否已开通支付服务，路径：HarmonyOS 开发者中心>项目>应用服务>应用内支付>管理开关，确保已开启对应环境的支付功能（开发/生产环境）。
* 应用签名校验：确认应用签名证书与HarmonyOS 开发者中心后台配置一致和验证签名证书指纹是否更新至HarmonyOS 开发者中心后台。
* 检查config.json中bundleName与HarmonyOS 开发者中心注册的包名匹配。
* 沙箱环境配置：确保使用华为官方沙箱测试账号，测试账号需完成实名认证（身份证+银行卡）以及检查测试商品是否配置为“沙箱测试商品”，确认接口地址为沙箱专用环境地址（与生产环境区分）时间同步与证书验证。
* 请求参数完整性：验证请求头包含正确的Authorization（需使用jwt鉴权）和检查请求体参数，purchaseToken参数必须与购买接口返回一致，purchaseOrderId必须是有效的订单号。
* 检查服务器UTC时间误差需小于5分钟和确认JWS验签使用华为提供的公钥证书。

**Q：iap.queryPurchases接口无法查询沙盒环境的已发货的订单信息，如何解决？**

**A**：目前非消耗性商品在沙盒状态下调用finishPurchase接口是便于下次可以重新购买，因为非消耗性商品正常情况下只能购买一次。沙盒提供该机制是为了能够方便开发者不用多次创建商品或者更换系统账号进行再次测试，若需要获取到购买数据，可以在沙盒环境下不调用finishPurchase接口。

**Q：在沙盒测试环境下，iap.finishPurchase接口调用后，再通过iap.queryPurchases接口查询不到已购产品？**

**A**：[iap.finishPurchase](../harmonyos-references/iap-iap.md#iapquerypurchases)在已购商品的发货后进行调用来指明此次购买流程结束。而iap.queryPurchases返回已购商品的订单信息，在沙盒场景下已发货状态的非消耗型商品订单信息将不返回。

**Q：沙盒环境下查询自动续期订阅商品的订阅状态，出现报错，如何解决？**

**A**：在沙盒环境下，由于引入“时光机”概念，订阅续订时间会比正常情况更快，沙盒环境中的订阅换算时间为10秒/天，订阅状态查询是查询最新续期商品的自动续期订阅状态，若已经自动续期，就是新的订单，若还没确认收货此时查询就会出现报错。

**Q：沙盒环境下，服务端调用IAP服务端接口（如[订单状态查询](../harmonyos-references/iap-query-order-status.md)、[订单确认发货](../harmonyos-references/iap-confirm-purchase-for-order.md)）时，经常出现httpStatus=401、responseCode=1001880006、responseMessage=JWT verification failed!错误，重试3次后通常恢复正常，如何解决？**

**A**：该问题是JWT的签发时间大于IAP接收请求服务器的当前时间导致的。IAP服务端验签时允许一定的服务器系统时钟同步精度误差（ms级别），当JWT的iat大于IAP服务器当前时间并超出允许的误差范围时，JWT验签失败，接口返回httpStatus=401、responseCode=1001880006、responseMessage=JWT verification failed!。检查并修正服务器的系统时钟同步精度，确保JWT的签发时间（iat）不大于IAP接收请求服务器的当前时间（误差在ms级别内）。

**Q：发布证书打包的应用是否可以使用沙盒测试？**

**A**：沙盒测试本质是在调试开发阶段使用的，需要使用调试证书，发布证书无法使用，如需在正式环境下测试，可以使用邀请测试或者公开测试进行验证支付，然后申请退款。

**Q：沙盒测试无法查询和购买已配置的商品，提示1001860001错误码，如何解决？**

**A**：检查是否有[开启和激活应用内购买服务](../harmonyos-guides/iap-enable-in-app-purchases.md)。

**Q：沙盒环境是否有关键事件通知重试机制？**

**A**：沙盒环境下是没有的，正式环境是有的，限制是48小时内，间隔不是固定的，开始是按秒级发送的，后面是小时级发送的。只要返回非200就会重发。

**Q：华为应用内支付服务如何配置沙盒测试？**

**A**：在HarmonyOS 开发者中心后台开通应用内支付服务并创建虚拟商品和[配置沙盒测试](../harmonyos-guides/iap-sandbox.md#配置沙盒测试)。

**Q：应用内支付报错提示1001860058:The HUAWEI ID is not test account？**

**A**：该账号不是测试账号，新增沙盒测试账号，需要在HarmonyOS 开发者中心网站左侧导航栏点击新增测试账号。

**Q：申请沙盒测试配置信息时还未开通商户号，现已开通商户号，之前的沙盒配置信息是否还能使用？是否需要重新申请？**

**A**：商户已入网，可直接使用入网商户号进行现网调试，如需使用沙盒环境进行联调，该沙盒商户号仍可使用。若账号已登记为沙盒测试账号，调用[iap.isSandboxActivated](../harmonyos-references/iap-iap.md)仍返回B00021（[OrS]invalid test user mode.）并报错1001860058，[iap.queryProducts](../harmonyos-references/iap-iap.md)同时返回P00033（Product info cannot be found）并报错1001860003，说明IAP云端沙盒测试用户资格校验未通过。此时可在HarmonyOS 开发者中心删除该沙盒测试账号后重新添加，该操作仅变更云端沙盒账号名单，不涉及设备本地数据。

**Q：沙盒测试中自动续期订阅使用“时光机”加速时间模拟会员周期，续期结束后应用内仍显示会员状态正常且到期时间未更新，如何验证会员权益是否正确收回？**

**A**：需要调整UI展示逻辑，沙盒和正式环境都应以最新订阅状态及expiresTime为准，不要用购买时间本地加周期。沙盒环境与正式环境的区别仅在于沙盒周期被加速，正式环境按真实时间走。状态失效后，UI和会员权限一起刷新即可。

**Q：应用内支付的事件通知配置是否必须开启？**

**A**：建议所有提供消耗型、非消耗型、自动续期订阅商品的App均配置通知接收地址，以便接收关键事件通知，参考[关键事件通知](../harmonyos-references/iap-key-event-notifications.md)。

**Q：没有云端服务，能否使用国外函数服务器（如Vercel Functions）作为通知接收地址？**

**A**：通知接收地址必须基于HTTPS并且配置有商业域名机构颁发的证书，调用国外服务器可能存在延迟较高、超时甚至不可达的情况。

**Q：如何测试应用内支付能力？是否有demo项目可用于测试？**

**A**：测试支付能力建议使用[沙盒测试](../harmonyos-guides/iap-sandbox.md)，即通过debug签名加配置沙盒测试账号的形式来测试，其包名等信息与主应用相同。也可以使用示例demo [IAPKit.zip](https://developer.huawei.com/consumer/cn/training/course/slightMooc/C101718762907297263?pathId=101722568130701625&choosedChapterIds=3b88a95f2d7c4b87806106e1ae2ec389,ffad932551f6406c9d0eab649c43cd78)，将项目中的bundleName、签名配置（手动配置）、productType、productIds换成自己的进行测试。

**Q：沙盒测试环境下自动续期订阅进行6期续费，服务端已收到续费通知，但客户端购买记录中只显示前两期记录，如何解决？**

**A**：沙盒测试环境下自动续期订阅共进行6期，用户发起订阅首期后系统自动续期5次。购买记录缺失是因为客户端通过iap.queryPurchases接口查询时，沙盒环境下已发货的非消耗型商品信息不会返回，自动续期订阅属于非消耗型商品。建议以服务端[关键事件通知](../harmonyos-references/iap-key-event-notifications.md)为准维护完整续费记录，客户端购买记录展示从服务端拉取，不依赖queryPurchases。通过购买数据中的finishStatus字段判断发货状态（1=已发货，2=未发货），避免对自动续期订阅的中间续费记录调用[iap.finishPurchase](../harmonyos-references/iap-iap.md#iapquerypurchases)。

**Q：沙盒环境下如何测试非消耗型内购的恢复？正式环境卸载重装能否通过iap.queryPurchases查询到购买记录？**

**A**：沙盒环境下已发货状态的非消耗型商品订单信息不会通过[iap.queryPurchases](../harmonyos-references/iap-iap.md#iapquerypurchases)返回，因此无法在沙盒环境下直接测试恢复购买功能。若需在沙盒环境下获取购买数据，可以不调用[iap.finishPurchase](../harmonyos-references/iap-iap.md#iapfinishpurchase)接口。正式环境中，为了在应用卸载重装、更换设备安装等场景下保障用户权益，需要在应用首次打开时，应用客户端向IAP Kit发起[iap.queryPurchases](../harmonyos-references/iap-iap.md#iapquerypurchases)请求，查询用户已购非消耗型商品，完成权益恢复。

**Q：沙盒测试环境下调用iap.finishPurchase接口报错1001860052，提示"The purchase cannot be finished because the user has not paid for it."，如何解决？**

**A**：检查确认发货时传入的purchaseOrderId参数是否正确，避免将subscriptionId（订阅ID）误当成purchaseOrderId传入。

**Q：没有本地HarmonyOS 5.0+真机时，能否使用HarmonyOS 开发者中心云调试或模拟器进行IAP沙盒测试？**

**A**：IAP[沙盒测试](../harmonyos-guides/iap-sandbox.md)必须使用本地HarmonyOS 5.0+真机完成。HarmonyOS 开发者中心云调试因安全限制禁止登录账号和访问系统设置页面，与IAP沙盒测试要求（登录沙盒测试账号并访问系统设置中的付款与账单）冲突。模拟器同样不支持登录账号，无法进入IAP沙盒支付流程。当前无远程设备或联调服务可用。

**Q：IAP沙盒测试环境如何配置？**

**A**：配置步骤如下：

1. 获取HarmonyOS 5.0+真机。
2. 在HarmonyOS 开发者中心控制台>项目>盈利>应用内支付服务，开通“沙盒调测”开关。
3. 在HarmonyOS 开发者中心>用户与访问>沙盒测试，添加测试账号（需完成实名认证：身份证+银行卡）。
4. 在HarmonyOS 开发者中心申请调试证书，注册调试设备UDID，申请调试Profile，手动配置签名信息（不可使用自动签名），参考[调试签名配置](../harmonyos-guides/ide-signing.md)。
5. 在HarmonyOS 开发者中心配置应用公钥指纹（SHA256），确保与调试证书指纹一致。
6. 在真机上安装debug签名应用，登录沙盒测试账号。
7. 调用[iap.createPurchase](../harmonyos-references/iap-iap.md#iapcreatepurchase)拉起收银台，完成购买测试（沙盒环境不会真实扣费）。
8. 自动续期订阅在沙盒环境下会自动续期5次（累计6期），可在HarmonyOS 开发者中心配置“中断此测试账号的购买流程”模拟续期失败。
9. 在HarmonyOS 开发者中心>沙盒测试>清除购买历史记录，可重置订阅状态重新测试。

**Q：沙盒测试中购买年卡或月卡订阅后，无法手动快进时间模拟会员过期状态，如何测试会员到期场景？**

**A**：沙盒环境下不支持手动快进时间，可通过以下方式测试会员到期。等待自动到期：购买订阅后等待6次自动续期完成，系统会自动将订阅状态设为停用（status=3）。检查订阅状态：通过getSubscriptions接口获取订阅信息，关注status字段（0：初始状态，1：正常，2：用户手动取消，3：到期停用）。清除购买记录重新测试：在HarmonyOS 开发者中心中清除沙盒账号的购买历史记录，路径为用户与访问>沙盒测试>测试账号，勾选对应测试账号后点击“清除购买历史记录”，清除后可重新购买测试。测试时间参考：年卡（365天）首次购买后约1小时发生第一次续期，6次续期后约6小时到期；月卡（30天）首次购买后约5分钟发生第一次续期，6次续期后约30分钟到期。

**Q：IAP沙盒测试中绑定付款方式被拒绝，如何解决？**

**A**：建议更换付款方式，不要重试同一张卡或同一账号。如有其它测试设备，在一台未使用过IAP沙盒测试的真机上登录沙盒账号并绑定付款方式，规避当前设备的风控限制。

**Q：AppTest内部或外部邀请测试中，release证书及发布Profile签名的包是否支持IAP Kit沙盒虚拟支付？**

**A**：不支持，且无例外机制。AppTest渠道下release证书及发布Profile签名的包无法进行IAP Kit沙盒虚拟支付，沙盒支付测试必须使用debug签名包完成。AppTest阶段如需验证支付流程，只能使用真实支付，建议使用小金额商品验证后通过退款流程回收。

**Q：AppTest测试用户、开发者团队成员与IAP沙盒测试账号是否需要分别登记？账号和设备有何限制？**

**A**：三类账号是三个独立体系，需在HarmonyOS 开发者中心不同入口分别登记，互不自动关联，同一华为账号充当不同身份需在对应入口分别添加：

* AppTest测试用户：在HarmonyOS 开发者中心「我的应用>测试」通过短信、邮件或邀请码邀请。暂不支持向非中国大陆手机号发送邀测短信，海外用户需邮箱邀请。每个团队最多创建100个用户组，每组最多100个用户。使用release签名包，无需注册设备UDID。
* 开发者团队成员：在HarmonyOS 开发者中心「用户与访问>团队成员」配置，角色包括账号持有者、管理员、App管理员、开发、运营等，仅账号持有者、管理员、App管理员、开发角色可操作调试类Profile。
* IAP沙盒测试账号：在HarmonyOS 开发者中心「开发者管理>用户与访问>沙盒测试账号」添加，必须是已注册的真实华为账号，需配合debug签名包和已注册调试设备使用。调试设备默认上限100台，可通过HarmonyOS 开发者中心提交审批申请增加（需提供开发者ID、应用名称、AppID、包名、开通设备数、申请原因）。

**Q：沙盒环境下如何测试月订阅、年订阅和永久权益商品的购买、取消、恢复购买、退款及到期？**

**A**：商品类型映射：月订阅、年订阅为AUTORENEWABLE（productType=2），永久权益为NONCONSUMABLE（productType=1）。

* 购买：三类商品均通过[iap.createPurchase](../harmonyos-references/iap-iap.md)拉起收银台，沙盒环境跳过实际扣费直接成功。沙盒订阅使用“时光机”加速，续订换算时间为10秒/天，即月订阅约300秒（5分钟）后续期，年订阅约3650秒（约61分钟）后续期。自动续期订阅首期购买后自动续期5次（累计共6期），后续需用户手动操作恢复订阅。永久权益（非消耗型商品）在确认发货后可再次购买，方便重复测试。
* 取消：月订阅、年订阅可调用[iap.showManagedSubscriptions](../harmonyos-references/iap-iap.md)跳转系统订阅管理页手动取消，或在设备「设置>华为账号>付款与账单>订阅」中取消，取消后当前周期内权益仍有效。永久权益为一次性购买，无续期机制，不支持取消订阅。
* 恢复购买：通过[iap.queryPurchases](../harmonyos-references/iap-iap.md)查询，queryType=CURRENT\_ENTITLEMENT查询当前生效权益（永久权益+生效中的订阅），queryType=UNFINISHED查询未完成订单（补发货/掉单恢复），queryType=ALL查询全部历史记录。沙盒环境下已发货状态的非消耗型商品订单不会通过该接口返回。重复测试可使用HarmonyOS 开发者中心的“清除沙盒账号购买历史”功能，删除后该账号可重新购买。
* 退款：购买后在测试设备「设置>华为账号>付款与账单>购买记录」中找到沙盒订单，点击订单，依次点击「对订单有疑问」、「申请退款」，选择任意原因提交。IAP服务器在沙盒环境默认自动同意退款申请，跳过退款审核和款项退回流程，同时向开发者服务器发送退款成功事件通知（NotificationSubtype为REFUND\_TRANSACTION）。沙盒环境下服务端接收不到退款申请事件通知，仅有退款成功事件通知。收到通知后在测试环境模拟权益回收。
* 到期测试：方式一为自然到期，购买后不操作，等待6期自动续期完成后订阅停止自动续期。方式二为模拟续期失败（推荐），沙盒用户正常购买订阅后，登录HarmonyOS 开发者中心「开发者管理>用户与访问>沙盒测试账号」，点击账号勾选「中断此测试账号的购买流程」，续期持续失败后订阅过期，IAP服务器向开发者服务器发送订阅过期通知。永久权益无到期概念。

**Q：如何可靠确认收银台为沙盒环境，避免真实扣款？**

**A**：可通过接口预检、收银台视觉标识、收据字段验证三种方式确认：

1. 接口预检（购买前）：调用[iap.isSandboxActivated](../harmonyos-references/iap-iap.md)，返回true表示沙盒生效，可安全发起购买。返回false时根据错误码定位：1001860057为应用非debug签名，需重新用调试证书签名打包；1001860058为华为账号非沙盒测试账号。
2. 收银台视觉标识（拉起时）：沙盒收银台会展示沙盒测试提示语，支付结果页也有沙盒环境提示语。若未显示沙盒提示，表示本次交易未进入沙盒环境，继续测试会实际扣费，应立即取消交易并排查签名与测试账号配置。
3. 收据字段验证（购买后）：检查[PurchaseOrderPayload](../harmonyos-references/iap-data-model.md)中的environment字段，值为“SANDBOX”即为沙盒订单记录。推荐测试流程：调用iap.isSandboxActivated确认返回true，再调用iap.createPurchase拉起收银台并检查沙盒提示语（无提示立即取消交易），购买成功后验证environment字段为“SANDBOX”。

**Q：沙盒测试时iap.queryProducts查询商品成功，调用iap.createPurchase拉起收银台提示“本应用未在当前国家或地区提供服务”并返回错误码1001860001，如何解决？**

**A**：该问题是应用未在module.json5中配置ClientId导致的。[iap.queryProducts](../harmonyos-references/iap-iap.md)通过Client ID鉴权即可查询到开发者账号下的商品记录，而[iap.createPurchase](../harmonyos-references/iap-iap.md)拉起收银台时会执行更完整的应用-商品-服务绑定校验，未配置ClientId时校验失败。在module.json5中配置ClientId后，该提示及错误码1001860001不再出现，可正常拉起收银台完成购买。

**Q：沙盒测试环境下支付流程能正常弹出付款界面，但输入密码后提示“服务暂不可用，请稍后再试”，如何解决？**

**A**：该提示是因为沙盒测试账号开启了[中断此测试账号的购买流程](../app/agc-help-testaccount-0000001146438651.md#section9546175114555)开关。该开关用于模拟购买失败或中断的情况，以验证网络问题等导致购买中断时的处理逻辑是否准确，开启后会中断此测试账号的购买流程，导致输入密码后提示“服务暂不可用，请稍后再试”。在HarmonyOS开发者中心取消勾选该开关并确认，即可正常完成购买，不再提示该错误。更改该配置后需等待3至5分钟再进行商品购买，以触发数据刷新。

**Q：沙盒环境下调用iap.createPurchase支付接口失败，无法进入正常沙盒购买流程，如何解决？**

**A**：支付失败的实际原因是商品未添加审核信息。审核信息包括应用内截图、应用内路径与备注信息，备注中需提供有效演示账号或全功能演示模式。在[配置商品信息](../harmonyos-guides/iap-config-product.md)时补齐上述审核信息并保存，重新调用[iap.createPurchase](../harmonyos-references/iap-iap.md)发起支付即可进入正常沙盒购买流程，购买成功后确认回执中environment字段为“SANDBOX”。

**Q：沙盒支付失败时，如何确认IAP服务开通配置并按错误码定位原因？**

**A**：先确认开通配置：开通商户服务，按应用打开应用内购买服务API开关并激活服务，配置公钥指纹，可参考[开启和激活应用内购买服务](../harmonyos-guides/iap-enable-in-app-purchases.md)；证书或签名方式变更后需重新配置指纹并重签。再确认沙盒环境：在HarmonyOS 开发者中心用户与访问>沙盒测试中新增真实华为账号作为测试账号，等待5至10分钟生效后在测试设备登录该账号；应用使用debug签名并配置公钥指纹；调用[iap.isSandboxActivated](../harmonyos-references/iap-iap.md)校验沙盒条件，收银台显示沙盒标识后再发起购买。仍失败时按错误码定位：1001860002检查服务开关和签名指纹，1001860003检查商品ID、商品类型、必填项、client\_id、app\_id，1001860001检查已购未发货，详见[应用内支付常见错误码和解决方案](faqs-iap-11.md)。
