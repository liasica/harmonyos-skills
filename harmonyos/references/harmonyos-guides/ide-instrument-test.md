---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-instrument-test
title: 仪器测试（Instrument Test）
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 测试框架 > 代码测试 > 仪器测试（Instrument Test）
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:34+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:fc775e4fec5d35a3cd4d6c323a894b7dfb958f4cdbfb2c6a0591dba4d85919f1
---

## 创建ArkTS测试用例

### 创建默认测试用例

1. 在工程目录下打开待测试模块（支持HAP、HAR、HSP模块）下的ets文件，将光标置于代码中任意位置，单击**右键 > Show Context Actions** **> Create Instrument Test**或快捷键**Alt+Enter** **（macOS为Option+Enter）> Create Instrument Test**创建测试类。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/VoxjgflCQUuoghNzeVqqtw/zh-cn_image_0000002792863508.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7B071373DDD4AF4533DDA22264C1A49444E324A590898FED546D6B2B5B8624E)
2. 在弹出的Create Instrument Test窗口，输入或选择如下参数。
   * **Testing library**：测试类型，默认为DECC-ArkTSUnit，JS语言默认为DECC-JSUnit。
   * **ArkTS name**：创建的测试文件名称，测试文件中包含了测试用例。测试文件名称要求在工程目录范围内具有唯一性，仅支持字母、数字、下划线（\_）和点（.）。
   * **Destination package**：测试文件存放的位置，建议存放在待测试模块的test目录下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/QXHx9Y-vR2CMIUnqYWy6mg/zh-cn_image_0000002792863482.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0A9B782EA08AC9023131171842C50C1E81DB9684F4A1B0A156C708EDC5A1988)
3. DevEco Studio在ohosTest/ets/test目录下自动生成对应的测试类。在测试类中，DevEco Studio会生成对应方法的用例模板，具体测试代码需要开发者根据业务逻辑进行开发，具体请参考[自动化测试框架使用指导](arkxtest-guidelines.md)。

   **说明** 

   * 您也可以手动在ohosTest > ets > test文件夹下创建测试文件，手动创建后，需要在List.test.ets文件中添加创建的用例类。手动创建的工程或历史工程，ohosTest > ets > test文件夹下所有文件的文件名必须以.test.ets结尾，否则将在运行时弹窗提示“Error: Test files must end with '.test.ets'.”请点击**Fix**按钮，DevEco Studio将自动对ohosTest > ets > test目录下的文件名进行修改。
   * 首次在HarmonyOS设备上运行UI测试框架需要使用命令“hdc -n shell param set persist.ace.testmode.enabled 1”使能UITest测试能力。

### 自定义Ability和Resources

从5.0.3.403版本开始，新创建的工程/模块的ohosTest目录下默认不创建testability、testrunner和resources目录，历史工程仍保留这些目录，如果新工程需要使用ability或resources能力，需要开发者自行创建。

**说明** 

如果需要使用ability能力，需要同时创建testrunner目录及OpenHarmonyTestRunner.ets文件。

**表1** **新旧版本ohosTest目录对比**

|  |  |
| --- | --- |
| **新版本** | **历史版本** |
|  |  |

