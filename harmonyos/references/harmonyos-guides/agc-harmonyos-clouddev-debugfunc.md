---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-debugfunc
title: 调试函数
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 开发云侧工程 > 开发云函数 > 调试函数
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:37+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:8cab2836da0a5dc54cdef6bd2fd97e474b4064888ab1b6e6406d24d260c1b183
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/YZprvy5BTz6CDVdNcQRpmQ/zh-cn_image_0000002214858717.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED97AA6301075068F0963F09EC78558C3CFB657A881776B8BDA7049FCCDB383C)
2. 在下方通知栏“cloudfunctions”窗口，查看调试日志。如果出现“Cloud Functions loaded successfully”，表示函数成功加载到本地运行的HTTP Server中，并生成对应的Function URI。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/51dais2zRXuj77IXCjfJZw/zh-cn_image_0000002214704369.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=72332FD21CFE88F6772D45158B7F431BEF28D2DD4EB6D0FB1053A8D233AB1D5C)
3. 如需设置断点调试，在函数代码中选定要设置断点的有效代码行，在行号（如下图行15）后单击鼠标左键设置断点（如下图的红点）。

   设置断点后，调试能够在断点处中断，并高亮显示该行。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/E6prXA9EQRmOOI_PSUTZGw/zh-cn_image_0000002533684069.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEBB228C27CED0116DEE07727E11C1E2E26A06781C1DF6512C156DC401005EC7)
4. 在菜单栏选择“View > Tool Windows > Cloud Functions Requestor”，使用事件模拟器（Cloud Functions Requestor）触发函数调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/39SUiMVER3i0cnSRaKzIMg/zh-cn_image_0000002179338456.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A204D8D04E62528150C67B632DF9453C70255F288834A82B0EAE5AFC6B2409A)
5. 在弹出的“Cloud Functions Requestor”面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云函数，此处以函数“my-cloud-function”为例。
   * Environment：选择函数调用环境。此处选择“Local”，表示本地调用。
   * Event：输入事件参数，内容为JSON格式请求体数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/cnknfdI2TNKD_I6hS40Chw/zh-cn_image_0000002179338412.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=8714E527093295796C5D385F95C5254EEE614FC46C6A74E60F18B7A16CFB9DA2)
6. （可选）点击“Save”，可保存当前触发事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/0wv-wytXTyyHLKsrw0Yyug/zh-cn_image_0000002179498072.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=B04FB1DD1F06C66195081BF61B268242FAB9474E6D1F3197C03CA58E5A0C9851)

   点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/PHRZcnzWT6iKjP2Jf1-C4A/zh-cn_image_0000002179498132.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD9481EAC65551EA3C26501ADE22B48DE4B61BF55CADCD899FCA4F223C5261F1)可展开保存的触发事件，后续可直接点击“Load”加载事件。对于不需要保存的触发事件，也可以点击“Delete”删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/4IIRUouqSAGvIC9DWNeJ1g/zh-cn_image_0000002278063192.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=31A6EF168BB7C45EC8B1A49C945A27E32BD3D4BAF3D738BB5679BCDB11A22BC5)
7. 点击“Trigger”， 将会触发执行用户函数代码。执行结果将展示在“Result”框内，“cloudfunctions”窗口同时打印调试日志。

   **说明** 

   “Result”框右侧的“Logs”面板仅用于在[通过远程调用方式调试函数](agc-harmonyos-clouddev-debugfunc.md#section123191549587)时查看日志。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/zED9islFTGyHzf1vQz1C_w/zh-cn_image_0000002503613920.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4E413F44DB83A6E1C2056413BAC306F580FA2AB332C82FAD62F9F4415D45A6C)
8. （可选）如[配置了环境变量](agc-harmonyos-clouddev-debugfunc.md#li15793566149)，可将变量信息传入到函数执行环境中，用于函数运行时读取。

   ```screen
   logger.info(context.env.name);//name为环境变量名称
   ```

   如下图，函数“my-cloud-function”配置了环境变量“env1”，可成功访问环境变量“env1”的值“value1”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/_9NctjTDQQe3O9HuWu0BTw/zh-cn_image_0000002503615754.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=112BA4F29062B26E6758D2CA3055EE0639BAD31C4AEEF95EF72113F491E5EF49)
9. 点击菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/VOIVrnhFT8aKKDeRGBx-Uw/zh-cn_image_0000002179338396.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=18B0CE1DB653D037F885E4FF168A9575AC05ADF92B1C106407C18245EA61BB7B)，可停止调试。
10. 根据调试结果修改函数代码后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/JqYXQDleSx6DBJkJ8LFvbw/zh-cn_image_0000002179338420.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFC7888CE94CEAB70F8DA6729501EF778C2CED84C845C64339263DEBCD1B8DA9)重新以Debug模式启动调试，直至没有问题。
11. 参考步骤5~10，完成其他函数的调试。

## 通过远程调用方式调试函数

您还可以将函数部署至HarmonyOS 开发者中心，然后在DevEco Studio调用云端函数，以测试函数在云端的运行情况、或补充测试因各种因素限制未能在本地调试中发现的问题。

