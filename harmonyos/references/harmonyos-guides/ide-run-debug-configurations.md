---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-run-debug-configurations
title: 自定义运行/调试配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 自定义运行/调试配置
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:46+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:13d9b33210966bdc84f913671969cbe7772e79cbf83c180d63900dedf4be02c7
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/iFijPoIiQgKo-ER87hGY8w/zh-cn_image_0000002821823331.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EB1EF72AE1D77196C8E8B87849F1BEEFA4CEC8ADACE0F9565A047AF90CFDA8D)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/pms6jDCUQbyTH6_TEkmyCQ/zh-cn_image_0000002821823321.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=D97DB6CDAE3959CBA11AE394C4DCEB1BAACF94970AB120778D837B2AB1C72F1B)

### 配置自定义调试参数

如果未进行自定义，将按默认配置安装和运行应用。如果开发者需要对应用安装、运行等流程增加参数配置，可在“Installation Options”和“Launch Options”下进行配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/uAxQzAgGQBKO-TwTpeNPCg/zh-cn_image_0000002793023372.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=F63F827B5E08D0C1FB9EFA12809B06D02AA92353EBBF95E5C4E7F03E9EE07C96)

* Installation Options
  + DebugLine Support：勾选Enable DebugLine表示在构建产物中系统组件增加debugline属性，用于开启[ArkUI Inspector源码跳转](ide-arkui-inspector.md#section1226015494335)功能。
  + Install Flags：输入bm install命令相关的选项，请参见[bm install 参数](bm-tool.md#安装命令install)。如可以设置“-w 360”，表示将超时等待时间设置为360秒。
* Launch Options
  + Launch：指定在安装应用后启动的Ability。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/0PVQ6SreQcalXxVR1P601g/zh-cn_image_0000002821823319.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D49B470AECE84257E633D58D5A1E79E7E69037FCBD571FA39E055503E5F79DA)
    - Nothing：只安装不启动任何Ability。
    - Default Ability：默认的EntryAbility。
      * Stage模型：module.json5文件中配置了“skills”属性的第一个ability；若无配置“skills”属性的ability，则取“mainElement”指定的ability（该ability需存在于“abilities”数组内）；若“mainElement”未指定，则取“abilities”数组内的第一个ability。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/OaLZ0u8KQ_y2jmX0apZkcg/zh-cn_image_0000002792863410.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=9866A160FB4B21E2FEF7477BBAAA42AB646FFD2E04CAF51F28FAC7F11D5588DF "单击放大")
      * FA模型：config.json文件中配置了“skills”属性的第一个ability；若无配置“skills”属性的ability，则取“mainAbility”指定的ability（该ability需存在于“abilities”数组内）；若“mainAbility”未指定，则取“abilities”数组内的第一个ability。
    - Specified Ability：工程中的UIAbility或ExtensionAbility。

      您可以在工程中添加UIAbility或ExtensionAbility，详细请查看[UIAbility开发指导](uiability.md)或[ExtensionAbility开发指导](extensionability-overview.md)。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/mqxt0cGlRjmsfdMYzQs9Aw/zh-cn_image_0000002821743317.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F8919D169604E37BF7089D85D2EED857F1D51CF6B1B923C4321C42A20499B76)
  + Launch Flags：输入aa start命令相关的选项，请参见[aa start 参数](aa-tool.md)。

### 配置环境变量

如果开发者需要配置和管理应用开发环境，以及控制应用程序的行为，可在**Environment Variables**下配置环境变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/mPazvwISRlujP6aN5Qj0QA/zh-cn_image_0000002793023376.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E64616CF1D1358CC37BAD6AE3737B629B05B05E6CC31FD1491A4E9367D574A2)

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/Djl6UPyLQQCTCFv6vDoUfw/zh-cn_image_0000002792863414.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5BFB33A0A354BF315D3222F4E7FBC32B6875BA51BD330B251838AA00C3EE97A)按钮，新增一行配置项。当前支持以下配置项：

* ASAN\_OPTIONS：在运行时配置ASan的行为，包括设置检测级别、输出格式、内存错误报告的详细程度等，具体可配置的value请参见[配置参数](../best-practices/bpta-stability-asan-detection.md#section1496994494018)。若开发者未配置log\_exe\_name、abort\_on\_error，DevEco Studio将自动填充。ASAN\_OPTIONS是应用级别的，只在entry和feature模块中配置生效，HAR/HSP模块配置不生效。

**说明** 

当配置Environment Variables后，“Keep Application Data”覆盖安装不生效。

环境变量配置完成后，需确保环境变量已勾选，勾选后点击**Apply**才可生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/frQ_IQINRH6GcJyAGnlYZw/zh-cn_image_0000002821743319.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ED472117BFC89030AC3DF4DBC8C3D9EE753C447A06DB8BA866290524363C7B2)

## 自动映射WebView调试链接

