---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/push-kit-troubleshooting-0001
title: 消息推送后手机未收到消息提示怎么处理
breadcrumb: FAQ > 应用服务开发 > 消息推送服务（Push Kit） > 故障排查 > 消息推送后手机未收到消息提示怎么处理
category: harmonyos-faqs
scraped_at: 2026-12-17T09:27:41+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:0aaf1fdb618c83eb20d1bd010679e26c2a9852909d0bd558f5b50b496a6b983f
---

## 问题现象

使用Push Kit（推送服务）提供的接口推送消息，但是客户端没有消息提示。

* 预期效果：推送消息后，客户端能及时收到消息提示，例如出现消息弹框。
* 实际效果：推送消息后，客户端未收到消息提示，或者没有及时收到消息，未出现消息弹框。
* 典型场景：集成三方推送SDK（如TPNS）推送消息，应用退后台或被杀死后收不到离线消息，每天只有前两条离线消息可以收到。
* 典型场景：即时消息推送后不显示消息横幅，音视频类型通知被收在通知中心，应用进程完全退出后收不到消息推送。

## 问题定位

* **用户收到了消息：**
  + 检查是否是静默通知。
  + 检查是否手动关闭了消息提醒方式。
  + 检查横幅通知开关是否开启，该开关系统默认关闭，且不支持应用代码配置开启。
* **用户未收到消息：**
  + 检查消息[回执状态码](../doccenter-capabilities/push-msg-receipt.md#回执状态码)是否为6，若为6则继续排查通知开关、Push SDK方法调用等问题。
  + 检查Push token是否正确。
  + 检查Authorization请求体是否错误。
  + 检查是否推送后台消息场景。
  + 检查设备是否离线。
  + 检查应用是否被杀死，是否开启"自启动"和"后台活动"权限。
  + 检查应用是否依赖本地通知发布消息，应用进程终止后Notification Kit本地通知发布通道关闭。
  + 检查应用的"通知渠道（通知类别）开关"是否被关闭，该开关独立于应用级总开关。
  + 检查应用或三方SDK是否调用过pushService.turnOffPush()方法，设置了不显示通知栏消息。
  + 检查自分类权益是否已申请，是否开启状态。
  + 检查推送请求中的category字段取值是否与已申请的自分类权益一致。
  + 检查是否受到消息频控。
  + 检查配置文件是否配置错误。

## 分析结论

* 资讯营销类消息的通知方式是静默通知，仅在通知中心展示消息。
* 服务与通讯类消息的通知方式默认是锁屏、铃声、振动，用户手动关闭锁屏、铃声、振动，导致未收到提示。
* 横幅通知开关系统默认关闭，且不支持应用代码配置开启，导致消息无法以横幅形式提醒。
* 消息推送参数配置错误、被频控等情况下会导致消息推送失败。
* 推送请求中未正确携带category字段、自分类权益未激活或取值与已申请的自分类权益不匹配时，消息会被默认按MARKETING处理，根据通知消息推送数量管理规则，单设备单应用下每个自然日限制推送数量为2条或5条，可能因此触发营销消息频控。
* 应用被杀死后，若未开启"自启动"权限或系统限制了后台活动，系统不会主动将应用拉起，导致消息无法投递。
* 应用进程终止后，Notification Kit本地通知发布通道关闭，本地通知无法继续发布，导致应用进程退出后收不到消息推送。
* 三方推送SDK未正确接入Push Kit系统级长连接，依赖自身维护的应用级长连接推送时，应用退后台或被杀死后连接断开，导致收不到离线消息。
* 应用的"通知渠道（通知类别）开关"是独立于应用级总开关的子开关，若被关闭则端侧收不到推送消息。
* 应用或三方SDK调用pushService.turnOffPush()方法后，会设置不显示通知栏消息，端侧同样上报"通知栏开关关闭"回执。

## 修改建议

* 当收到资讯营销类消息时，由于静默通知仅在通知中心展示，并不会弹框提示，需要去通知中心查看。通知中心如下图，可以查看对应消息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/iLBfZ3PUQwScHGD3XohV6g/zh-cn_image_0000002794653837.png?HW-CC-KV=V1&HW-CC-Date=20261217T012741Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1EBAA5C1DE413CF11C437EC67B3F7107DB04188682D398AF53B457D1B3D3ECD "单击放大")
* 若终端上的app手动关闭了消息提醒方式，终端收到消息不会有提醒，需要打开所需的提醒方式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/mhyVAoSnSLm78eQRagXFJg/zh-cn_image_0000002794653841.png?HW-CC-KV=V1&HW-CC-Date=20261217T012741Z&HW-CC-Expire=31536000000&HW-CC-Sign=11F8070CE333947EA9BB86355D7F440AF5E711DB3C7E86541DA6D553A44BC4BF "单击放大")
* 消息横幅不显示时，需引导用户开启横幅通知开关。横幅通知开关系统默认关闭，且不支持应用代码配置开启，只能由用户在设备的设置中手动开启。
* 检查应用的"通知渠道（通知类别）开关"是否被关闭。进入设置>通知和状态栏>找到该应用，除确认顶部"允许通知"总开关外，展开下方"通知类别"列表，逐一确认各类别（尤其服务与通讯/Push相关渠道）开关均处于开启状态。"通知类别"属于独立的子开关，此前确认的应用级总开关不包含子开关。
* 检查应用或三方SDK是否调用过pushService.turnOffPush()方法，该方法会设置不显示通知栏消息，端侧同样上报"通知栏开关关闭"回执。若存在调用记录，执行pushService.turnOnPush()恢复后重推验证。
* 打开[HarmonyOS 开发者中心平台](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，按查询路径：“开发与服务>增长>推送服务>自助分析”，在自助分析里面输入requestId和token，系统会自动分析消息推送失败的可能原因，注意requestId有效期为三天。

  也可能是Push token不是有效的token，建议您在应用启动时调用getToken()接口，若设备的Push Token发生变化，及时上报到您的应用服务器更新Push Token，以防由于Push Token失效导致收不到消息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/m8qLdGTuS2C_VbvFhX8KrA/zh-cn_image_0000002794573613.png?HW-CC-KV=V1&HW-CC-Date=20261217T012741Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EC57A2F9F72DF642B88C7281D46887E45C1559BAF8AAFAC222452F8374AE2F3 "单击放大")