1. 参考[部署函数](agc-harmonyos-clouddev-deployfunc.md)将需要调试的函数部署至HarmonyOS 开发者中心。
2. （可选）如函数代码涉及访问环境变量，需在HarmonyOS 开发者中心函数列表中点击函数名称，为函数配置环境变量的值，供函数在运行时读取和使用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/X70y23BqTX6Pa3Xvxi7VvQ/zh-cn_image_0000002214858729.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4BC447610B44CFAE67DA2031156F33617BB6AF8469E2C37B28A078921C9C850)
3. 在菜单栏选择“View > Tool Windows > Cloud Functions Requestor”，使用事件模拟器（Cloud Functions Requestor）触发函数调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/J2XjG7AbRtS_GxLyXNj71g/zh-cn_image_0000002179498140.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE66EB36CC10C1DE929BD4AC64468B0DB00ABF2BE8A57FB540D8906377071DFB)
4. 在弹出的“Cloud Functions Requestor”面板，配置触发事件参数。
   * Cloud Function：选择需要触发的云函数，此处依然以函数“my-cloud-function”为例。
   * Environment：选择函数调用环境。此处选择“Remote”，表示远程调用。
   * Event：输入事件参数，内容为JSON格式请求体数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/6xkI7nFeSgqrTr9rsLHFbQ/zh-cn_image_0000002179338388.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=F64CBD97FE9EEB6014F41AF2DDE6C68D459FF544BD44D5689D89A16C92FDEE1B)
5. 点击“Trigger”， 将会触发执行用户函数代码，执行结果将展示在“Result”框内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/i_E_DtekTNS--JoDFbagVw/zh-cn_image_0000002214704345.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E05644791DDF203DE76E3A3DA6A5D20DA140392EFC6318F62ED73F80A1F7656)
6. 点击“Logs”页签，可查看打印的日志定位问题。修改函数代码、重新部署函数后再次执行远程调用，直至没有问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/bUTYQrk_QAezWkUKfEJgqA/zh-cn_image_0000002535303613.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=220357D8FCCC1B57B810D9ECAA49F112A041CBC8E547C1FD2D84C4EFD97D4CF0)
7. 参考步骤1~5，完成其他函数的调试。

## （可选）自定义Run/Debug配置

直接启动函数调试采用的是默认的Run/Debug配置。如有特殊需求，您也可使用自定义Run/Debug配置项来进行调试。

1. 在菜单栏选择“Run > Edit Configurations”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/HBRAPVyhT4CJVW_hgsJmNA/zh-cn_image_0000002179498096.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=36062F4A10604894901133392F99B11A70AFD41D936B76FEA169D14EA14D8165)
2. 在“Run/Debug Configurations”窗口，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/oMPurXTyQAi3KYkJpCV6LA/zh-cn_image_0000002214858773.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=340851BADB1B143974A701993FFEF98B567E9B87D9360164BA09AF8D8BB2D80C)，选择“Cloud Functions”，新增一个Run/Debug配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/DTwVyCm0QzqbUtVIQ4jQog/zh-cn_image_0000002214704341.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=C15FF4AEB698CBDE0C6F7A2B6AB5F6C2A0790A99DB06B89731D5747D8D746C3A)
3. 自定义Run/Debug配置，完成后点击“Run”或“Debug”即可立即按当前自定义配置启动本地调试。

   如当前暂不使用自定义配置，可点击“OK”保存配置。后续有需要时再选择自定义配置，分别点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/OpKMjzVPSeOpXQoSHsXn9g/zh-cn_image_0000002179338416.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=58C5A7722C76E42D600BD9162E06AAC7B4EFD50707A7184ADB18412D6A6DBA78)或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/_XiC7QT3TMSRWj70MGHzrQ/zh-cn_image_0000002214704373.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=51641E2DF252E7C47C7E15AC6BF6FF4C458305E91974E224FFC3252A001167F4)进行Run或Debug。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/ODgHLWlNS2GTenmkOctFNQ/zh-cn_image_0000002214704377.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=4542EFBAF8750779629CE2D76D0BC2EFE165081404EAF74A89DD97A427F1D64A)
   * Name：Run/Debug配置的名称，如“functions-custom1”。
   * Server IP Address：HTTP服务端监听IP地址，默认为localhost，支持切换为您的局域网IP地址。
   * Server Port：HTTP服务端监听端口。默认为“18090”，自定义端口号建议大于1024。勾选“Auto increment”表示如当前端口被占用则端口号自动加“1”。
   * Environment variables：函数运行的环境变量，为key-value形式。

     点击“Edit environment variables”按钮，在“Environment Variables”弹窗中点击“+”添加一个环境变量，然后点击“OK”。添加成功后，您便可以将变量配置信息传入到函数执行环境中，用于函数运行时读取。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/JtlKIAldS8GPWt6TjzgVzw/zh-cn_image_0000002179338424.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B31D892B9A722C6922ED2FE27321C48A67492CC27CAF596B2C69441E89E9F63)