1. 创建以下目录或文件，文件内容示例可在[运行Instrument Test测试用例](ide-instrument-test.md#section1574003717165)后，在对应模块的.test/{productName}/intermediates/src/ohosTest（DevEco Studio 6.1.0 Beta1及以上版本）或build/{productName}/intermediates/src/ohosTest（DevEco Studio 6.1.0 Beta1以下版本）下查看，其中productName是当前生效的product，可以通过点击DevEco Studio右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/trmb7o5fTq6QZtl9sPf4Ng/zh-cn_image_0000002793023412.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F61C53539244A7C631B6FD398A049262B1EA9B4F43D2F704B66717378800BC3)图标进行查看。
   * testability目录 > TestAbility.ets文件
   * testability目录 > pages目录 > Index.ets文件
   * testrunner目录 > OpenHarmonyTestRunner.ets文件
   * resources目录 > base目录 > element目录 > color.json文件
   * resources目录 > base目录 > element目录 > string.json文件
   * resources目录 > base目录 > profile目录 > test\_pages.json文件
2. 在module.json5文件中补充ability配置字段mainElement、pages、abilities，关于字段的具体说明请参考[module.json5配置文件](module-configuration-file.md)。

   ```json5
   {
     "module": {
       "name": "entry_test",
       "type": "feature",
       "description": "$string:module_test_desc",
       "mainElement": "TestAbility",                                   // 对应下方abilities中的ability name。
       "deviceTypes": [
         "phone",
         "tablet",
         "2in1"
       ],
       "deliveryWithInstall": true,
       "installationFree": false,
       "pages": "$profile:test_pages",                                 // 对应resources目录 > base目录 > profile目录 > test_pages.json文件。
       "abilities": [                                                  // 添加的ability的配置信息。
         {
           "name": "TestAbility",
           "srcEntry": "./ets/testability/TestAbility.ets",
           "description": "$string:TestAbility_desc",
           "icon": "$media:icon",    // 确保引用的资源都存在
           "label": "$string:TestAbility_label",
           "exported": true,
           "startWindowIcon": "$media:icon",
           "startWindowBackground": "$color:start_window_background"
         }
       ]
     }
   }
   ```

## 运行测试用例

### 运行模式

使用DevEco Studio运行测试用例前，需要将设备与电脑进行连接，将工程编译成带签名信息的HAP，再安装到真机设备或模拟器上运行，具体请参考[使用本地真机运行应用](ide-run-device.md)或[使用模拟器运行应用](ide-run-emulator.md)。

可以采用运行工程目录（test）、测试文件（如Ability.test.ets）、测试套件（describe）、测试方法（it）的方式来运行测试用例：

* 在工程目录中，单击**右键 > Run '测试文件名称'**，执行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/W4lwPRMUSjWoGNwMRdr5tw/zh-cn_image_0000002792863478.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E2040CB91CB061BC6897EAE461E59D8ADCF0E5D19D2B0D7862D0EFFE9142A98)
* 打开测试文件，单击测试套件左侧按钮。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/ObQRiBB_QUOvzx7J8c9JZw/zh-cn_image_0000002792863518.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=B32913771E577DE34DE171B5CD0C603C59690D331DAB540B15D6468A32D40306)
* 如果要根据自定义的配置执行Instrument Test，在[创建测试用例运行任务](ide-instrument-test.md#section65264166107)后，通过如下方式的其中之一，执行Instrument Test：
  + 在工具栏主菜单单击**Run > Run '测试名称'**。
  + 在DevEco Studio的右上角，选择测试任务，然后单击右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/oX652VQ1TXySsYG8oKG2sQ/zh-cn_image_0000002792863490.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5BA2E11F578B5FA87992CBABD83AF08814215B3B67B01EA0DD34B0ED86ACBD9)按钮，执行Instrument Test。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/-PVNV1mPTNSelJT6UnJYCA/zh-cn_image_0000002792863486.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA6549F1B1F7DEF9091F3428735E5803E3DC9AB06AAAE631918DE246354AD640)

执行完测试任务后，查看测试结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/ifeNUfjLT8uWot9_sBT6FA/zh-cn_image_0000002792863468.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC364EAE1836841E47172840CA97F5356B2D751403CAF2E4FB9761E5100231E5)

### 调试模式

调试模式相比运行模式增加了断点管理功能。在断点命中时，可以选择单步执行、步入步出、进入下个断点等方式进行调试，另外可以使用线程堆栈可视化、变量和表达式可视化功能，快速定位问题。

以文件级别为例，在添加断点之后，在工程目录中，选中文件，单击**右键 > Debug '测试文件名称'**，以调试模式执行测试任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/5OOusdUUQQKC6u7R7zjYUg/zh-cn_image_0000002793023432.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=F64BE4C4FA24070DD5BF9F86A6AF244F900786ACEB0CFF3FA03EC8602B05B2A8)

在断点命中时，下方将出现Debug窗口。开发者可在该窗口中进行断点管理与基础调试能力的可视化操作，在断点命中时可查看当前线程的变量和堆栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/lNQiMBtQRX-OzSCCjWv3IA/zh-cn_image_0000002792863514.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=A03C47BE24B5BDAB414514B421770F93B67108BCD94F721466E5A60DF3F7A6BC)

