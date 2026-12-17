---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-run-debug-configurations
title: 自定义运行/调试配置
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 自定义运行/调试配置
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:46+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:3cacf5f6c9fe53393c1c1a4e51ed4c5e104a95af24c50a21fc9195870189d008
---

## 配置应用可调试

应用是否支持调试，根据app.json5的debug字段和build-profile.json5的debuggable字段综合判断，app.json5的优先级高于build-profile.json5。

1. 在app.json5中配置debug字段：
   * true：应用支持调试。
   * false：应用不支持调试。
2. 如果没有配置debug字段，则根据build-profile.json5的debuggable字段判断应用是否支持调试。
   * true：应用支持调试。当[构建模式](ide-hmos-hvigor-compilation-options-customizing-guide.md#section192461528194916)不是release时，debuggable的缺省值是true，即支持调试。
   * false：应用不支持调试。当构建模式为release时，debuggable的缺省值是false，即不支持调试。

## 设置调试代码类型

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/_tlEocN0S3SoB-rc9aeNag/zh-cn_image_0000002838366893.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7085154BFD2F49AD289D3B468A61A5F06D3E21EB80CBBDBB785C9DA3D7A6937 "单击放大")按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/LrdmxZu5TGmwWZ_pkKwejQ/zh-cn_image_0000002810166980.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=941C9F52CE311B4C89408E6E051E4BAAEEFE3AE07E7B147833BA720E716AA183 "单击放大")按钮打开配置界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/7mc0oQU_TKKaO5NfH7U2rg/zh-cn_image_0000002838446899.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=02AA73E7336E24A7D54D10369EFA2E393CF090D01A6D3A1BA513A3B1148B62C6)

在配置界面中点击**调试器**选项并设置**调试类型**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/HvR2lCCTS8K1zKsQmY0I5Q/zh-cn_image_0000002838446903.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=B74D64086EDA1455CDDBD5C826FFFDEBB6656A6C1B63A57104BC81FEAE5F0D47)

工程调试类型默认为Detect Automatically，关于各调试类型的说明如下表所示：

**表1** 调试类型配置项

| 调试类型 | 调试代码 |
| --- | --- |
| **Detect Automatically** | 新建工程默认调试器选项。根据工程模块及其依赖的模块涉及的编程语言，自动启动对应的调试器。 |
| **ArkTS/JS** | * 调试ArkTS代码 * 调试JS代码 |
| **Native** | 仅调试C/C++代码 |
| **Dual(ArkTS/JS + Native)** | 调试C/C++工程的ArkTS/JS和C/C++代码 |

## 设置HAP安装方式

在调试阶段，HAP在设备上的安装方式有2种，可以根据实际需要进行设置。

* 安装方式一：先卸载应用/元服务后，再重新安装。该方式会清除设备上应用/元服务所有的缓存数据。

  DevEco Studio支持当代码无变化时，不进行推包安装。即根据模块有无变化来判断是否重新推送安装模块包，在运行调试时仅将有变化的模块及依赖它的模块重新推送安装至设备上。如entry依赖了HSP模块，当HSP模块有变化，运行调试时将同时推送安装HSP模块和entry模块。
* 安装方式二：采用覆盖安装方式，不卸载应用/元服务，该方式会保留应用/元服务的缓存数据。

设置方法如下：

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/orqNwpfGQIOB6MgVGMEr6A/zh-cn_image_0000002810166984.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=658EB22259C3390A4E37DB49C4000D442D9788C4AA16D58CA39715CEA7D224B8 "单击放大")按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/gQifPic3SG-7apgOFzupfw/zh-cn_image_0000002810166964.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD84420CF0539ADECA282DC81C131132EC669E71B9567C529208E6BB428D5238 "单击放大")按钮打开配置界面。在配置界面**通用**中设置指定模块的HAP安装方式，勾选**保留应用数据**，则表示采用覆盖安装方式，保留应用/元服务缓存数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/EC3Ps_meQuah1TP7CKrCfQ/zh-cn_image_0000002810326964.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AC72BB1A38AF8AF94F24DE4AF3D1CF30ECA998024435FD2652F8CB04D223D9F)

### 配置自定义调试参数

如果未进行自定义，将按默认配置安装和运行应用。如果开发者需要对应用安装、运行等流程增加参数配置，可在**安装参数**和**启动参数**下进行配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/NCedOckwRaqYw8XTm6IPVg/zh-cn_image_0000002810166974.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDF148389506AA139D91EDBB64D6B941BC18CC3FE3883E44A41AE22954188F6E)

