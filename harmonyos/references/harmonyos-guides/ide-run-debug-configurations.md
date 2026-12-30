---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-run-debug-configurations
title: 自定义运行/调试配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 自定义运行/调试配置
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:37+08:00
doc_updated_at: 2026-12-22
content_hash: sha256:fd880d46089967fddd09a7311a602d2d86612fa6ddfe3b0c714993e1d2bac679
---

## 配置应用可调试

应用是否支持调试，根据app.json5的debug字段和build-profile.json5的debuggable字段综合判断，app.json5的优先级高于build-profile.json5。

1. 在app.json5中配置debug字段：
   * true：应用支持调试。
   * false：应用不支持调试。
2. 如果没有配置debug字段，则根据build-profile.json5的debuggable字段判断应用是否支持调试。
   * true：应用支持调试。当[构建模式](ide-hvigor-compilation-options-customizing-guide.md#section192461528194916)不是release时，debuggable的缺省值是true，即支持调试。
   * false：应用不支持调试。当构建模式为release时，debuggable的缺省值是false，即不支持调试。

## 设置调试代码类型

点击**Run > Edit Configurations > Debugger**，选择相应模块，设置Debug type即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/NOGgsCFKQfqfqgHCFVWbZg/zh-cn_image_0000002821823331.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=672683F8D6664841A2B1FA850AD9322A3DFCA43D036258845B9222D90A9372F3)

工程调试类型默认为**Detect Automatically**，关于各调试类型的说明如下表所示：

**表1** 调试类型配置项

| 调试类型 | 调试代码 |
| --- | --- |
| **Detect Automatically** | 新建工程默认调试器选项。根据工程模块及其依赖的模块涉及的编程语言，自动启动对应的调试器。 |
| **ArkTS/JS** | * 调试ArkTS代码 * 调试JS代码 |
| **Native** | 仅调试C/C++代码 |
| **Dual(ArkTS/JS + Native)** | 调试C/C++工程的ArkTS/JS和C/C++代码 |

## 设置HAP安装方式

在调试阶段，HAP在设备上的安装方式有2种，可以根据实际需要进行设置。

* 安装方式一：先卸载应用/元服务后，再重新安装，该方式会清除设备上应用/元服务所有的缓存数据。

  从DevEco Studio 4.1 Canary2版本开始，支持当代码无变化时，不进行推包安装。即根据模块有无变化来判断是否重新推送安装模块包，在运行调试时仅将有变化的模块及依赖它的模块重新推送安装至设备上。如entry依赖了HSP模块，当HSP模块有变化，运行调试时将同时推送安装HSP模块和entry模块。
* 安装方式二：采用覆盖安装方式，不卸载应用/元服务，该方式会保留应用/元服务的缓存数据。

设置方法如下：

单击**Run > Edit Configurations**，设置指定模块的HAP安装方式，勾选**Keep Application Data**，则表示采用覆盖安装方式，保留应用/元服务缓存数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/7FD8TlhITdeLpmAZqpZhfQ/zh-cn_image_0000002821823321.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=30E39DB66A734EDF6C971CD9FE83276A471D71B3D2A891DE442873CF9144D39E)

### 配置自定义调试参数

如果未进行自定义，将按默认配置安装和运行应用。如果开发者需要对应用安装、运行等流程增加参数配置，可在“Installation Options”和“Launch Options”下进行配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/9BwCRYKVTWiFyE8cPcyjtg/zh-cn_image_0000002793023372.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=D85AD346B4A26ACF18828DD024BFBA0AD59CE77E1766A7EC27D76AD69867248D)