断点命中时，在代码编辑器窗口单击右键，在弹出的菜单中将出现调试模式特有功能，如计算表达式、添加变量监视等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/OU6VbEx2TL-03e3-MEv_gQ/zh-cn_image_0000002821743361.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE1A32CC7E93218E50EFC450A997E4CD1DE3DA9173369B08585D2600EE77F22D)

在跳出所有断点后，测试结束，与运行模式相同，在测试窗口查看测试结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/tApZNJFzRhGK8FSaYkD1xA/zh-cn_image_0000002821743355.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=65A415B4204CF73314691E931D524B60B3DA97FB1899A65D227CC9B514668693)

**说明** 

DevEco Studio支持设置调试代码类型，具体请参考[设置调试代码类型](ide-instrument-test.md#section0164586312)。

### 覆盖率统计模式

在Instrument Test运行的基础上支持代码覆盖率统计。

开发者可以自定义参与覆盖率测试的本地文件或远程源码har包，具体配置方法请参考[配置覆盖率过滤文件](ide-ui-test.md#section13756446154)。

可以采用运行工程目录（test）、测试文件（如Ability.test.ets）、测试套件（describe）、测试方法（it）的方式来启动代码覆盖率的统计。

以文件级别为例，有两种方式启动测试：

* 方式一：在工程目录中，选中文件，单击**右键 > Run '测试文件名称' with Coverage**，执行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/qZPrbtThRx-RJPS33ZtqNA/zh-cn_image_0000002793023442.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=60C94BC8423FE08A618189270C926A443B3BBA199B95D09CBC5434017EEC72B2)
* 方式二：在DevEco Studio的右上角，选择测试任务，然后单击右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/XUX-9AxbR_ezNlmVcfoaKg/zh-cn_image_0000002821743381.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA41D53E043DB43870B85BA5D9965175891403B1A8BF8D08F20D199910062F4B)按钮，执行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/xaS_wGJXTceHG7LOMe9YcQ/zh-cn_image_0000002793023466.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AC2401A1C8FB3E33B159854E0FA15B5F80AC1E96B78B9657C33BD09E74B00D8)

启动测试后，进行编译构建，底部将出现Cover窗口，构建结束后自动拉起Cover窗口，测试任务结束后，窗口中会打印测试报告的路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/PF5nKPlGQzqL-0PlLqQ_Sw/zh-cn_image_0000002793023484.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD12ACC21B70D06112507BEB8A1BF89586DCB302BB11246812DF0C2084305B96)

点击链接可打开报告，查看ArkTS代码覆盖率详情，关于覆盖率的计算方式请参考[查看覆盖率报告](ide-ui-test.md#section10394362109)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/I6yL8fWjSjGYydxhUALFsg/zh-cn_image_0000002821743429.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2A4EC8F507DA70EE64296A248FC3B4F6F5E37EC6C0380D03D0537D15D94888A)

在Cover窗口中，单击rerun按钮可以按照之前的设置，重新执行覆盖率用例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/ebKVlfj9R0eJixp8G6PxOg/zh-cn_image_0000002792863458.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=C893C3058DF6EB592B345D759D4090BA8B621503CAB82A707CD591E5756C002E)

## （可选）自定义测试用例运行任务

默认情况下，测试用例可直接运行，如果需要自定义测试用例运行任务，可通过如下方法进行设置。

