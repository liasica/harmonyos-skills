---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-config-setting
title: 开通推送服务与接入准备
breadcrumb: 指南 > 应用服务 > Push Kit（推送服务） > 开发准备 > 开通推送服务与接入准备
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:06+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:c5da686a7acb0f9a94dbae54a4b68f320e136294f4b081b21ab210430fb422bb
---

在开通和接入推送服务前，请先参考“[应用开发准备](application-dev-overview.md)”创建项目和应用工程。

**说明** 

从HarmonyOS NEXT Developer Beta2起，开发者接入推送服务无需配置公钥指纹和Client ID。

## 开通步骤

在开发调试或发布使用推送服务能力的应用前，需在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)为项目开通推送服务。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，选择“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/MPxZOjvLQgGcMq_JPEifYw/zh-cn_image_0000002843858969.png?HW-CC-KV=V1&HW-CC-Date=20261226T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE4795D0A10C5FA1D2F008280EC08FCCDE2A680F06576FA4DC8A41CDA73DEE58)
2. 在项目列表中找到目标项目，在项目下的应用列表中选择需要配置推送服务参数的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/kCMa9pC-SiCb3u78cO_diQ/zh-cn_image_0000002843778989.png?HW-CC-KV=V1&HW-CC-Date=20261226T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB1F6F1B3834589B126503583E7CF1D16E78C85FFB8D5B653ED07F267FAF4E1C)
3. 在左侧导航栏选择“增长 > 推送服务”，点击“立即开通”，在弹出的提示框中点击“确定”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/w5mWcZfeQ7iEbPyW5B0vPg/zh-cn_image_0000002815739198.png?HW-CC-KV=V1&HW-CC-Date=20261226T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=B08AC6CC429CD05711779F0EBE7DD89DCEF0E55B7C7C81ED372067E334CAC2D1)

   **说明** 

   推送服务权益为项目级。如果项目中已有其他应用开通过推送服务，则添加新应用时无需再次开通。
4. 若项目当前未配置数据处理位置，系统会弹出提示，在提示框中点击“确定”，然后在弹出的窗口中完成数据处理位置的设置，最后点击“确定”。

   后续需要重新设置或更新，可以参见[设置数据处理位置](push-config-setting.md#可选设置数据处理位置)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/05YgLahET3uhiDsuL8r7eA/zh-cn_image_0000002815579228.png?HW-CC-KV=V1&HW-CC-Date=20261226T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA0FFCD8A85EEE22467445A375CD0AFDE31EA18F784D190F76FFB729707FCA1A)

   **说明** 

   * 对于Wearable设备，推送服务支持的国家/地区请参见[支持的国家/地区](push-country.md)，可根据应用的服务范围设定数据处理位置。
   * 对于其他设备，推送服务仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外），数据处理位置固定为中国。

完成以上步骤后，即为项目开通了推送服务。后续可在“项目设置 > 开放能力管理”查看**推送服务**，通过“增长 > 推送服务”设置通知、查阅报告或修改配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/L4junAqCTQmk1B0thskp4A/zh-cn_image_0000002843858971.png?HW-CC-KV=V1&HW-CC-Date=20261226T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8A518010DAB5CFC82584E2B406E5063661A240BEF94AFE02AA7A7DB7AE51F37)

## 开发调试

开发调试前，需完成密钥和证书请求文件生成、调试证书和Profile申请、设备注册及签名配置。从DevEco Studio 6.0.0 Beta5起，可通过更高效的[自动签名](push-config-setting.md#自动签名推荐)方案完成以上配置，而之前版本还是需要通过使用[手动签名](push-config-setting.md#手动签名)方式完成。

### 自动签名（推荐）

[自动签名](ide-signing-auto.md)仅用于开发调试阶段，为开发者提供快速上手的调试测试方案，适用于绝大多数场景。复杂调试场景或应用发布请使用[手动签名](push-config-setting.md#手动签名)。

1. 在DevEco Studio中打开项目，点击右上角**项目结构**，在“签名配置”页签中登录已注册待开发项目的[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)账号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/LimFMfd8Tpejg95v2SjZCw/zh-cn_image_0000002843778991.png?HW-CC-KV=V1&HW-CC-Date=20261226T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=770EFF2599A496DF0212CCB2305EAB6172C53D5C9BF6372107FCC03D0E8296C6)

   登录成功后界面如下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/Y6JuEhCpSi6YOhEr8VmgKA/zh-cn_image_0000002815739200.png?HW-CC-KV=V1&HW-CC-Date=20261226T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AD642D0BB0758E361E4ABD1FFAEF54D0C2DE499514068E95C7D8372536A9195)