* 检查服务端发送请求时是否正确携带Authorization请求头，value为JWT格式字符串，是基于服务账号生成鉴权令牌。可参考：[请求体结构说明](../harmonyos-references/push-scenariozed-api-request-struct.md)。
* [推送后台消息](../harmonyos-guides/push-background.md)用于内容不频繁更新的场景，不会显示通知、播放铃声或改变应用角标。终端设备接收到后台消息后，如果应用进程在前台则将消息内容传给应用；如果应用进程不在前台则缓存消息，等待应用启动后再传给应用。
* 如果设备离线，Push Kit会缓存消息，待设备上线后，再将消息推送给设备。
* 应用被杀死后收不到推送消息时，需引导用户开启"自启动"和"后台活动"权限，使用长时任务防止进程被轻易杀死，并检查推送服务端是否配置了离线消息保存策略。使用三方推送SDK（如TPNS）时，需确认SDK已正确接入Push Kit系统级长连接，避免依赖SDK自身维护的应用级长连接推送，应用退后台或被杀死后连接断开导致收不到离线消息。
* 应用进程终止后，Notification Kit本地通知发布通道关闭，本地通知无法继续发布。需接入Push Kit实现离线推送，应用进程完全退出后仍能收到消息推送。
* 检查自分类权益是否已申请，并且打开自分类权益开关。登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，进入“我的项目>增长>推送服务>配置”，查看自分类权益状态，确认所需的消息类型已审核通过，且已手动点击“激活”按钮，审核通过后权益不会自动生效，需手动激活，约5分钟后生效。请参考：[申请推送场景化消息权益](../harmonyos-guides/push-apply-right.md)。
* [申请通知消息自分类权益](../harmonyos-guides/push-apply-right.md)时，根据应用实际场景申请对应的category类型：即时聊天消息申请IM类型，音视频通话消息申请VOIP类型，未接通话提醒申请MISS\_CALL类型。审核周期为3个工作日，审核通过5分钟后权益生效。服务端调用Push Kit REST API推送通知消息时，在payload.notification中设置category字段为已审批通过的值，category取值为大写英文单词，且仅可填写已审批通过的值。
* 音视频类型通知被收在通知中心时，需申请推送应用内通话消息权益，请参考[申请推送应用内通话消息权益](../harmonyos-guides/push-apply-right.md)。
* 排查推送请求中是否正确携带category字段，若未设置或取值与已申请的自分类权益不匹配，消息会被默认按MARKETING处理，触发营销消息频控。在推送请求体中添加category字段，设置为与HarmonyOS开发者中心已审核通过的自分类权益一致的值（如“IM”），然后重新推送。使用三方推送SDK（如TPNS）时，需检查SDK最终发往Push Kit的请求体中category字段值是否与已审核通过的权益一致（如“WORK”，需大写），若三方SDK服务端未将category正确透传给Push Kit，即使已申请权益也会被频控。可参考[发送通知消息](../harmonyos-guides/push-send-alert.md)文档。
* 检查是否受到消息频控。
  + 调测阶段：每个项目每个自然日最多可推送1000条测试消息（非设备级，所有设备共用1000条），且不受场景化消息频控限制（即不区分通知消息类别、不区分场景化消息类别）。可以在消息发送请求体中设置[pushOptions.testMessage](../harmonyos-references/push-scenariozed-api-request-param.md#pushoptions)为true，发送测试消息。
  + 注意：testMessage参数类型为Boolean，设置字符串"false"在弱类型判断下等效于true，服务端仍将消息识别为测试消息。若需关闭测试消息，应设置为布尔值false或直接省略pushOptions字段。
  + 正式发布阶段：单设备单应用下每个自然日最多可推送3000条消息，并受[场景化消息频控](../harmonyos-references/push-msg-freq-control.md#场景化消息频控)限制。
* 参考[推送消息跳转能力](../harmonyos-guides/push-send-alert.md#点击消息动作)文档，检查module.json5中skills配置是否正确。
  + 应用只需要配置一条skill对象。
    - 设置action参数点击消息进入应用页面（若skills中添加了uris参数，则**uris内容需为空**）
    - 设置uris参数点击消息进入应用页面（skills中必须同时设置actions参数，**actions参数需为空**）
  + 应用需要配置多条skill对象。

    比如同时设置推送消息跳转能力和其他跳转能力（如NFC跳转、浏览器跳转等），可以在skills数组中创建不同的skill对象，分别映射对应的能力。

## 常见FAQ

**Q：使用Push Kit发送category=SUBSCRIPTION的消息，设备处于夜间息屏状态且已设置睡眠模式允许打扰，消息被凌晨管控缓存导致延迟收到，能否豁免管控或实现实时送达？**

**A**：Push Kit夜间息屏消息管控是推送服务侧的平台级策略，管控时段为0:00~6:00，设备熄屏30分钟后触发，管控期间消息被云侧缓存，不下发到设备。设备端的"睡眠模式允许打扰"设置控制的是通知到达设备后的提醒方式（响铃、震动等），不影响Push Kit服务端的夜间管控决策，因此无法通过该设置豁免管控。当前仅category=VoIP和应用内通话消息可豁免夜间管控，category=SUBSCRIPTION不在豁免范围内。夜间0点到6点只能通过亮屏的方式触发消息下发，如持续息屏无法下发消息。

**Q：应用在后台运行约十分钟后收不到推送通知，但强制划掉后台应用后可以正常收到，是什么原因？**

**A**：接收Alert消息与应用是否在前台、应用进程是否存在无关，该问题大概率是应用在后台运行时清理了应用的通知，需要排查应用侧清理通知的逻辑。

**Q：应用开发调测阶段使用测试签名验证推送消息正常，应用通过审核后从应用商店下载安装，收不到推送消息，使用V3版推送接口验证仍然无法收到，在哪个文档可以排查到可能的原因？**

**A：**可参考[推送服务常见问题](../doccenter-capabilities/push-faq-2.md)文档排查收不到推送消息的可能原因。
