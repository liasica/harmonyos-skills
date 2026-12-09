---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-introduction-to-smart-fill
title: 智能填充概述
breadcrumb: 指南 > 应用服务 > Scenario Fusion Kit（融合场景服务） > 智能填充服务 > 智能填充概述
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:52+08:00
doc_updated_at: 2026-11-13
content_hash: sha256:9f59ca2c83f493e378da28d4b504d485d473d6131848b653545980f1ac055ae5
---

智能填充服务提供场景化的输入建议，完善应用/元服务的系统开发能力，实现用户对复杂表单的一键填充，助力打造HarmonyOS极致输入效率。开发ArkUI输入组件后（[TextInput](../harmonyos-references/ts-basic-components-textinput.md)、[TextArea](../harmonyos-references/ts-basic-components-textarea.md)以下统称输入组件），一行代码配置快速启用功能。

## 约束与限制

智能填充支持Phone、Tablet设备，并且从5.1.0(18)版本开始，新增支持PC/2in1设备。

## 申请接入智能填充服务

### 接入须知

* 智能填充服务仅提供给[已完成认证的企业开发者](../doccenter-getting-started/hdc-edrna-0000002752527889.md)使用。
* 智能填充支持的填充字段满足应用使用智能填充的业务场景需求。字段请参考[ContentType使用场景说明](scenario-fusion-intelligentfilling-appendix.md)。
* 从HarmonyOS 7.0.0.109开始，智能填充新增智能识别模式，兼容开发者适配ContentType与智能识别两种模式。其中，智能识别模式仅支持已接入智能填充的应用使用；该模式通过智能识别页面填表字段类型，使开发者无需适配ContentType即可完成接入，从而获得智能填充体验。

### 接入操作

智能填充服务开放能力接入需要申请与审批，申请接入流程如下：

1. 请参考[创建HarmonyOS应用/元服务](../app/agc-help-createharmonyapp-0000001945392297.md)完成为HarmonyOS应用/元服务创建APP ID工作。
2. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“**开发与服务**”。
3. 选择应用后，在“开放能力管理”栏，找到智能填充服务的开放能力，点击右侧“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/lgFbUqwyS-GnY-jJOQIo0w/zh-cn_image_0000002829708259.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF73863B3B5D75A6FFB4571611CE056A3210EE9B703DC9997488E97636074171)
4. 在“新建业务申请”窗口填写申请原因，选择上传附件，然后点击“提交”。

   * 申请原因：请详细描述使用**智能填充的具体场景**。（例如：\*\*\*应用是\*\*\*（应用简介），希望在\*\*\*场景中使用智能填充\*\*\*字段信息，以提升用户表单填写效率。）字段信息请参考[ContentType使用场景说明](scenario-fusion-intelligentfilling-appendix.md)。
   * 上传附件：提供接入智能填充场景的页面图片或视频。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/6Mih1nxGTquMCKSnCj7jfg/zh-cn_image_0000002829748201.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BBB043E303CBF62A5FC956DCC30564AD6F719BCB76CFA5F523EC581513E06C0)

   **说明** 

   请根据场景所需，申请必要的字段信息，并谨慎使用。若存在不合理使用的情况，我们将收回该服务授权。
5. 进入互动中心页面，可看到申请已提交的消息。
6. 返回“开放能力管理”页面，能力开关置灰，“申请”显示为“申请中”状态。
7. 申请审批通过后，互动中心将收到通知。至此，已成功接入智能填充服务。

   **说明** 

   审批通过后，预计30分钟生效。

## 前提条件

* 设备智能填充开关必须处于打开状态，请前往“设置 > 隐私和安全 > 智能填充”页面开启开关，页面中可查看“关于智能填充与隐私的声明”和“权限使用说明”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/ZPIoIWMWSbujoD6qAMx3RA/zh-cn_image_0000002801308346.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=434FBCC6F2177545433437EA1C92D15EE77FB39220BCF5CFECA0189D974347B8)