* **安装参数**
  + **启用源码行跳转**：勾选**启用源码行跳转**表示在构建产物中系统组件增加debugline属性，用于开启[ArkUI 界面检查器源码跳转功能](ide-hmos-arkui-inspector.md#section44774145517)。
  + **安装标志**：输入bm install命令相关的选项，请参见[bm install 参数](bm-tool.md#安装命令install)。如设置"-w 360"，表示将超时等待时间设置为360秒。
* **启动参数**
  + **启动**：指定在安装应用后启动的Ability。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/ELqluYLVQymf7uxVTOBUxg/zh-cn_image_0000002810326952.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A77188699CF908FA21E85D31E62DA48DE945DCB571D7294F9B71483DA3CCCF6)

    - **空**：只安装不启动任何Ability。
    - **默认 Ability**：默认的EntryAbility，即module.json5文件中配置了“skills”属性的第一个ability；若无配置“skills”属性的ability，则取“mainElement”指定的ability（该ability需存在于“abilities”数组内）；若“mainElement”未指定，则取“abilities”数组内的第一个ability。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/ygII8-w9QT-gwsf7RrMchg/zh-cn_image_0000002838366903.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=5466C41D2FCF31B25549B56CB6A629ADE6ADA017C7E86627D7B717219C0DBE75 "单击放大")
    - **指定 Ability**：工程中的UIAbility或ExtensionAbility。

      可以在工程中添加UIAbility或ExtensionAbility，详细请参阅[UIAbility开发指导](uiability.md)或[ExtensionAbility开发指导](extensionability-overview.md)。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/LnmN6T6bQQqm9FBbilr4CQ/zh-cn_image_0000002838366889.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=84F8DFBD1C3ED418B7389C38DE29BFC267D2CF4B79DE163C06D6E80279CC41DC)
  + **启动标志**：输入aa start命令相关的选项，请参见[aa start 参数](aa-tool.md)。

### 配置环境变量

如果开发者需要配置和管理应用开发环境，以及控制应用程序的行为，可配置环境变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/a2Rc9_A7Q0KpOgym6V8Rkg/zh-cn_image_0000002810326970.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=20283978ECA623AEA1C4BD0557CADB56207B191386FC2202116E6B728146E913)

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/F68YKl9hQDmA39jVAdCNFQ/zh-cn_image_0000002838366891.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E839C3568957A84214955BE0DC203412A6A65584FFFBB7B10DCE4DD81D985E0)按钮，新增一行配置项。当前支持以下配置项：

* ASAN\_OPTIONS：在运行时配置ASan的行为，包括设置检测级别、输出格式、内存错误报告的详细程度等，具体可配置的value请参见[配置参数](../best-practices/bpta-stability-asan-detection.md#section1496994494018)。若开发者未配置log\_exe\_name、abort\_on\_error，DevEco Studio将自动填充。ASAN\_OPTIONS是应用级别的，只在entry和feature模块中配置生效，HAR/HSP模块配置不生效。

**说明** 

当配置环境变量后，**保留应用数据**覆盖安装不生效。

环境变量配置完成后，需确保环境变量已勾选。

## 多模块调试

### 安装多个模块

如果一个工程中同一个设备存在多个模块（如存在entry和feature模块），且存在模块间的调用时，在调试阶段需要同时安装多个模块的Hap包到设备中。此时，需要在**多包推送**中选择多个模块，启动调试时，DevEco Studio会将所有的模块都安装到设备上。

设置方法如下：

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/tDIDPh7iQMuelO-cso4UKg/zh-cn_image_0000002838446915.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=054E604D993FC53A3A07474A31E74FEA098CAB37E2A3283573FBDE592F66854D "单击放大")按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/_V7p6jdTRpu0h-4xbYc8kQ/zh-cn_image_0000002838366905.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=2303DA8772AC6D979F87B0623C65A9433007CB1B1319B60DDD81A694CC2B63AD "单击放大")按钮打开配置界面。在配置界面**通用**中，勾选**多包推送**，选择多个模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/CyB9qt-3QgqB-WQj4iJE4w/zh-cn_image_0000002838446907.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1AD449356E278A03218314B53623216BC023089B097FD1279E758FBDCC15EBC)

### 自动安装依赖

如果一个工程中entry/feature/HSP模块直接依赖其他HAR/HSP模块（如entry模块依赖HSP模块）及间接依赖其他模块（如entry模块依赖HAR模块，HAR又依赖HSP模块），在调试阶段需要同时安装模块包及其所有依赖模块的包到设备中，此时，可以设置**自动依赖**，启动调试时会自动将所有依赖的模块都安装到设备上。

设置方法如下：

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/jTaMkNHRTpOovQgtmw0fDw/zh-cn_image_0000002810166966.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=E706E21738F066FAD33E2D0AA209A06EB7210A921E31245845534542D3FA30D7 "单击放大")按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/1D9YG2A7Tw6v4qBp_X4MIw/zh-cn_image_0000002838446901.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=A240AF65244BA1CD53C4BE38C1EE3D5B66354068748DDB84C1ED12BD68DD3612 "单击放大")按钮打开配置界面。在配置界面**通用**中，勾选**自动依赖。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/E_q7J1f9TbGuL9YWUe3lOw/zh-cn_image_0000002810326950.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=301AF17238867D93564A65970D73FD9676FB7C94A752774B0B10907C9CB188FA)

在**前置任务**中，可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/SwrLBkv9RliJTusjDlEv7g/zh-cn_image_0000002838366899.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=32A051E8FD089A872DF6CCC4E528EA7DDA08BA2A80E314AB88881E432F3EE8D3 "单击放大")添加应用启动前的任务，也可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/BedUvSdsRFKnwyO9SWSjwg/zh-cn_image_0000002838446913.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=59C3D6D80F1A9810014C2943FD4ECF65EF5D9402A31A3285496C9409370173AD "单击放大")移除任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/9S2MXhA6SzyQuMqwutDgHQ/zh-cn_image_0000002810166962.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=61F26993703D627246EB0008BB016348834E83DECCC780242BC1B25F5E041230 "单击放大")

在勾选**自动依赖**后，可以同时勾选**多包推送**，从而达到推送所有包的效果。