当应用中含有需要调试的WebView组件页面时，可以通过浏览器的DevTools工具进行页面调试，具体可参考[使用DevTools工具调试前端页面](web-debugging-with-devtools.md)。调试WebView组件需要执行转发端口等繁琐的命令行操作，因此可以在DevEco Studio中勾选**Auto WebView Debug**，该操作会在应用启动后两分钟内自动监听可调试的WebView进程并完成端口转发。

该功能从DevEco Studio 5.0.5 Release版本开始支持。

设置方法如下：

单击**Run** **>** **Edit Configurations**，在**General**中，勾选**Auto WebView Debug**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/qRHNrGgPTY2NaridC4qfLw/zh-cn_image_0000002821823309.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB0577DEF44DA33B0FE166A394FE044FEE49B9E7C425232BC505D64819D317AC)

开启后，当检测到设备上有可调试的WebView组件进程时，会在Run面板中打印转发成功的端口，通过浏览器的DevTools工具连接该端口即可进行WebView调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/Klykjtt_SASNE9XAyATR5A/zh-cn_image_0000002821743327.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C9767E7E10D36DE5A5495C7AAC47CD3AE537A462C5F231AD6F995B4285EA653)

## 多模块调试

### 安装多个模块

如果一个工程中同一个设备存在多个模块（如存在entry和feature模块），且存在模块间的调用时，在调试阶段需要同时安装多个模块的Hap包到设备中。此时，需要在**Deploy Multi Hap****/Hsp**中选择多个模块，启动调试时，DevEco Studio会将所有的模块都安装到设备上。

设置方法如下：

单击**Run > Edit Configurations**，在**Deploy Multi Hap****/Hsp**中，勾选**Deploy Multi Hap/Hsp Packages**，选择多个模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/bejZXKeWTEO0qUr6DckWtg/zh-cn_image_0000002792863398.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=84049193BFB629E3A0C390A2EC7D206B6E2A879AAB22F8E2641D008B3F7B4A34)

### 自动安装依赖

如果一个工程中entry/feature/HSP模块直接依赖其他HAR/HSP模块（如entry模块依赖HSP模块）及间接依赖其他模块（如entry模块依赖HAR模块，HAR又依赖HSP模块），在调试阶段需要同时安装模块包及其所有依赖模块的包到设备中，此时，可以设置**Auto Dependencies**，启动调试时会自动将所有依赖的模块都安装到设备上。

设置方法如下：

单击**Run > Edit Configurations**，在**General**中，勾选**Auto Dependencies。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/SSfQpcYYTNGywclS-tCYew/zh-cn_image_0000002821823329.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=554431B9B3FCEBC39BC9D499D51A07DC74EEE2947C1BC61B5B3DB7F251906C87)

在Before launch窗格中，您可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/U0DZAjzPQfGMTFI3CXswZg/zh-cn_image_0000002792863416.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=9049B6A6E1DC2E6507A678028E86A593A81606B5C1DDF28E8439CCFB630A48B5)添加应用启动前的任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/ZPxQQXaMR9GcIxFMYZTGiA/zh-cn_image_0000002793023380.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=599131DDFEEAAEE99C7ACF5631A4D85DA79449B288BF86A6DB657BCFAB1413C2)

也可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/THfS4SQbQm6cr_XS9b8XoQ/zh-cn_image_0000002793023382.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DFF9357171B6BAD5E9525F53F14D8CA146543930BF06283A66D752937B84F93)移除任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/PuyjGU8kSkC4dyfJP-m0Ug/zh-cn_image_0000002793023368.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7A3EC7BB05CBB71C7D74CB4826C3C50855CA102A1804D84103DE61AB6DB4B24)

在勾选**Auto Dependencies**后，可以同时勾选**Deploy Multi Hap/Hsp Packages**，从而达到推送所有包的效果。

## 多设备运行

从DevEco Studio 6.0.2 Beta1版本开始，支持同时在多个设备上运行应用，包括真机和已启动的模拟器。

1. 在设备选择框中，点击**Select Multiple Devices**，弹出多设备选择框。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/npqci8h_RFq26fYT1Llxpw/zh-cn_image_0000002792863402.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=28B1A273D3C87859D3148075F388C6EE62368FBC4794EA59765912A4FBEE7CD4)
2. 选择需要推包运行的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/gzvsY5h4TtCJA5CbrmCjVA/zh-cn_image_0000002793023384.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E0A92D2B1AC98A39D92BBA4BC4FD64D2DB11CA85415926B3801623F33E865FF)
3. 设备栏会出现Multiple Devices(N)，表示选中N个设备，点击运行按钮即可同时在选中设备上运行应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/nYEzXZIsSOq9Tcq7ZfFIJQ/zh-cn_image_0000002821823327.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=786977422AFC6E431A5EC26054C3C547CC7D27CE1E813F30E1704FB5BCA05F24)
