---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-debugfunc
title: 调试函数
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 开发云侧工程 > 开发云函数 > 调试函数
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:36+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:fef0944a80ef0a3d064181d87f0ed70b449b4990800e3318a0443a6da298c717
---

函数开发完成后，您可以对函数进行调试，以验证函数代码运行是否正常。

目前DevEco Studio函数调试支持本地调用和远程调用，请根据实际场景选择使用：

* [通过本地调用方式调试函数](agc-harmonyos-clouddev-debugfunc.md#section248615546567)：在DevEco Studio调试本地开发好的函数。支持单个调试和批量调试，并支持Run和Debug两种模式，调试功能丰富，常在函数开发过程或问题定位过程中使用。
* [通过远程调用方式调试函数](agc-harmonyos-clouddev-debugfunc.md#section123191549587)：先将函数部署至HarmonyOS 开发者中心，然后直接在DevEco Studio调用云端函数。此方式主要用于测试函数在云端的运行情况、或补充测试因各种因素限制未能在本地调用方式中发现的问题。

## 前提条件

* 请确保您已登录。
* 如果您的工程有代码逻辑涉及云函数调用云数据库，您需在调试前先[将整个云工程部署到HarmonyOS 开发者中心](agc-harmonyos-clouddev-deploy.md)，否则云端将没有相关数据及环境变量。

## 通过本地调用方式调试函数

您可在DevEco Studio调试本地开发好的函数，支持单个调试和批量调试，并支持Run和Debug两种模式。

* 单个调试和批量调试流程相同，区别仅在于：单个调试是一次只为一个函数启动本地调试，之后只能调用该函数；批量调试是一次为“cloudfunctions”目录下所有函数启动本地调试、然后逐个调用各个函数。
* Run模式和Debug模式的区别在于：Debug模式支持使用断点来追踪函数的运行情况，Run模式则不支持。

下文以Debug模式下调试单个函数“my-cloud-function”为例，介绍如何在DevEco Studio调试本地函数。

1. 右击“my-cloud-function”函数目录，选择“Debug 'my-cloud-function'”。

   **说明** 

   * 直接从当前路径下Debug，使用的是默认的Debug配置，您也可[自定义Debug配置](agc-harmonyos-clouddev-debugfunc.md#section65830284215)。自定义Debug配置后再从此路径下Debug，将优先采用自定义Debug配置。
   * 如需批量调试多个函数，右击“cloudfunctions”目录，选择“Debug Cloud Functions”，即可启动该目录下所有函数。如“cloudfunctions”目录下同时存在云函数和云对象，将会启动所有的云函数和云对象。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/9ApJVHkyTcqjybleN7nMIw/zh-cn_image_0000002214858717.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B4B4038F75B8A97D6BBBA94FDD5BFD29053AE2311F27C9105956B64AEC07E7A)
2. 在下方通知栏“cloudfunctions”窗口，查看调试日志。如果出现“Cloud Functions loaded successfully”，表示函数成功加载到本地运行的HTTP Server中，并生成对应的Function URI。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/bpl5B-RGSna576KQTgcq1g/zh-cn_image_0000002214704369.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF437EFCE1426D254132110B585B60E4F2B7D379772354AAD3F9543974E5EBC7)
3. 如需设置断点调试，在函数代码中选定要设置断点的有效代码行，在行号（如下图行15）后单击鼠标左键设置断点（如下图的红点）。

   设置断点后，调试能够在断点处中断，并高亮显示该行。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/oltMx_6nT5axaV5jcnskSg/zh-cn_image_0000002533684069.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CBFD297EC49625306F67DE588BF4AC48F9413983C56A2294199AA500DBD2DF7)
4. 在菜单栏选择“View > Tool Windows > Cloud Functions Requestor”，使用事件模拟器（Cloud Functions Requestor）触发函数调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/iE5eAKj1Szy74tgyTidNRA/zh-cn_image_0000002179338456.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC7907B1DC7CDBE7E7776782B70325BC87CE4C6C02D1F5BAB4FA517AF7790437)
5. 在弹出的“Cloud Functions Requestor”面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云函数，此处以函数“my-cloud-function”为例。
   * Environment：选择函数调用环境。此处选择“Local”，表示本地调用。
   * Event：输入事件参数，内容为JSON格式请求体数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/CdCIYGPlQAGK_vsAdy7i0g/zh-cn_image_0000002179338412.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE3A84EA6E8B89DD3C65E4F4909B12B1E5BC00EE32DDA7D2C9A9B092657592F7)
