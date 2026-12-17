---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-run-debug-configurations
title: 自定义运行/调试配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 自定义运行/调试配置
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:33+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:fe699d8543c9e30dca2fca65de6b19596ac3aa946c6772dd936feec35ed480d0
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/hhrRmmZIQqOlk0YjGDlsZA/zh-cn_image_0000002821823331.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBB2E2F8FACB0AA57C6559B4BFF29859F1E428FB0AFBDD501E3DB2745500CB85)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/ECnAUFKZRTOD2OVZkhyX5g/zh-cn_image_0000002821823321.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=148B5D14CE506591E24E5E9F763BC4B8DE39A54678569A0338F488A0CED363BA)

### 配置自定义调试参数

如果未进行自定义，将按默认配置安装和运行应用。如果开发者需要对应用安装、运行等流程增加参数配置，可在“Installation Options”和“Launch Options”下进行配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/MlgSiofSQfmQQo66QEZclQ/zh-cn_image_0000002793023372.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=532B8FA01D3A5F1FABC044205CA4E5AE4F50154E2D1E558CB65C852BFA6CEC6C)

* Installation Options
  + DebugLine Support：勾选Enable DebugLine表示在构建产物中系统组件增加debugline属性，用于开启[ArkUI Inspector源码跳转](ide-arkui-inspector.md#section1226015494335)功能。
  + Install Flags：输入bm install命令相关的选项，请参见[bm install 参数](bm-tool.md#安装命令install)。如可以设置“-w 360”，表示将超时等待时间设置为360秒。
* Launch Options
  + Launch：指定在安装应用后启动的Ability。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/3rspycgmQkq2whcUQh-AYg/zh-cn_image_0000002821823319.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=41E13A590C45D56CD7E536FC15876F7EBA999F0D7C1AA8DBC4F7392AC91446D7)
    - Nothing：只安装不启动任何Ability。
    - Default Ability：默认的EntryAbility。
      * Stage模型：module.json5文件中配置了“skills”属性的第一个ability；若无配置“skills”属性的ability，则取“mainElement”指定的ability（该ability需存在于“abilities”数组内）；若“mainElement”未指定，则取“abilities”数组内的第一个ability。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/2_dOoF0YS0Co0ANrBhTOmQ/zh-cn_image_0000002792863410.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1C24E4A08580B37F6EC5C7BEB84FB7501DEC0FB2199370674E691F72D97ED7D "单击放大")
      * FA模型：config.json文件中配置了“skills”属性的第一个ability；若无配置“skills”属性的ability，则取“mainAbility”指定的ability（该ability需存在于“abilities”数组内）；若“mainAbility”未指定，则取“abilities”数组内的第一个ability。
    - Specified Ability：工程中的UIAbility或ExtensionAbility。

      您可以在工程中添加UIAbility或ExtensionAbility，详细请查看[UIAbility开发指导](uiability.md)或[ExtensionAbility开发指导](extensionability-overview.md)。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/NjQWSH9tRwqDeZNnKYiAHg/zh-cn_image_0000002821743317.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=8296CAA5EBFCD7AE83A36545EA17D206F206725B5DE1D3FEAF921D945722402B)
  + Launch Flags：输入aa start命令相关的选项，请参见[aa start 参数](aa-tool.md)。

### 配置环境变量

如果开发者需要配置和管理应用开发环境，以及控制应用程序的行为，可在**Environment Variables**下配置环境变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/ik8zo7ATTuiS0cmtfaNAjQ/zh-cn_image_0000002793023376.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=2125820CBFF0447FAD2959439324DF833397C1C2F7728F3CAFBA87E24376B306)

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/8ftvnpGkR8ai5v_ko_cAnQ/zh-cn_image_0000002792863414.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9CF120EE37D2206DDD7F9E10B988BD8BACF6562F5723D8034C0FED9CD9D7740)按钮，新增一行配置项。当前支持以下配置项：

* ASAN\_OPTIONS：在运行时配置ASan的行为，包括设置检测级别、输出格式、内存错误报告的详细程度等，具体可配置的value请参见[配置参数](../best-practices/bpta-stability-asan-detection.md#section1496994494018)。若开发者未配置log\_exe\_name、abort\_on\_error，DevEco Studio将自动填充。ASAN\_OPTIONS是应用级别的，只在entry和feature模块中配置生效，HAR/HSP模块配置不生效。

**说明** 

当配置Environment Variables后，“Keep Application Data”覆盖安装不生效。

环境变量配置完成后，需确保环境变量已勾选，勾选后点击**Apply**才可生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/rqzbMAFCTHGTul-5Ma24RQ/zh-cn_image_0000002821743319.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0042D5835F14D72D8026C10A6960968A0E7AD557E98D11AC264BABFC9F4BC00)

## 自动映射WebView调试链接

