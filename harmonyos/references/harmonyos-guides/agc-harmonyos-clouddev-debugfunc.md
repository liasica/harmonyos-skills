---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-debugfunc
title: 调试函数
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 开发云侧工程 > 开发云函数 > 调试函数
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:37+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:213e820cb69f2e89d9b147551f7bdff1a9a49890cba1ed7b74654562d0772bf5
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/lQv6fUE_Tz2pTGKsxIAJkA/zh-cn_image_0000002214858717.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5B314D5F08D6616C85FCA5933DF967696AF38F775A6EBFA330B3FF54308D317)
2. 在下方通知栏“cloudfunctions”窗口，查看调试日志。如果出现“Cloud Functions loaded successfully”，表示函数成功加载到本地运行的HTTP Server中，并生成对应的Function URI。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/yVtm9XB8R86kUStGhfDxpA/zh-cn_image_0000002214704369.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1125B0865D040603FAF83EB88EF1DC75489C84134B13B2808A2F763911D7F0F)
3. 如需设置断点调试，在函数代码中选定要设置断点的有效代码行，在行号（如下图行15）后单击鼠标左键设置断点（如下图的红点）。

   设置断点后，调试能够在断点处中断，并高亮显示该行。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/sB2KIu2kTQ2WgobdxUj_Ig/zh-cn_image_0000002533684069.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=98F3D2C8B5F99EA6505905AE6E5EEB20CCF9CA3A8BE402D1A296BF00983D2959)
4. 在菜单栏选择“View > Tool Windows > Cloud Functions Requestor”，使用事件模拟器（Cloud Functions Requestor）触发函数调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/H3og3mEXToi4LpOBDaXvDg/zh-cn_image_0000002179338456.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=11313036A79559052509B648AC34C3CC909B03C79C8D2BAEB2A5A32833B9C3A2)
5. 在弹出的“Cloud Functions Requestor”面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云函数，此处以函数“my-cloud-function”为例。
   * Environment：选择函数调用环境。此处选择“Local”，表示本地调用。
   * Event：输入事件参数，内容为JSON格式请求体数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/I_obt1GzT62-yQSCqVW23w/zh-cn_image_0000002179338412.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=73CD7436B0DBD253FCB16927DD7CF345E6CDD3DCCA1D4EE5DF860172598F8174)
6. （可选）点击“Save”，可保存当前触发事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/tPC3fppvShyljU2EXjNxhw/zh-cn_image_0000002179498072.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=90295C3E33B7B6C1C998A78DC8716A10D2F2B92C5785892C4BC97242230B6210)

   点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/cjbjcspWSXOJBMbsevhUCg/zh-cn_image_0000002179498132.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=71CB4ADBF5B71E503805F508C84090CE46164F217533CD09AA48BCC9D30FE572)可展开保存的触发事件，后续可直接点击“Load”加载事件。对于不需要保存的触发事件，也可以点击“Delete”删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/sClEgh3dRKOK9RKuKKYecg/zh-cn_image_0000002278063192.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ED30495ED09F5DFE4A89057CD30E2EF7423BDB1BC2C6E37C210CE29739A16A4)
7. 点击“Trigger”， 将会触发执行用户函数代码。执行结果将展示在“Result”框内，“cloudfunctions”窗口同时打印调试日志。

   **说明** 

   “Result”框右侧的“Logs”面板仅用于在[通过远程调用方式调试函数](agc-harmonyos-clouddev-debugfunc.md#section123191549587)时查看日志。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/DKQ6lPwjRBKehyw-CBPMBQ/zh-cn_image_0000002503613920.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0563EA81D1DDFC8141E17FEB9E3377EFB31BC6C133818A563B90B91B30804A8)
8. （可选）如[配置了环境变量](agc-harmonyos-clouddev-debugfunc.md#li15793566149)，可将变量信息传入到函数执行环境中，用于函数运行时读取。

   ```screen
   logger.info(context.env.name);//name为环境变量名称
   ```

   如下图，函数“my-cloud-function”配置了环境变量“env1”，可成功访问环境变量“env1”的值“value1”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/uuDbuUCTRdyZwM9L2iUXIg/zh-cn_image_0000002503615754.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DE04D452FBF6261010D6329157B68D96ED06E52D51D6FADDB90EEBF08915F01)
9. 点击菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/2Tp-1cj-SsiBw9GWdeFGmw/zh-cn_image_0000002179338396.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D336BA2A30CC5C26702A13EF74935C68679E178D1E0106BB7ED7BEA9341E3CD)，可停止调试。
10. 根据调试结果修改函数代码后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/z60StRJlQFmjtHI7-MpZhw/zh-cn_image_0000002179338420.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=62B352E08C1FA3B91D59B00CF6FFD09034407FBF05B91136780C804C967846E1)重新以Debug模式启动调试，直至没有问题。
11. 参考步骤5~10，完成其他函数的调试。

## 通过远程调用方式调试函数