1. 在工具栏主菜单单击**Run** > **Edit Configurations**进入Run/Debug Configurations界面。
2. 在**Run/Debug Configurations**界面，单击+按钮，在弹出的下拉菜单中，单击Instrument Test。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/HB8QZ9vsRSysLR6DPHdSMw/zh-cn_image_0000002821823425.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=C08776FE1888AF25CC590166728406ECB71948BEB43A86FD5DCE689AEDD177C7)
3. 根据实际情况，配置Instrument Test的运行参数。然后单击**OK**，完成配置。
   * 如果模块依赖共享包，请提前设置HAP安装方式，勾选“**Keep Application Data**”，则表示采用覆盖安装方式，保留应用/元服务缓存数据。
   * 如果工程中HAP/HSP模块直接依赖其他HSP模块（如entry模块依赖HSP模块）或间接依赖其他模块（如entry模块依赖HAR模块，HAR又依赖HSP模块），在测试阶段需要同时安装模块包及其所有依赖模块的包到设备中。此时，可以勾选“**Auto Dependencies**”，测试时会自动将所有依赖的模块都安装到设备上。该选项默认勾选。
   * 如果不涉及UI测试，勾选“**Only OhosTest Package**”，则只会推送OhosTest测试包到设备上，不会推送HAP/HSP包，可以缩短推包时间。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/VY_aAIbSTMiJyfFdSu-Kbg/zh-cn_image_0000002821743403.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4639DD9FE9D7387663D6C87C08340A436FF97FFC07345EE1664282030BF0386)

### 使用过滤条件筛选待运行的测试用例

1. 在用例编写时，通过配置it的第二个入参，为每个用例添加过滤参数。此参数用于为测试用例添加标注，不添加则参数默认为0表示未被标注。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/XFNMfXZMQ1eb-i-QNJwCrA/zh-cn_image_0000002821823411.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=08C047DC68D56CE50158211E0E26F03F19F643BE7900583EA6015E7DA14B6982)
2. 打开**Run/Debug Configurations**窗口，点击Test Args![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/5-pVCeDkSIe-vR7pECUnSg/zh-cn_image_0000002821743395.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=E24B59AFFFBC248E9F68233A6748D02EAC72D9FC220B2D36A9722110775F0268)，打开**Test Args**界面，添加测试参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/Kak-VpCNSQiEon8OLaWmrw/zh-cn_image_0000002821743407.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E12567663F45CDC57B868349337ACFBD97F9FB64A452964FBD7FBD418C4A79D)

   例如将测试参数配置为level=1, size=medium

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/LY_d-w4SSb-KXD87wEZHDw/zh-cn_image_0000002821823403.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=87E2E4198E8A2DF082E0717D15D9584E35DE58A5720809E82BD2D3A1700C9C72)

   **表2** 参数规则参考

   | Key | 含义说明 | Value取值范围 |
   | --- | --- | --- |
   | level | 用例级别 | "0","1","2","3","4", 例如：-s level 1 |
   | size | 用例粒度 | "small","medium","large", 例如：-s size small |
   | testType | 用例测试类型 | "function","performance","power","reliability","security","global","compatibility","user","standard","safety","resilience", 例如：-s testType function |
3. 完成以上配置后，在运行此项配置对应的测试任务时，只运行过滤后的测试用例。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/QXQtikaKRNiE3QlGyz8uHw/zh-cn_image_0000002792863470.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=75351C7A7013415C870980B47E523535BF5936498B3085BA2D9356EA7D4627D3)

### 设置调试代码类型

点击**Run > Edit Configurations**，打开**Run/Debug Configurations**窗口，选择Instrument Test，点击**Debugger**页签，设置Debug type。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/4XO3DXwzRI2Loko1fSqphw/zh-cn_image_0000002821743375.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AB0F5F77CB1754218B219C1E7FEDD1355A7FDA0C96FE2033395AD3B9F09FB9B)

调试类型Debug type默认为Detect Automatically，关于各调试类型的说明如下表所示：

| 调试类型 | 调试代码 |
| --- | --- |
| Detect Automatically | 自动检测。根据工程模块及其依赖的模块涉及的编程语言，自动启动对应的调试器。  如果检测到是Native模块，出现两个调试窗口（PandaDebugger、Native）；如果不是Native模块，只出现PandaDebugger调试窗口。 |
| ArkTS/JS | 只调试ArkTS/JS，只出现PandaDebugger调试窗口。 |
| Native | 单独调试C++，只出现Native调试窗口。 |
| Dual(ArkTS/JS + Native) | 支持ArkTS/JS和C++混合调试，出现两个调试窗口（PandaDebugger、Native）。 |

**说明** 