6. （可选）点击“Save”，可保存当前触发事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/_XaQjszkTSmS21DZE6gN6A/zh-cn_image_0000002179498072.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=16BE89C1C367B25CE1F7D9CDC6ED8FA5076ED65FCA7A1314746B03D4F18E8B6A)

   点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/nOY39T4HQmSurQ9xkIbxiw/zh-cn_image_0000002179498132.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=873D6651D3F3D27B3A21F0C2C148D9D7BA54DFCBA77651BA3172F99B8CAB5A77)可展开保存的触发事件，后续可直接点击“Load”加载事件。对于不需要保存的触发事件，也可以点击“Delete”删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/dJd6gtxmRMqZhohSL0PE4A/zh-cn_image_0000002278063192.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=D121D71E277146C5E00A0ABA5AD1BC91DDBC87EC36C9BDD6C113FC054D16E37C)
7. 点击“Trigger”， 将会触发执行用户函数代码。执行结果将展示在“Result”框内，“cloudfunctions”窗口同时打印调试日志。

   **说明** 

   “Result”框右侧的“Logs”面板仅用于在[通过远程调用方式调试函数](agc-harmonyos-clouddev-debugfunc.md#section123191549587)时查看日志。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/V3xYJ-_ZR1SW5jyfKu4G3A/zh-cn_image_0000002503613920.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=28FB2FE1E52DE8B911AD330EAE622DFB9FB9542CB8E10DAA01823519EA3CD955)
8. （可选）如[配置了环境变量](agc-harmonyos-clouddev-debugfunc.md#li15793566149)，可将变量信息传入到函数执行环境中，用于函数运行时读取。

   ```screen
   logger.info(context.env.name);//name为环境变量名称
   ```

   如下图，函数“my-cloud-function”配置了环境变量“env1”，可成功访问环境变量“env1”的值“value1”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/DYkl_xUjRPCKH70AQeCQqg/zh-cn_image_0000002503615754.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=22CEF4CAC5BF37ACCED3B4534A99638DCEB24CADB74B94F72B7AE29C8304B662)
9. 点击菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/VpbV3yVLSs-MupJQrJtpHA/zh-cn_image_0000002179338396.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F6FF582209F673829E2D05EBC236606A93C69C26F27F9E402DE50C2D69F8D9D)，可停止调试。
10. 根据调试结果修改函数代码后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/5H5NrBLZSE2T5oKvjbYSSw/zh-cn_image_0000002179338420.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=69ABF928AE327796E18A1D5EC937325D3EAF8E9DF0BBAD04E3780F0DC33A383D)重新以Debug模式启动调试，直至没有问题。
11. 参考步骤5~10，完成其他函数的调试。

## 通过远程调用方式调试函数

您还可以将函数部署至HarmonyOS 开发者中心，然后在DevEco Studio调用云端函数，以测试函数在云端的运行情况、或补充测试因各种因素限制未能在本地调试中发现的问题。

1. 参考[部署函数](agc-harmonyos-clouddev-deployfunc.md)将需要调试的函数部署至HarmonyOS 开发者中心。
2. （可选）如函数代码涉及访问环境变量，需在HarmonyOS 开发者中心函数列表中点击函数名称，为函数配置环境变量的值，供函数在运行时读取和使用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/OwmZvlxeQ0aLwh88RN6cYA/zh-cn_image_0000002214858729.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=576100448D5F2B9B9C62EB016A5AABD47385C60C566DDF076E6C7E18427407A1)
3. 在菜单栏选择“View > Tool Windows > Cloud Functions Requestor”，使用事件模拟器（Cloud Functions Requestor）触发函数调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/7PjKCMCIRZKnPpg9v3PEhg/zh-cn_image_0000002179498140.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0CA861FE4C8134C1990A859F2739539A05DAB966281A87D65A58ECE832C5EEC)
4. 在弹出的“Cloud Functions Requestor”面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云函数，此处依然以函数“my-cloud-function”为例。
   * Environment：选择函数调用环境。此处选择“Remote”，表示远程调用。
   * Event：输入事件参数，内容为JSON格式请求体数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/9gC-8Q_eTwGwOGwj0_5HSQ/zh-cn_image_0000002179338388.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=C80B32FEAD13C7C137F6FC9973D2EF89A82608DC2D230EE1D271EAB50F38DB26)