* 应用/元服务的输入组件的[ContentType](scenario-fusion-intelligentfilling-appendix.md)属性配置对应场景，即可触发智能填充功能。
* 设备已连接互联网。

## 表单智能填充

### 表单填充推荐场景

点击表单中任一配置了ContentType属性的输入组件，将在其下方弹窗展示推荐的填充数据，填充数据来源请参考[推荐数据源及推荐逻辑说明](scenario-fusion-intelligentfilling-explain.md)。

* 点击表单中ContentType为“PERSON\_FULL\_NAME”（姓名）或“PERSON\_LAST\_NAME”（姓氏）、“PERSON\_FIRST\_NAME”（名字）的输入组件时，将同时推荐表单中其他ContentType类型的数据（以下统称多输入框场景）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/5MeKJj4NQGyTatFFtlsNkw/zh-cn_image_0000002801148406.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF983FF6E44A5194F1C22CF385CE99D3D4A316632C8CEB024BA599EAD2DE1599)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/13XpUe8-SVKQNeZ4KGSeog/zh-cn_image_0000002829708261.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC0D7FEC5973BF342F3F62A60F52A617892556CC2214D5127D648CBEEEDE5AE0)

* 点击其他ContentType的输入组件时，只会推荐对应场景数据。例如点击ContentType为“NICKNAME”（昵称）的输入组件时，仅会在弹窗中推荐昵称数据（以下统称单输入框场景）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/OqgNT8OERKm3QDm-V8c5wA/zh-cn_image_0000002829748203.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC2D6093BDDE9B23E45167C7B80DA03CE3F774558716C6FCD673C1D9E85BED36)

* 表单中存在ContentType为“PERSON\_FULL\_NAME”（姓名）或“PERSON\_LAST\_NAME”（姓氏）、“PERSON\_FIRST\_NAME”（名字）的输入组件且其中已填入信息，在点击其他已配置ContentType的输入组件时，将根据已填入的姓名信息进行信息匹配推荐。例如姓名填写“张三”，点击“手机号码”输入组件仅推荐数据源中“张三”相关的信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/0g6AwhoQR3eKMsES2jXpVQ/zh-cn_image_0000002801308348.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=14A7144D7891C766C890E845B0E0E579900A4779B8752D59380131C989F1E678)

* 表单中存在ContentType为“PERSON\_FULL\_NAME”（姓名）或“PERSON\_LAST\_NAME”（姓氏）、“PERSON\_FIRST\_NAME”（名字）的输入组件且存在地址输入组件，在点击用户姓名类和地址信息类的ContentType输入组件时，若推荐的数据包含华为账号数据源的数据，且华为账号数据源的推荐数目少于华为账号收货地址总数时，可点击“更多地址”按钮拉起选择其他收货地址页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/mTk7JaEaQpGnJ8he915a5g/zh-cn_image_0000002801148408.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=987F9034E531F515A40C1EC09159A2F64EE494CDEA571523FB0E936268A2844B)

### 昵称填写推荐场景

当表单中需要昵称填写时，可从华为账号信息来源获取。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/3Qk-TNK2QcWWnlz34gJCwg/zh-cn_image_0000002829748203.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C47D9D9AE879450626283592FDB1E90351FC466071EF4393A9696C8F567B98B)

### 日程信息推荐场景

当表单中的输入组件仅配置了ContentType为“FORMAT\_ADDRESS”（全量地址）时，会从日程信息中获取2小时内的数据进行填充推荐。

**说明** 

日程数据源推荐场景目前仅支持中文地址。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/4BfR3u1gQKixBF_qV80eaQ/zh-cn_image_0000002829708263.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=39C5EC0BBD9B7B3CC22ADA0E77EBB934937F6BF20204CA56FAE856A69636859E)

### 联系人信息推荐场景