调试C++代码时，当前模块及所有依赖的HSP模块的[Address Sanitizer配置](ide-instrument-test.md#section8352185341915)要保持一致，若不一致，可能无法进入C++代码的断点处。

### ASan检测

Instrument Test针对C/C++方法提供ASan检测能力，关于ASan的介绍请参考[ASan检测](ide-asan.md)，当前不支持JS语言。

1. 在运行/调试配置窗口，选择对应的Instrument Test，点击**Diagnostics**页签，勾选**Address Sanitizer**选项，勾选后，测试包和源码包均开启ASan能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/Vd1WVcVkT_Kj6VgPmgIFlQ/zh-cn_image_0000002792863494.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=850F9C8555B34522F9F6A1009B83FEFEB0EFB9B5581DB787F036037033320886)
2. 如果有引用本地library，需在library模块的build-profile.json5文件中，配置arguments字段值为“-DOHOS\_ENABLE\_ASAN=ON”，表示以ASan模式编译so文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/rFHBuIF7SDqFdwsPfdTXmQ/zh-cn_image_0000002821823415.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DE9EC095042985CEE9E88E4F19429E41F650C4AAFF2B2CB1D6C3C524C4496F7)
3. 运行测试用例。
4. 当程序出现内存错误时，弹出ASan log信息，点击信息中的链接即可跳转至引起内存错误的代码处。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/v478Xb_BRVyBxHxB-OeMug/zh-cn_image_0000002793023472.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B02BCA92EA78585CC7E741FF2EA65C58CB690740A81FB4FBB01BC1BE70F1461)

## 测试C++代码

从DevEco Studio 6.0.0 Beta5版本开始，支持对C++代码进行测试，包括运行/调试C++测试代码、对C++代码进行覆盖率统计。

由于C++的测试so无法直接在设备上运行，需要通过Node-API的方式拉起，即通过ArkTS/JS语言拉起C/C++测试用例。

### 运行C++测试代码

1. 创建cpp测试目录，鼠标右键单击ohosTest目录，选择**New > C/C++ File(Napi)**，在ohosTest下生成cpp测试目录，以entry模块为例，目录结构如下。
   * **src > ohosTest > cpp > types**：用于存放C++的API接口描述文件。
   * **src > ohosTest > cpp > types** **> libentry\_test > index.d.ts**：描述C++ API接口行为，如接口名、入参、返回参数等。
   * **src > ohosTest > cpp > types** **> libentry\_test > oh-package.json5**：配置.so三方包声明文件的入口及包名。
   * **src > ohosTest > cpp > CMakeLists.txt**：CMake配置文件，提供CMake构建脚本。
   * **src > ohosTest > cpp > napi\_init.cpp：**定义C++ API接口的文件**。**

   **说明** 

   DevEco Studio生成的cpp测试目录中不包含C++测试框架，需要开发者自行选择开源测试框架使用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/wCLszKf0SruIe9lcmIJDBQ/zh-cn_image_0000002793023488.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DB37A4949AB6A2358E3F2358AC25F56AF34C1C908E1E8D7E7967FEDB9E4C023)
2. 通过ArkTS测试用例拉起C++测试，示例如下。

   ```ts
   // ArkTS测试文件Ability.test.ets
   import entryTest from 'libentry_test.so';
   export default function abilityTest() {
     describe('ActsAbilityTest', () => {
       // ...
       it('testNative', 0, () => {
         hilog.info(0x0000, 'testTag', '%{public}s', 'testNative it begin');
         let result = entryTest.runNativeTest();
         hilog.info(0x0000, 'testTag', '%{public}s', result)
         expect(result).assertContain("ended");
       })
     })
   }
   ```
3. 运行testNative测试用例，查看测试结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/N-VF96tuRHORTcapPK37HA/zh-cn_image_0000002821823419.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A3ABECA29982C7B4692EB3E2F375A09B72126AD8898CC526D9713677CF13C3F)

### 收集代码覆盖率

DevEco Studio默认不收集C++代码覆盖率，需要通过以下方式开启。