5. 点击“Trigger”， 将会触发执行用户函数代码，执行结果将展示在“Result”框内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/ypI7g3yJSYmFmTW5FI7h1A/zh-cn_image_0000002214704345.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BC59F1CFE649EEF8410604DB6A9C0EDE2E8F780B18DBB8745206555BFB73D7F)
6. 点击“Logs”页签，可查看打印的日志定位问题。修改函数代码、重新部署函数后再次执行远程调用，直至没有问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/aeptR3UCRBiL2Jc7hGR9mw/zh-cn_image_0000002535303613.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=78EA74EF0C1764E18909C42D22674DC6B9A70ADBD91247B89C7BF8DA4828C6B0)
7. 参考步骤1~5，完成其他函数的调试。

## （可选）自定义Run/Debug配置

直接启动函数调试采用的是默认的Run/Debug配置。如有特殊需求，您也可使用自定义Run/Debug配置项来进行调试。

1. 在菜单栏选择“Run > Edit Configurations”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/M8q9HsKsROeAE-gUIYQDAQ/zh-cn_image_0000002179498096.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD212DA3F1A04D950291D1D5690EFA7E461D335CDE4D93E3CDFAA93B54859DA8)
2. 在“Run/Debug Configurations”窗口，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/P9lnqaU3S8GxSnkqgZb5EA/zh-cn_image_0000002214858773.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=D450667657192BC512B864E5818B0E55252BF08B043AE14256338D8E5496E0C6)，选择“Cloud Functions”，新增一个Run/Debug配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/DcFaT3JTQZCC3M71rIPP-g/zh-cn_image_0000002214704341.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BF70418706CBA16F16043F9B74CA41E8A62D9613703C14791709302DB9D8EE9)
3. 自定义Run/Debug配置，完成后点击“Run”或“Debug”即可立即按当前自定义配置启动本地调试。

   如当前暂不使用自定义配置，可点击“OK”保存配置。后续有需要时再选择自定义配置，分别点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/ktGgvhzOTqSPLHsQ-urGMw/zh-cn_image_0000002179338416.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DCAC17F0452AE27CB2ABDEB96A11412F01CDBBEB1DC7007CDEAF444170A455B)或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/1sS7yx6HTTeBlXXRqaf9Yw/zh-cn_image_0000002214704373.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=12F05EC4EC504DCD3E77F327DC37A5C477AA5470400F5DA572ED2675184DF2E1)进行Run或Debug。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/OWeNHbaWTPKuXGvB1Y-pGw/zh-cn_image_0000002214704377.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=09778FC79942503A3D96DAF1B3929AABEE5CC8C62DC8DE7C2FEF9C0867F06E5F)
   * Name：Run/Debug配置的名称，如“functions-custom1”。
   * Server IP Address：HTTP服务端监听IP地址，默认为localhost，支持切换为您的局域网IP地址。
   * Server Port：HTTP服务端监听端口。默认为“18090”，自定义端口号建议大于1024。勾选“Auto increment”表示如当前端口被占用则端口号自动加“1”。
   * Environment variables：函数运行的环境变量，为key-value形式。

     点击“Edit environment variables”按钮，在“Environment Variables”弹窗中点击“+”添加一个环境变量，然后点击“OK”。添加成功后，您便可以将变量配置信息传入到函数执行环境中，用于函数运行时读取。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/Hwsc4v1XTJyY79tKkIyiUA/zh-cn_image_0000002179338424.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=186757962D3EAB0CED49D4760D8F0FF1A5B6C1E9C2F0C6DF320FFF191F0B64AA)