点击配置了ContentType为“PHONE\_NUMBER”（手机号）的输入组件时，若表单中存在ContentType为“PERSON\_FULL\_NAME”（姓名）或“PERSON\_LAST\_NAME”（姓氏）、“PERSON\_FIRST\_NAME”（名字）的输入组件且已填入信息，将根据其填入的信息来推荐联系人数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/WLVhyDlXQRmULBCo6Tku9Q/zh-cn_image_0000002829748205.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=C458544637A35DEB1C3C658067572B76B1FDC9ECB5DA8DABAA12D99BAEA87F01)

### 车牌信息推荐场景

从5.1.0(18)开始，支持智能填充的推荐车牌号场景。

当表单中需要车牌号填写时，可从历史表单输入和华为账号数据源中获取车牌信息。

**说明** 

从API版本26.0.0开始，支持华为账号数据源。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/IQOhZwT6S5ypWuK-kbicQA/zh-cn_image_0000002801308350.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=50B14DB56F9619CD7D24A4785E3AA4303B36F33BF5B42DF627309AD374A8A6F2)

### 护照信息推荐场景

从5.1.0(18)开始，支持智能填充的护照信息推荐场景。

表单中存在ContentType为“COUNTRY\_ADDRESS”（国籍）、“PASSPORT\_NUMBER”（护照号）、“VALIDITY”（有效期至）、“ISSUE\_AT”（签发地）的输入组件，在点击姓名类输入组件时，可从历史表单输入数据源中推荐护照信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/BFN8Ah7fQDejqnWrtF-BGw/zh-cn_image_0000002801148410.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1394CC5D15F10598515CC4E7840427E8D253E0D96B6C50EF3BF795D6B76EFB0)

### 发票抬头推荐场景

从5.1.0(18)开始，支持智能填充的发票抬头推荐场景。

当表单中存在ContentType为“ORGANIZATION”（名称）和“TAX\_ID”（税号）时，点击名称框可从华为账号数据源获取数据进行主动推荐，或根据输入内容进行匹配推荐，名称单框不支持推荐；税号框则根据名称框内容进行匹配推荐，名称框为空则进行主动推荐，税号单框不支持匹配推荐。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/kgyu-0bdSWWbLUXtFn5PDQ/zh-cn_image_0000002829708265.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=59634F7086741A749C9728C1FBA75A2B6224E6C536FDFD286D141F58A458A81C)

### 智能识别模式下通过导航条拉起智能填充进行填充推荐场景

从HarmonyOS 7.0.0.109开始，支持智能识别模式下通过导航条拉起智能填充进行填充推荐场景。

**说明** 

* 仅支持已接入智能填充的应用使用，接入请参考[接入操作](scenario-fusion-introduction-to-smart-fill.md#接入操作)。
* 使用智能识别模式前需在设备上选择“设置 > 隐私和安全 > 智能填充”，开启“智能识别表单”开关，并在“设置 > 小艺 > 小艺建议 > 导航条主动服务”，打开“页面感知”开关。

当表单输入组件未配置ContentType时，可通过智能识别页面表单字段类型完成填充数据推荐。在进入到表单页面时，若有能够填充的表单数据，导航条会提示智能填充选项，用户点击后拉起推荐数据半模态，选择其中一条数据即可完成表单填充。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/iGDjqPE3S5WpI3tql9RWJQ/zh-cn_image_0000002829748207.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D48D12993DBC9EECDDAEE17E473EC671697578AEFB6AD2FD61ADC525D6858F7)

若进入到表单页面时，表单有“姓名”或“姓+名”的输入组件且已有数据，会进行匹配推荐，若有能够填充的表单数据，导航条会提示智能填充选项，用户点击后拉起推荐数据半模态，选择其中一条数据即可完成表单填充。

**说明** 