2. 勾选**自动生成签名文件**和**关联已注册应用**（确保包名与项目中的应用包名一致）。
3. 滚动至页面底部，点击**开通开放能力**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/rsLo4yOnTnihXZbJ5FRQTQ/zh-cn_image_0000002815579230.png?HW-CC-KV=V1&HW-CC-Date=20261226T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE0EE9634339A117E36488C46AE000B38B73D6397CC144FEBE60B306F5B96491)

   在**能力管理**页面勾选**Push Kit**并确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/yqRXA-NjQWqqB-EPIlWJRg/zh-cn_image_0000002843858973.png?HW-CC-KV=V1&HW-CC-Date=20261226T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=62D622E83C981E0950477A257DA3D6E8DF74F50CFBBA6C6FD148EA525CC68F25)

至此，即可在DevEco Studio中开始调试客户端代码。

### 手动签名

在[自动签名适用限制](ide-signing-auto.md#section2511949371)场景下或涉及[应用发布](push-config-setting.md#应用发布)时，请使用[手动签名](ide-signing-manual.md)。

1. 在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)官网上[申请调试证书](../app/agc-help-debug-cert-0000002283256797.md)。
2. 在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)官网上[注册调试设备](../app/agc-help-add-device-0000002283189937.md)。
3. 确保已按[开通步骤](push-config-setting.md#开通步骤)开通推送服务。
4. 在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)官网上[申请调试Profile文件](../doccenter-getting-started/agc-help-debug-profile-0000002248181278.md)。
5. 在DevEco Studio中[配置签名信息](ide-signing-manual.md#section15586174616)。

详细步骤请参见[手动签名](ide-signing-manual.md)。

## 应用发布

应用发布前，需完成发布签名的配置。先确保已按[开通步骤](push-config-setting.md#开通步骤)开通推送服务，然后重新[申请发布Profile文件](../app/agc-help-release-profile-0000002248341090.md)并完成[手动签名](push-config-setting.md#手动签名)。详情请参见[配置签名信息](ide-publish-app.md#section945904791115)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/97h5dyZnTE2gAFu_5XNvnQ/zh-cn_image_0000002843858971.png?HW-CC-KV=V1&HW-CC-Date=20261226T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A71E6FD8268982AAA1F92C3E4CF1DDB416264426DA671EF25A6AB40EB3ADE61)

## 申请推送场景化消息权益

推送服务支持多种场景化消息类型，其中部分场景化消息类型需要申请特殊权益才能正常发送，具体包括：通知消息自分类权益、推送语音播报消息权益、推送MDM消息权益和推送应用内通话消息权益。各权益申请方法详见[申请推送场景化消息权益](push-apply-right.md)。

**说明** 

未申请通知消息自分类权益时，**Push Kit默认将通知消息分类为资讯营销类消息**。资讯营销类消息每天可发送消息数量根据应用类型分为**2条**或**5条**。若发送通知消息被频控，请尝试发送测试消息或申请自分类权益。

## （可选）配置消息回执

开发者可借助[消息回执](push-msg-receipt.md)获取消息下达端侧后的状态，定位问题等。通过“增长 > 推送服务 > 配置”，在“配置”页签开通或关闭项目级和应用级的[消息回执](push-msg-receipt.md)。

**说明** 

* 若项目级的消息回执权益开通，应用级的消息回执权益未开通，则该应用消息回执权益取项目级的。
* 若项目级的消息回执权益开通，应用级的消息回执权益开通，则该应用消息回执权益取应用级的。

## （可选）设置数据处理位置

在[开通推送服务](push-config-setting.md#开通步骤)时会第一次设置数据处理位置，后续开发者可以在“项目设置 > 数据处理位置”页面重新设置或更新数据处理位置。

**说明** 

如果设置的数据处理位置与服务器位置不一致，或者与应用所服务的用户所在地不一致，都可能导致推送消息无法下发。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”，在项目列表中选择对应的项目，左侧导航栏选择“项目设置”。
2. 在项目列表中点击需要设置数据处理位置的项目。
3. 进入“项目设置 > 数据处理位置”页面，点击“管理”。
4. 按需设置数据处理位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/_miRa4apQAmmZmhmtSh3rw/zh-cn_image_0000002843778993.png?HW-CC-KV=V1&HW-CC-Date=20261226T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FBC7DB964097CAF39D2C08CF8B60DCD492331A4A58239F4CEA9A5C6D82B7C40)
5. 设置完成后，点击“保存”。
