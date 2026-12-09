---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-debugfunc
title: 调试函数
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 开发云侧工程 > 开发云函数 > 调试函数
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:09+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:ccd2b5619619ad00386cd8980a007201dbc618d25589d3718029213896290b25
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/qQS2_kaARC2Xjy-shkIoPw/zh-cn_image_0000002214858717.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=75BBA2C34F3F3B7088108F6DC0D4FFC70AE29615E85A7C9282649ACE7F95C2A5)
2. 在下方通知栏“cloudfunctions”窗口，查看调试日志。如果出现“Cloud Functions loaded successfully”，表示函数成功加载到本地运行的HTTP Server中，并生成对应的Function URI。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/ezKrZODFTZq5cAgUQ0OU3w/zh-cn_image_0000002214704369.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC2391F0597B1C6491433119730A965E32C854999EAC574066669329BF738C27)
3. 如需设置断点调试，在函数代码中选定要设置断点的有效代码行，在行号（如下图行15）后单击鼠标左键设置断点（如下图的红点）。

   设置断点后，调试能够在断点处中断，并高亮显示该行。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/M627tGZXRiOd6UIMwCeJpg/zh-cn_image_0000002533684069.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=792DCFBECBE3E5622AA496802E943F435BD24227D11301D32F79D8ED921EE73A)
4. 在菜单栏选择“View > Tool Windows > Cloud Functions Requestor”，使用事件模拟器（Cloud Functions Requestor）触发函数调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/ycWOLbFiQ7WdeRiwLsl6mA/zh-cn_image_0000002179338456.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=63BAC8B1B91335D29CB78ED25E134FFB921DBC5403FCBED71F2BBC0E80D01C1D)
5. 在弹出的“Cloud Functions Requestor”面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云函数，此处以函数“my-cloud-function”为例。
   * Environment：选择函数调用环境。此处选择“Local”，表示本地调用。
   * Event：输入事件参数，内容为JSON格式请求体数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/erMjJp8vRUiYCTs9gaiwlA/zh-cn_image_0000002179338412.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=C09B0D11BE19AF1B291C9E9D976D4C179017FA32A68180BAFCA85313D4532753)
6. （可选）点击“Save”，可保存当前触发事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/vGxTavjaSo6NFUEljvCyOQ/zh-cn_image_0000002179498072.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AA874828273E5708E66E593BAA28BC9888CEF126CA4CF36338AB8008B968995)

   点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/ojlTQETjSCWtPJsER2F9SA/zh-cn_image_0000002179498132.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=1080EA904FA01FEFF47CECE89BCEFC07C37F342FC2462F4C918F377CE6465C3A)可展开保存的触发事件，后续可直接点击“Load”加载事件。对于不需要保存的触发事件，也可以点击“Delete”删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/YKM2qb7DQDm6bsMWaS4i1Q/zh-cn_image_0000002278063192.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=C45724E5636F3656396E765F48DC10A846CE0E3918484230A3130DDD8DBC0CC1)
7. 点击“Trigger”， 将会触发执行用户函数代码。执行结果将展示在“Result”框内，“cloudfunctions”窗口同时打印调试日志。

   **说明** 

   “Result”框右侧的“Logs”面板仅用于在[通过远程调用方式调试函数](agc-harmonyos-clouddev-debugfunc.md#section123191549587)时查看日志。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/NX7eHRpqRUyawEDIDhUTRw/zh-cn_image_0000002503613920.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=B50951FC26368F8EB54BBDA0AA285F52656F9511F03729A8D5DC0EE22C53DFB7)
8. （可选）如[配置了环境变量](agc-harmonyos-clouddev-debugfunc.md#li15793566149)，可将变量信息传入到函数执行环境中，用于函数运行时读取。

   ```screen
   logger.info(context.env.name);//name为环境变量名称
   ```

   如下图，函数“my-cloud-function”配置了环境变量“env1”，可成功访问环境变量“env1”的值“value1”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/JR1kMzLKQwuLWnEIekxMxg/zh-cn_image_0000002503615754.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E3BB080114176A73E173E7FDDAA066BAD71FF015126055447FB9AA7B7D74288)
9. 点击菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/70H21ES9TbO6LVy397rd0A/zh-cn_image_0000002179338396.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F8603A6528FC9444C9926C127AF8BA60367AA53B690965E0706E36B4A3118F5)，可停止调试。
10. 根据调试结果修改函数代码后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/KrEYPgkZT_qlp6RB6MD8IA/zh-cn_image_0000002179338420.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=491766040ED0F348A45A47DC4C8E851785D5B6290F84708F762F57E8E8E1510F)重新以Debug模式启动调试，直至没有问题。
11. 参考步骤5~10，完成其他函数的调试。

## 通过远程调用方式调试函数

您还可以将函数部署至HarmonyOS 开发者中心，然后在DevEco Studio调用云端函数，以测试函数在云端的运行情况、或补充测试因各种因素限制未能在本地调试中发现的问题。