1. 在测试目录下的CMakeLists.txt中添加以下代码，开启覆盖率编译插桩能力。

   ```txt
   // DevEco Studio 6.0.2 Beta1之前版本
   set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fprofile-instr-generate -fcoverage-mapping")
   set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -fprofile-instr-generate -fcoverage-mapping")

   // DevEco Studio 6.0.2 Beta1及以上版本，OHOS_TEST_COVERAGE在覆盖率模式下为true，在调试/运行模式下为false
   if(OHOS_TEST_COVERAGE)
     set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fprofile-instr-generate -fcoverage-mapping")
     set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -fprofile-instr-generate -fcoverage-mapping")
   endif()
   ```
2. 在napi\_init.cpp文件的RunNativeTest方法中，调用\_\_llvm\_profile\_write\_file方法，将覆盖率数据保存到设备的/data/storage/el2/base路径下的c++\_coverage.profraw文件中，该路径和文件名不可修改，示例代码如下。

   ```cpp
   extern "C" {
       void __llvm_profile_set_filename(char *);
       int __llvm_profile_write_file(void);
   }

   static napi_value RunNativeTest(napi_env env, napi_callback_info info)
   {
       char filename[256];
       snprintf(filename, sizeof(filename), "/data/storage/el2/base/c++_coverage.profraw"); // 覆盖率报告文件路径和文件名，不可修改
       __llvm_profile_set_filename(filename);
       // 开启测试
       // ...
       // 结束测试，保存数据
        __llvm_profile_write_file();
       // ...
   }
   ```
3. 运行覆盖率测试，选中ArkTS测试文件，单击**右键 >** **Run '测试文件名称' with Coverage**，执行测试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/uSyvOtC4S5Of_1EfEVfr5w/zh-cn_image_0000002821823371.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=E67F5FE0779272DBBA76D2E9638F7F489CEBF058B9D6EC9C79DAA0AE43100DB9)

   启动测试后，进行编译构建，底部将出现Cover窗口，构建结束后自动拉起Cover窗口，测试任务结束后，窗口中会打印测试报告的路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/VTw1vdD4RTW3xu339mxfNw/zh-cn_image_0000002792863448.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E4643C9FE1EB2A65840DD1C1287B1A30794222E8F286F2D451EA8E6690C7CE7)

   点击链接可打开报告，查看C++代码覆盖率详情。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/ny78TpIiTheegPhwWqKwXw/zh-cn_image_0000002821743385.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=37D936781DACD850887757CDF75FF63F91184B1422B22E0A2FA96974694539F7)

## 使用命令行执行测试

通过命令行方式执行Instrument Test，在工程根目录下执行命令：

```bash
hvigorw onDeviceTest -p module={moduleName} -p coverage={true|false} -p scope={suiteName}#{methodName} -p ohos-debug-asan={true|false} -p patch={patchPath} -p device={SN}
```

* module：执行测试的模块，缺省默认是执行所有模块的用例。
* coverage：是否生成覆盖率报告，缺省默认是true，在<module-path>/.test/default/outputs/ohosTest/reports路径下生成两份报告，一份是html格式（index.html），一份是json格式（coverageReport.json），具体参考[查看覆盖率报告](ide-ui-test.md#section10394362109)。

  如果开启了C++代码覆盖率测试，会生成C++代码的覆盖率报告，路径：<module-path>/.test/default/outputs/ohosTest/cpp\_reports/index.html
* scope：格式为{suiteName}#{methodName}或{suiteName}，分别表示测试用例级别或测试套件级别的测试，缺省默认是执行当前模块的所有用例。
* ohos-debug-asan：是否启用ASan检测，缺省默认是false。从DevEco Studio 5.1.1 Beta1版本开始支持。

  ASan日志路径：<module-path>/.test/default/intermediates/ohosTest/coverage\_data
* patch：可选参数，指定代码补丁文件路径，用于统计增量代码覆盖率。仅支持绝对路径，后缀必须为.patch或.diff，可以通过git diff等命令生成。从26.0.0版本开始支持。
* device：可选参数，用于连接多个设备时指定某个设备进行测试。设备的SN号可以通过命令hdc list targets获取。缺省时会使用hdc list targets命令返回的第一个设备。从26.0.1版本开始支持。

**说明** 

* 通过命令行执行测试时，不支持配置product，默认为default。
* 多个module和scope之间用逗号隔开。

测试结果文件：<module-path>/.test/default/intermediates/ohosTest/coverage\_data/test\_result.txt