* Installation Options
  + DebugLine Support：勾选Enable DebugLine表示在构建产物中系统组件增加debugline属性，用于开启[ArkUI Inspector源码跳转](ide-arkui-inspector.md#section1226015494335)功能。
  + Install Flags：输入bm install命令相关的选项，请参见[bm install 参数](bm-tool.md#安装命令install)。如可以设置“-w 360”，表示将超时等待时间设置为360秒。
* Launch Options
  + Launch：指定在安装应用后启动的Ability。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/Kc4X0XabSTCWNGuZTnXpOg/zh-cn_image_0000002821823319.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=270E3B5B71987299876ADE16BCAB2807C7B4F7E6D6396885A693D535CFBC7E73)
    - Nothing：只安装不启动任何Ability。
    - Default Ability：默认的EntryAbility。
      * Stage模型：module.json5文件中配置了“skills”属性的第一个ability；若无配置“skills”属性的ability，则取“mainElement”指定的ability（该ability需存在于“abilities”数组内）；若“mainElement”未指定，则取“abilities”数组内的第一个ability。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/kz0v9zVSSNGtbPCCa_S8_w/zh-cn_image_0000002792863410.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F8A6A048C0BD5437FDC08B544ED3852F0EFDE2FED8238EDF2CE2F2758E6DCA7 "单击放大")
      * FA模型：config.json文件中配置了“skills”属性的第一个ability；若无配置“skills”属性的ability，则取“mainAbility”指定的ability（该ability需存在于“abilities”数组内）；若“mainAbility”未指定，则取“abilities”数组内的第一个ability。
    - Specified Ability：工程中的UIAbility或ExtensionAbility。

      您可以在工程中添加UIAbility或ExtensionAbility，详细请查看[UIAbility开发指导](uiability.md)或[ExtensionAbility开发指导](extensionability-overview.md)。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/GuFC9wLJTMuwVQIoDYTm7Q/zh-cn_image_0000002821743317.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9F61DF41BCEA6814EEA94B2EE81D62856C82370CA40208D40E184AD086D0BA6)
  + Launch Flags：输入aa start命令相关的选项，请参见[aa start 参数](aa-tool.md)。

### 配置环境变量

如果开发者需要配置和管理应用开发环境，以及控制应用程序的行为，可在**Environment Variables**下配置环境变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/Wr_YI4-UTZy3c19mbndoOA/zh-cn_image_0000002793023376.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DD51C00FDDF8879AF7CFAB19FB819AB76CF6918C9F06BFBA96279AA342EABED)

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/1bqCHAwrSBS9ZGV3uU3FqQ/zh-cn_image_0000002792863414.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=70365ADB961617E8536562BAACE3EBB1DBAFC2BE4852ACBCC46D28A3B731673F)按钮，新增一行配置项。当前支持以下配置项：

* ASAN\_OPTIONS：在运行时配置ASan的行为，包括设置检测级别、输出格式、内存错误报告的详细程度等，具体可配置的value请参见[配置参数](../doccenter-app-quality/bpta-stability-asan-detection.md#配置参数)。若开发者未配置log\_exe\_name、abort\_on\_error，DevEco Studio将自动填充。ASAN\_OPTIONS是应用级别的，只在entry和feature模块中配置生效，HAR/HSP模块配置不生效。

**说明** 

当配置Environment Variables后，“Keep Application Data”覆盖安装不生效。

环境变量配置完成后，需确保环境变量已勾选，勾选后点击**Apply**才可生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/fQcF0LNjSZ2cFSe1Oz1-Bg/zh-cn_image_0000002821743319.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=59029E6298CC588F55115374C017B431EB52CBFAC236B40A7BF2840C7ECC51F6)

## 自动映射WebView调试链接

当应用中含有需要调试的WebView组件页面时，可以通过浏览器的DevTools工具进行页面调试，具体可参考[使用DevTools工具调试前端页面](web-debugging-with-devtools.md)。调试WebView组件需要执行转发端口等繁琐的命令行操作，因此可以在DevEco Studio中勾选**Auto WebView Debug**，该操作会在应用启动后两分钟内自动监听可调试的WebView进程并完成端口转发。

该功能从DevEco Studio 5.0.5 Release版本开始支持。

设置方法如下：

单击**Run** **>** **Edit Configurations**，在**General**中，勾选**Auto WebView Debug**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/muhA871AS06ZIa5dn9OS6g/zh-cn_image_0000002821823309.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4DA5C0C3B54EBD83512D0308D61946A9565C240DF113462C4410FB38B557B0B)

