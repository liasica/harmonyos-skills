---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-run-debug-configurations
title: 自定义运行/调试配置
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 自定义运行/调试配置
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:57+08:00
doc_updated_at: 2026-12-22
content_hash: sha256:3e0cca70690aa96485a7dc1ea50b924fdb046f8bcd624a1c3b1c48dc59e7c765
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

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/iYJnX3x_TnWJx7J_wuxFLw/zh-cn_image_0000002838366893.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=25230C61B3C1A1B81EC8D5C9D21E1A2CA6D2C08A2A19D3C90C201683ADB3B9CA "单击放大")按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/ff48eN76RNyKI3YSyOq7mA/zh-cn_image_0000002810166980.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=D61D311D613EB0335F0CB9211A04049EB49FCFF9BB22D1F5DCEAA04D12FC47A3 "单击放大")按钮打开配置界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/ylYL7rSuSwKDpOXnH-Y1ow/zh-cn_image_0000002838446899.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=940769FA08A325D96E1EE183BC1EB78DB552A207C83F93AA4A5D55C0CB593E5C)

在配置界面中点击**调试器**选项并设置**调试类型**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/b3LEBmI1QPq2pzTr-Ai0DQ/zh-cn_image_0000002838446903.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=246B22244A0DE3348BF3D46E750730FA9603B84235D2A6F5CF608E232074C9F2)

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

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/1J0RaNndRWGg4wOAIlAECQ/zh-cn_image_0000002810166984.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=80833C539A9753DF2E25259AACDA70FE17B109D550316A722D3DAA335B9C9D13 "单击放大")按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/-ZSn-Ll_RQi9lOxa7fbNtw/zh-cn_image_0000002810166964.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=83DF3E5C73F8E867695C8046FDA3EDE65B2E28A630FBA2045E5DFFA6805BE210 "单击放大")按钮打开配置界面。在配置界面**通用**中设置指定模块的HAP安装方式，勾选**保留应用数据**，则表示采用覆盖安装方式，保留应用/元服务缓存数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/4YS49QRQQGSy98svIwA51g/zh-cn_image_0000002810326964.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=05D870EEE70646898A4DC44E4C21923ADD6B2EBCD9E92B883A4CC282E66D83CC)

### 配置自定义调试参数

如果未进行自定义，将按默认配置安装和运行应用。如果开发者需要对应用安装、运行等流程增加参数配置，可在**安装参数**和**启动参数**下进行配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/cZW0Qm2NTvu3N9Q233YIgA/zh-cn_image_0000002810166974.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=F39C87A197C1CC69FD0FBA8BDAD6E670DD616FEC16BDA3AC150E37CBBBDC0416)

* **安装参数**
  + **启用源码行跳转**：勾选**启用源码行跳转**表示在构建产物中系统组件增加debugline属性，用于开启[ArkUI 界面检查器源码跳转功能](ide-hmos-arkui-inspector.md#section44774145517)。
  + **安装标志**：输入bm install命令相关的选项，请参见[bm install 参数](bm-tool.md#安装命令install)。如设置"-w 360"，表示将超时等待时间设置为360秒。
* **启动参数**
  + **启动**：指定在安装应用后启动的Ability。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/taHMo36eSty9escmUdX7Nw/zh-cn_image_0000002810326952.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=685B9E86F820F6B0F7B813094F871BAA5FB7C796EFF0FBAF344BA850C9D81AD7)

    - **空**：只安装不启动任何Ability。
    - **默认 Ability**：默认的EntryAbility，即module.json5文件中配置了“skills”属性的第一个ability；若无配置“skills”属性的ability，则取“mainElement”指定的ability（该ability需存在于“abilities”数组内）；若“mainElement”未指定，则取“abilities”数组内的第一个ability。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/Nvp2mN0TQWGM_GN3Gm4dAQ/zh-cn_image_0000002838366903.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=06EC22D04C56747F9FF29CCE5F38E7BBB835C50E9910D0C512CC073FD99A767D "单击放大")
    - **指定 Ability**：工程中的UIAbility或ExtensionAbility。

      可以在工程中添加UIAbility或ExtensionAbility，详细请参阅[UIAbility开发指导](uiability.md)或[ExtensionAbility开发指导](extensionability-overview.md)。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/1j8LXtocScSLwcNOrzttbg/zh-cn_image_0000002838366889.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=7752D56691D52202BBAE776089B386312A524880AE2D5FB4A2C4025D959054DD)
  + **启动标志**：输入aa start命令相关的选项，请参见[aa start 参数](aa-tool.md)。