当应用中含有需要调试的WebView组件页面时，可以通过浏览器的DevTools工具进行页面调试，具体可参考[使用DevTools工具调试前端页面](web-debugging-with-devtools.md)。调试WebView组件需要执行转发端口等繁琐的命令行操作，因此可以在DevEco Studio中勾选**Auto WebView Debug**，该操作会在应用启动后两分钟内自动监听可调试的WebView进程并完成端口转发。

该功能从DevEco Studio 5.0.5 Release版本开始支持。

设置方法如下：

单击**Run** **>** **Edit Configurations**，在**General**中，勾选**Auto WebView Debug**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/BBoQPnWVRLqkmRfje_M4NQ/zh-cn_image_0000002821823309.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=0470BD0B1076A2A2BA871FC5149156F07C86EB8AB34444BA44598647890C1CC4)

开启后，当检测到设备上有可调试的WebView组件进程时，会在Run面板中打印转发成功的端口，通过浏览器的DevTools工具连接该端口即可进行WebView调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/8W7h22cQQBGTwu-V-0PMbQ/zh-cn_image_0000002821743327.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=57530537EAB27135730AA934529ED59E5A2B62D439377C8C1371578C7DDDAE10)

## 多模块调试

### 安装多个模块

如果一个工程中同一个设备存在多个模块（如存在entry和feature模块），且存在模块间的调用时，在调试阶段需要同时安装多个模块的Hap包到设备中。此时，需要在**Deploy Multi Hap****/Hsp**中选择多个模块，启动调试时，DevEco Studio会将所有的模块都安装到设备上。

设置方法如下：

单击**Run > Edit Configurations**，在**Deploy Multi Hap****/Hsp**中，勾选**Deploy Multi Hap/Hsp Packages**，选择多个模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/P0A6Bz6eSj6e0zBJlyvFmw/zh-cn_image_0000002792863398.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3F571423E9C0205F53CC5D18B8C42AC03F51638E64ECD15E93CC8E7DC2A783A)

### 自动安装依赖

如果一个工程中entry/feature/HSP模块直接依赖其他HAR/HSP模块（如entry模块依赖HSP模块）及间接依赖其他模块（如entry模块依赖HAR模块，HAR又依赖HSP模块），在调试阶段需要同时安装模块包及其所有依赖模块的包到设备中，此时，可以设置**Auto Dependencies**，启动调试时会自动将所有依赖的模块都安装到设备上。

设置方法如下：

单击**Run > Edit Configurations**，在**General**中，勾选**Auto Dependencies。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/wkrNiaEYRwOMYDJmWzbXtA/zh-cn_image_0000002821823329.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFEDA1C30DD397DB541EA9D6E6CB74A1F2A38C450D44F247A8E94DA00CDFA004)

在Before launch窗格中，您可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/P0gvdjSTTjmnlTUXE_-wLA/zh-cn_image_0000002792863416.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=79C89398A913E314A2167F06B498B86BC5BCEF620C79745A3E3AA86369F032A1)添加应用启动前的任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/ebB9GkVXRP2TKY8uzUlguA/zh-cn_image_0000002793023380.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=A49267A2BFC54E37682ECE3A4A8562EB072B73C31C323431D73AF8CAFB168012)

也可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/3Lv-9lgaSg6V32JPeZWB_Q/zh-cn_image_0000002793023382.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A9F4A5621BDDFA20F48F9C9EBE52A5C73BE0341585FDA86D830715A8CEC9969)移除任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/UFhCEU0zRUml0VewCNWXHQ/zh-cn_image_0000002793023368.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=94AB8BB202565F1A8D328F859C9F745AB05E8012D8C8E7559C719A3291D26572)

在勾选**Auto Dependencies**后，可以同时勾选**Deploy Multi Hap/Hsp Packages**，从而达到推送所有包的效果。

## 多设备运行

从DevEco Studio 6.0.2 Beta1版本开始，支持同时在多个设备上运行应用，包括真机和已启动的模拟器。

1. 在设备选择框中，点击**Select Multiple Devices**，弹出多设备选择框。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/gzIPdrAZSLOYY0isPCfP0Q/zh-cn_image_0000002792863402.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C985A895E3C51D38EC5F07BC03B1BF7D864BB79F6105FF44B36CD3A3A8AACE7)
2. 选择需要推包运行的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/kTh4HVU1Qc6Lk7UDTw16kg/zh-cn_image_0000002793023384.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C7BD729E80F8F9C3FBF84D76C95549EF592647D884AA53BF127C41BF00F3363)
3. 设备栏会出现Multiple Devices(N)，表示选中N个设备，点击运行按钮即可同时在选中设备上运行应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/uP7b8zXvTe2iTV7SdkyGHA/zh-cn_image_0000002821823327.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C6E63BA2EE42E0C2124D013628BF29458BD57CD6258819B399A485328DF954B)