开启后，当检测到设备上有可调试的WebView组件进程时，会在Run面板中打印转发成功的端口，通过浏览器的DevTools工具连接该端口即可进行WebView调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/516_EEqgS-m7tPWY6Pw_qA/zh-cn_image_0000002821743327.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E454D0417FD12948D812422CFEF124CEA126DABA18927135E6BD38B28C61D2D)

## 多模块调试

### 安装多个模块

如果一个工程中同一个设备存在多个模块（如存在entry和feature模块），且存在模块间的调用时，在调试阶段需要同时安装多个模块的Hap包到设备中。此时，需要在**Deploy Multi Hap****/Hsp**中选择多个模块，启动调试时，DevEco Studio会将所有的模块都安装到设备上。

设置方法如下：

单击**Run > Edit Configurations**，在**Deploy Multi Hap****/Hsp**中，勾选**Deploy Multi Hap/Hsp Packages**，选择多个模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/jeKpnZ9aSr-f_qAau0BUmA/zh-cn_image_0000002792863398.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=D676C6C10CFF145242ADEA2127FB1972201C8DC00B3347CEE02297CA0B04BD3C)

### 自动安装依赖

如果一个工程中entry/feature/HSP模块直接依赖其他HAR/HSP模块（如entry模块依赖HSP模块）及间接依赖其他模块（如entry模块依赖HAR模块，HAR又依赖HSP模块），在调试阶段需要同时安装模块包及其所有依赖模块的包到设备中，此时，可以设置**Auto Dependencies**，启动调试时会自动将所有依赖的模块都安装到设备上。

设置方法如下：

单击**Run > Edit Configurations**，在**General**中，勾选**Auto Dependencies。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/_fs0hDCJQL6IBUOzoZhLfA/zh-cn_image_0000002821823329.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=E236041C60DC2232B7C24A1396D4DD779573F990BD1EB1FF95276D42F4EF5915)

在Before launch窗格中，您可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/fFheljZUQWmX3KYIhGx-Vw/zh-cn_image_0000002792863416.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AF12C0297BD83397C9A898EF230AC97F76B372B2A1D78AF34F36C4E0B7F95EF)添加应用启动前的任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/eqYDRTeOTEm3RgWtAQTr9Q/zh-cn_image_0000002793023380.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F9C8E6718A95CCDBB723BE6AF5AB7545A7B44D90F3E3A017A0FE45229176EA2)

也可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/u1611XdJRUShgnAcQAMXAA/zh-cn_image_0000002793023382.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCCBE667E8837558E53E4CF6B271EBEEDED6BAEA493E365FB7117EF8CA01B1FE)移除任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/2BrPPOj_S0axv_BT72VHsg/zh-cn_image_0000002793023368.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0A939D1B0110EA13B83A3120A03F1601774C760BD87D97C3D2A776842AEACD6)

在勾选**Auto Dependencies**后，可以同时勾选**Deploy Multi Hap/Hsp Packages**，从而达到推送所有包的效果。

## 多设备运行

从DevEco Studio 6.0.2 Beta1版本开始，支持同时在多个设备上运行应用，包括真机和已启动的模拟器。

1. 在设备选择框中，点击**Select Multiple Devices**，弹出多设备选择框。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/yaZeqx1eRAOLGGE8fT7BJA/zh-cn_image_0000002792863402.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEF90206E3C3E7630A5AB79E14AD7C262E293F044699F69F9B2541BED7551E3E)
2. 选择需要推包运行的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/SzbDO9zOTs6X2pUZc25RzA/zh-cn_image_0000002793023384.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DDC3787E383FA09C8385B235FF52ED80097B6DAF99796506A86166DA0ED3617)
3. 设备栏会出现Multiple Devices(N)，表示选中N个设备，点击运行按钮即可同时在选中设备上运行应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/fXB0j6ZNTAWwgCFIHPbyyw/zh-cn_image_0000002821823327.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD612D567AA1DA8355420ABEAAF0F4AE8C33EBA1324073CAD8DABCDC48217ABB)