1. 参考[部署函数](agc-harmonyos-clouddev-deployfunc.md)将需要调试的函数部署至HarmonyOS 开发者中心。
2. （可选）如函数代码涉及访问环境变量，需在HarmonyOS 开发者中心函数列表中点击函数名称，为函数配置环境变量的值，供函数在运行时读取和使用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/PG_zZ5wOSjuYyzjx4LCDVA/zh-cn_image_0000002214858729.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=498C27CC1C3B70F4656EF2EED81694ECD4A767C2E52A0AAB9283B19696B73F34)
3. 在菜单栏选择“View > Tool Windows > Cloud Functions Requestor”，使用事件模拟器（Cloud Functions Requestor）触发函数调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/5VPlmeJiSuy_IExoq93gww/zh-cn_image_0000002179498140.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AB1C7D25715FC9048B685480713118C92FFEFA4B2FCB2EB67F0978E77D3577F)
4. 在弹出的“Cloud Functions Requestor”面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云函数，此处依然以函数“my-cloud-function”为例。
   * Environment：选择函数调用环境。此处选择“Remote”，表示远程调用。
   * Event：输入事件参数，内容为JSON格式请求体数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/Skz7j9pBSTi8YPCi7Vu8Ow/zh-cn_image_0000002179338388.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=44D4BBBCFA99099DA0991FF62898766E30752C811F48C88FCDA6BCE5279EE67C)
5. 点击“Trigger”， 将会触发执行用户函数代码，执行结果将展示在“Result”框内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/z1nPoyBCQxiPUtSzXqu6SA/zh-cn_image_0000002214704345.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D8B1A942957E681D9A5F41EA76515D47DAB3186758E4BD3050D2BBDE5E527FC)
6. 点击“Logs”页签，可查看打印的日志定位问题。修改函数代码、重新部署函数后再次执行远程调用，直至没有问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/MCsYixe7QKKejZEv47p9BA/zh-cn_image_0000002535303613.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF106693EA7E16C8FAE7FA02942CBD8BA8D5EAABE684E7E4EF3A42ECAE6917CA)
7. 参考步骤1~5，完成其他函数的调试。

## （可选）自定义Run/Debug配置

直接启动函数调试采用的是默认的Run/Debug配置。如有特殊需求，您也可使用自定义Run/Debug配置项来进行调试。

1. 在菜单栏选择“Run > Edit Configurations”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/6x7-KlOxS3-4J_jVpmJpqg/zh-cn_image_0000002179498096.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAA8A07F443E27AC9577E595B3DE23395693BCD1DA864C1C1037A137E5C76DCF)
2. 在“Run/Debug Configurations”窗口，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/hlpAxkoNQfWhuy798yknMg/zh-cn_image_0000002214858773.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9B489BE46CC5D30260ABB1ED4EBADCE7A2AAB578D1AC1626C1F5544543A891B)，选择“Cloud Functions”，新增一个Run/Debug配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/x2Axjz2oTgi-XFRoloiumg/zh-cn_image_0000002214704341.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=785F17EF7FCECA7184C6DAB1EE4B63F1BD6F008E222267E9C5D3CAD6A6E1BB8D)
3. 自定义Run/Debug配置，完成后点击“Run”或“Debug”即可立即按当前自定义配置启动本地调试。

   如当前暂不使用自定义配置，可点击“OK”保存配置。后续有需要时再选择自定义配置，分别点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/HPpsXJyoQa2K_pcJdpOeAQ/zh-cn_image_0000002179338416.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9C5EA31DFC48A5EEBB753D9E056283D69346F61A8727E579D5007054D1C1BBD)或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/f6gKGSiaQJa_q1-wYw4MTA/zh-cn_image_0000002214704373.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=264B73A4E018C6F077C62371DA5B7433666ADC04C2B1DE2FBC1A4C094BB30F77)进行Run或Debug。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/h1cujI4qQcW6iR3_wMNKtw/zh-cn_image_0000002214704377.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=70B543433A3210EA52774F0F854DD703EEE51FB1F5282DBAF75FC1DDA74DE0EB)
   * Name：Run/Debug配置的名称，如“functions-custom1”。
   * Server IP Address：HTTP服务端监听IP地址，默认为localhost，支持切换为您的局域网IP地址。
   * Server Port：HTTP服务端监听端口。默认为“18090”，自定义端口号建议大于1024。勾选“Auto increment”表示如当前端口被占用则端口号自动加“1”。
   * Environment variables：函数运行的环境变量，为key-value形式。

     点击“Edit environment variables”按钮，在“Environment Variables”弹窗中点击“+”添加一个环境变量，然后点击“OK”。添加成功后，您便可以将变量配置信息传入到函数执行环境中，用于函数运行时读取。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/ylIrNWcSSKiygQQmKiCJ0Q/zh-cn_image_0000002179338424.png?HW-CC-KV=V1&HW-CC-Date=20261209T043908Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7AC8CF00A9FB2FBE6D9F4E1861A91D71537D8ACB6EC0BC80C9A90CEF29A52D4)