若需要使用小艺帮记数据源进行填充，请在设备上选择“设置 > 隐私和安全 > 智能填充 > 小艺帮记”，开启“使用小艺帮记作为填充建议”开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/9yRSIuR3QBClV5IGangd4g/zh-cn_image_0000002801308352.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=690C8EB763978ADD34812D36E33CF742CE4C9972469C3B428E71EAB9FD865729)

当处在表单页面时，用户可通过长按导航条触发智能填充，若有能够填充的表单数据，导航条会提示智能填充选项，用户点击后拉起推荐数据半模态，选择其中一条数据即可完成表单填充。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/4DGB7jNHSLGL73-WFeZllg/zh-cn_image_0000002801148412.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=90761CF1C5210C963256C34AF9039E6A317D33EE26242F12921D899350154171)

## 历史表单输入

保存在应用/元服务中填写的表单信息，用于后续表单填充推荐。

### 保存历史表单输入场景

填写表单信息时，表单中存在配置了ContentType属性的输入组件触发历史表单输入保存页面，选择“保存”后智能填充弹窗提示开通服务，开启智能填充开关后填写表单进行一键填充。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/S1qbisexSuirp3NlZKG1yw/zh-cn_image_0000002829708267.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=636BFE9A8D308C1AD66A86E74A6E250E4107E8A6142C59F5CAF321995DB4B47E)

**说明** 

* 当使用智能填充功能的表单页面在切换或退出时，会自动触发[requestAutoSave](../harmonyos-references/js-apis-app-ability-autofillmanager.md#autofillmanagerrequestautosave)接口进行历史表单输入保存请求，将弹出“保存至历史表单输入”页面。也可主动调用该接口触发历史表单输入保存。
* 当应用通过条件渲染方式控制表单填写场景的显隐时，需主动调用[requestAutoSave](../harmonyos-references/js-apis-app-ability-autofillmanager.md#autofillmanagerrequestautosave)接口触发历史表单输入保存。
* “保存至历史表单输入”页面在点击“保存信息”按钮之后，若智能填充功能开关未打开，则弹出智能填充服务打开引导弹窗，点击“同意”按钮之后，智能填充开关会打开并将表单输入数据保存到历史表单输入中。
* “保存至历史表单输入”页面在点击“忽略”按钮后，该应用24小时之内不会再次询问。该设备累计忽略5次后，页面中将显示“忽略后不再询问”勾选框，勾选之后点击“忽略”按钮，后续将不再询问。

### 更新已有历史表单输入记录

当表单中存在ContentType为“PERSON\_FULL\_NAME”（姓名）的输入组件时，且表单还存在其他任一配置了ContentType的输入组件，在触发保存时，若历史表单输入记录中存在该姓名的记录且其他数据存在差异，则拉起页面提示“更新已有记录”或“保存为新记录”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/xbROnYhqTpWUeoJUuxJR2g/zh-cn_image_0000002829748209.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D7253CC73A99E533924F8352A4BF236468613EA2ED26A791AD55FD6BED81141)

### 手动新增/修改历史表单输入场景

在智能填充页面或个人信息页面可以对历史表单输入进行管理。当历史表单输入中无数据，可点击“新增表单信息”进行新增；也可对已保存的信息进行修改或删除（当设备设置锁屏密码，进入历史表单输入时，需要输入锁屏密码）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/zv3Uewx_RLqOHHxpn-PB2A/zh-cn_image_0000002801308354.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=427565B38A7B44C30E7ABE4E780415DC220936C4AE97EF6F9DDA27C79DAE850A)

## 云空间同步数据

同一华为账号下通过云空间实现数据上云保存，用于多设备数据同步。

### 云空间多设备同步数据场景

登录华为账号后“云空间服务 ”中 智能填充开关默认开启，可以实现多设备同步历史表单输入数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/eVGPrpB9SDmkpCSQR8pWSQ/zh-cn_image_0000002801148414.png?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=16EB9E40F16CF85BD16642A7E43BE850ACA6744F6E018DE8BD3E74727E93779A)