### 配置环境变量

如果开发者需要配置和管理应用开发环境，以及控制应用程序的行为，可配置环境变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/dW09humlQZaent_hydUTMw/zh-cn_image_0000002810326970.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7895993B056C06599F9C0BE3D011B0A75580E8193CC0CC8F0EF9DE08042AD92)

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/PkZzE45ITQi5WX5kXlTvsA/zh-cn_image_0000002838366891.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=1ED9D1A840FDB4ADADF56D1F40559A06C6ADC59A6B9ED8291F8B3C4F820BC280)按钮，新增一行配置项。当前支持以下配置项：

* ASAN\_OPTIONS：在运行时配置ASan的行为，包括设置检测级别、输出格式、内存错误报告的详细程度等，具体可配置的value请参见[配置参数](../doccenter-app-quality/bpta-stability-asan-detection.md#配置参数)。若开发者未配置log\_exe\_name、abort\_on\_error，DevEco Studio将自动填充。ASAN\_OPTIONS是应用级别的，只在entry和feature模块中配置生效，HAR/HSP模块配置不生效。

**说明** 

当配置环境变量后，**保留应用数据**覆盖安装不生效。

环境变量配置完成后，需确保环境变量已勾选。

## 多模块调试

### 安装多个模块

如果一个工程中同一个设备存在多个模块（如存在entry和feature模块），且存在模块间的调用时，在调试阶段需要同时安装多个模块的Hap包到设备中。此时，需要在**多包推送**中选择多个模块，启动调试时，DevEco Studio会将所有的模块都安装到设备上。

设置方法如下：

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/Df_IhVPyRdWYsmATwT_uJA/zh-cn_image_0000002838446915.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAE828705F59C1837924F022733044D2B34C7CD828F384883D17324DCA53832E "单击放大")按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/p5_kQD23TmWlwbqMDr5wzQ/zh-cn_image_0000002838366905.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=28DB1537D4084715FAC6FB0B8C4CFE4559C8944FA060BD6084804B0C5FE0017D "单击放大")按钮打开配置界面。在配置界面**通用**中，勾选**多包推送**，选择多个模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/RRMTn4-AT9iGpHvFiX1Djw/zh-cn_image_0000002838446907.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CC222685CFF74EF16EE557859614F4AED3E1D4664C1B95EEBDAA2F704377958)

### 自动安装依赖

如果一个工程中entry/feature/HSP模块直接依赖其他HAR/HSP模块（如entry模块依赖HSP模块）及间接依赖其他模块（如entry模块依赖HAR模块，HAR又依赖HSP模块），在调试阶段需要同时安装模块包及其所有依赖模块的包到设备中，此时，可以设置**自动依赖**，启动调试时会自动将所有依赖的模块都安装到设备上。

设置方法如下：

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/ZS4Iq0Z-RhGIiqifTPOPSA/zh-cn_image_0000002810166966.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BC79DDBE335902C20E4DDE6E7ADDB6AD0740DE5EBF82189C01EA85B6306E899 "单击放大")按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/KajWUFSoTx2DIVOdC7VEEg/zh-cn_image_0000002838446901.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B651460942911A2C719BACB14724332BE1C81DFECD86B75C5B5BA0464A702FB "单击放大")按钮打开配置界面。在配置界面**通用**中，勾选**自动依赖。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/1AO3vlOMScqIWzDP2NLE1A/zh-cn_image_0000002810326950.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DB94029609A264A76BC9CD3ABE536933DFF039B340A364D0BB791F7D92B4D7D)

在**前置任务**中，可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/fVMHM8YBRYm1iyX2CqOS8g/zh-cn_image_0000002838366899.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=B561EACC3B983C03EA9FA20A109F2DC65257205134DA3C86846B6DB5B46A2305 "单击放大")添加应用启动前的任务，也可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/jP8ypyabTDqBxlP-Ij_FOw/zh-cn_image_0000002838446913.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=F56522D447D4CF08FE4E7755BEBC4CD0FBFB899FC5568C7338C82CEF6F1B051C "单击放大")移除任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/Io0EyDuORHWmwhF5bOF1jg/zh-cn_image_0000002810166962.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=532B41DE9A327293D52CA0D2E7222A72B3A819F0A3F0C30D23C2D21E27BF9206 "单击放大")

在勾选**自动依赖**后，可以同时勾选**多包推送**，从而达到推送所有包的效果。