您还可以将函数部署至HarmonyOS 开发者中心，然后在DevEco Studio调用云端函数，以测试函数在云端的运行情况、或补充测试因各种因素限制未能在本地调试中发现的问题。

1. 参考[部署函数](agc-harmonyos-clouddev-deployfunc.md)将需要调试的函数部署至HarmonyOS 开发者中心。
2. （可选）如函数代码涉及访问环境变量，需在HarmonyOS 开发者中心函数列表中点击函数名称，为函数配置环境变量的值，供函数在运行时读取和使用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/CZoVu2DjTK678EI4QwUT8w/zh-cn_image_0000002214858729.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BC9D21284096666504A683337FA81B4AFD1383CF2D74020111BB505DF48A892)
3. 在菜单栏选择“View > Tool Windows > Cloud Functions Requestor”，使用事件模拟器（Cloud Functions Requestor）触发函数调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/nxjMtYoTT2WzIW0f-a9yNw/zh-cn_image_0000002179498140.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=87D1C928C054CD88EDE3262E42D58EB065116D3D2835FBC57A4546673D03FBB8)
4. 在弹出的“Cloud Functions Requestor”面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云函数，此处依然以函数“my-cloud-function”为例。
   * Environment：选择函数调用环境。此处选择“Remote”，表示远程调用。
   * Event：输入事件参数，内容为JSON格式请求体数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/thiU79fCQF6ZrMl1zBh0LQ/zh-cn_image_0000002179338388.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA395856BD219435431A1F31B043E931F74B0654E811C41C00C5B2DB36287218)
5. 点击“Trigger”， 将会触发执行用户函数代码，执行结果将展示在“Result”框内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/0Cz8qpVtTlOi5ZWFcxJ_Fw/zh-cn_image_0000002214704345.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B9BBE610471EC5ADC120B7CEC9ECB19CA916B71C28BF20CDAB859141F9B8243)
6. 点击“Logs”页签，可查看打印的日志定位问题。修改函数代码、重新部署函数后再次执行远程调用，直至没有问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/jAZiGZC_SOu5twkv_TrfSQ/zh-cn_image_0000002535303613.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=E03BB9FB8B2FA7EB3FDC2C7CBEA26710A444848814CBBC3E1417FF1B311B4D5C)
7. 参考步骤1~5，完成其他函数的调试。

## （可选）自定义Run/Debug配置

直接启动函数调试采用的是默认的Run/Debug配置。如有特殊需求，您也可使用自定义Run/Debug配置项来进行调试。

1. 在菜单栏选择“Run > Edit Configurations”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/wl2lfzVdR_2BFvBUXi8QXw/zh-cn_image_0000002179498096.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC5DEE8713AC40DBE60A10615FAB86E98B66455F4CE3697A6E438C9900C4E5BA)
2. 在“Run/Debug Configurations”窗口，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/Xlpc3hlMRtKmebgTSFEKWQ/zh-cn_image_0000002214858773.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5250368C2528FACF263B4911673422AB6CF398678508F374555BDB168B69861)，选择“Cloud Functions”，新增一个Run/Debug配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/_Hhgq2ZYQpi6fuEeYzHN9g/zh-cn_image_0000002214704341.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=A91B88A56340CBFD440D19A4CBD90BEA32EC22BAB620316623AC168E4717D261)
3. 自定义Run/Debug配置，完成后点击“Run”或“Debug”即可立即按当前自定义配置启动本地调试。

   如当前暂不使用自定义配置，可点击“OK”保存配置。后续有需要时再选择自定义配置，分别点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/xCu56c6MSiOXgFDjc2UtzQ/zh-cn_image_0000002179338416.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=F684D446B0E3A6AB459D6463A7D6A0D0A82A524D6A593142F920436293CFFF18)或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/yKi4tzeGSfaZpGl7_0RUmQ/zh-cn_image_0000002214704373.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=23268D214529D793F8D782232A17EC72E3631ADB06F143A1A4308CC5A0ECE6DA)进行Run或Debug。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/y03MVxh4RCK0ITILtZpj8w/zh-cn_image_0000002214704377.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=78D5A0F4E78A4B98741A8AA90FED0D5E02B7C46573D7940716817D7DEF916215)
   * Name：Run/Debug配置的名称，如“functions-custom1”。
   * Server IP Address：HTTP服务端监听IP地址，默认为localhost，支持切换为您的局域网IP地址。
   * Server Port：HTTP服务端监听端口。默认为“18090”，自定义端口号建议大于1024。勾选“Auto increment”表示如当前端口被占用则端口号自动加“1”。
   * Environment variables：函数运行的环境变量，为key-value形式。

     点击“Edit environment variables”按钮，在“Environment Variables”弹窗中点击“+”添加一个环境变量，然后点击“OK”。添加成功后，您便可以将变量配置信息传入到函数执行环境中，用于函数运行时读取。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/AcHiaOqsQluBS0E94Lhu_w/zh-cn_image_0000002179338424.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0C0660A0852DDD30DBECBCF4985ABD9F1438AD36C3EA2B862EA75BA2E79F88B)
