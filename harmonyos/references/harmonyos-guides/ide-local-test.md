---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-local-test
title: 本地测试（Local Test）
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 测试框架 > 代码测试 > 本地测试（Local Test）
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:18+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:2fd4550eb04b7039559691663fd230e480b691675f1a6605ab4af19c869c3d04
---

**说明** 

当前不支持测试C/C++方法及系统API。

## 创建Local Test测试用例

1. 在工程目录下打开待测试模块（支持HAP、HAR、HSP模块）下的ets文件，将光标置于代码中任意位置，单击**右键 > Show Context Actions** **> Create Local Test**或快捷键**Alt+Enter****（macOS为Option+Enter） > Create Local Test**创建测试类。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/hghDISbNQhC_geXXFPz7TQ/zh-cn_image_0000002821823575.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=83811B9A9B6DE2E3D7608A28526989BA9468C539925D3C41D3D4E6141434536E)
2. 在弹出的Create Local Test窗口，输入或选择如下参数。
   * **Testing library**：测试类型，默认为DECC-ArkTSUnit。
   * **ArkTS name**：创建的测试文件名称，测试文件中包含了测试用例。测试文件名称要求在工程目录范围内具有唯一性，仅支持字母、数字、下划线（\_）和点（.）。
   * **Destination package**：测试文件存放的位置，建议存放在待测试模块的test目录下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/NSUeDRYVQrKqSV-q_7FUpg/zh-cn_image_0000002793023610.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BB26040CB9E8F46F95BF7F120B298301BBD18A04725605F3F0803E5087A00C1)
3. DevEco Studio在test目录下自动生成对应的测试类。在测试类中，DevEco Studio会生成对应方法的用例模板，具体测试代码需要开发者根据业务逻辑进行开发，具体请参考[单元测试框架](unittest-guidelines.md)。

   **说明** 

   您也可以手动在test文件夹下创建测试用例，手动创建后，需要在List.test.ets文件中添加创建的用例类。

## 运行Local Test测试用例

### 运行模式

可以采用运行工程目录（test）、测试文件（如Index.test.ets）、测试套件（describe）、测试方法（it）的方式来执行Local Test，各级别测试执行入口如下。

|  |  |
| --- | --- |
|  |  |
| 目录级 | 文件级 |
|  |  |
| 套件级 | 方法级 |

以文件级别为例，在工程目录中，选中文件，单击**右键 > Run'测试文件名称'**，执行测试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/FDuJNbeBR8-CsR_RCn7O9w/zh-cn_image_0000002793023620.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=849071D5FB99ABD76B4743AE5EFBD003D38D04C672927B4810204CBE853204C4)

也可以通过如下方式，执行Local Test：

* 在工具栏主菜单单击**Run > Run'测试名称'**。
* 在DevEco Studio的右上角，选择一项测试任务的配置，然后单击右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/isHRJ_WyQVGGpmFzisAhaA/zh-cn_image_0000002792863674.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECB5E6A8BA3BF6A2A312374CADF72D65B19D29FBDB022746EEB978DF68CA5A65)按钮，执行Local Test。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/3Di5HDxeRj2CJYXyFhpYzA/zh-cn_image_0000002821823563.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=26DC8EB623D9D14AF740B6036013632897F572D6BB0FA6FB234E7F4216B0CC7E)

执行完测试任务后，查看测试结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/dxujUafCS-2aC_6-KYSlxQ/zh-cn_image_0000002792863660.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=28AE8BB3D68D516CDF8C4A65E50DDCE1A2DA49B62822C824FB37395F769298E8)

### 调试模式

调试模式相比运行模式增加了断点管理功能。在断点命中时，可以选择单步执行、步入步出、进入下个断点等方式进行调试，另外可以使用线程堆栈可视化、变量和表达式可视化功能，快速定位问题。

以文件级别为例，在添加断点之后，在工程目录中，选中文件，单击**右键 > Debug'测试文件名称'**，以调试模式执行测试任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/ozn0n-18S8WG6kSd0Dn3xA/zh-cn_image_0000002793023626.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5B3DD53D5C1ADF0DD44D6E891FC0479B70465B7F71D3A0584B176DD1DA81258)

在断点命中时，下方将出现Debug窗口。开发者可在该窗口中进行断点管理与基础调试能力的可视化操作，在断点命中时可查看当前线程的变量和堆栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/t2-32EcGRr-842kIpww1cg/zh-cn_image_0000002821743553.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=56D12BFB17F79C0E05AA8DA16E5B3EB25D0686F3EBC5EA593F8DBCB0440EF0B0)

断点命中时，在代码编辑器窗口单击右键，在弹出的菜单中将出现调试模式特有功能，如计算表达式、添加变量监视等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/Wda6BQbWRN2JUBzYpdlZ5Q/zh-cn_image_0000002821743581.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=D13413A19A6DF0FD5BD9AF278AE637FFE41100B2B8510B5EFF2112EE505DCC0E)

在跳出所有断点后，测试结束，与运行模式相同，在测试窗口查看测试结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/gj227NIuT0W4HiOm1UVD0A/zh-cn_image_0000002793023604.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=0765BCB5BBDA761561BBB601A62E2CBF7BDB1ED9462D572B95F6DD298006C98C)

### 覆盖率统计模式

在LocalTest运行的基础上支持代码覆盖率统计，当前仅支持ArkTS工程。

开发者可以自定义参与覆盖率测试的本地文件或远程源码har包，具体配置方法请参考[配置覆盖率过滤文件](ide-ui-test.md#section13756446154)。

如前所述，覆盖率统计模式也有多级别入口，以文件级别为例，有两种方式启动测试：

* 方式一：在工程目录中，选中文件，单击**右键 > Run '测试文件名称' with Coverage**，以覆盖率统计模式执行测试任务。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/8ZehGlbQT_igVcQocBpuBA/zh-cn_image_0000002821743585.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=2537B51DC752E15305CA38505850FF0E77ABD73446DDDB07C71B0640E30EF2CD)

* 方式二：在DevEco Studio的右上角，选择测试任务，然后单击右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/H16YVE4KRtGqkL61L0jn6w/zh-cn_image_0000002821823577.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=6549ACF166ED77B9611986A5C728B6D78B5DC58C31E705B75B55A40BA39EBE82)按钮，执行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/cGWb33ZpQtexoCeMZbarqQ/zh-cn_image_0000002792863670.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8CA847D8A0FAE4460AE8273CD1995736B92DE506DCE9AC2F536E1A939B36475)

启动测试后，进行编译构建，底部将出现Cover窗口，构建结束后自动拉起Cover窗口，测试任务结束后，窗口中会打印测试报告的路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/tsUN9wtaQAOFvuk1vWEsRA/zh-cn_image_0000002821823561.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=B27D25DE317B356526320EFFDDBEC474E2B852DD16A85B92919A5D940DE49443)

点击链接可打开报告，查看代码覆盖率详情，关于覆盖率的计算方式请参考[查看覆盖率报告](ide-ui-test.md#section10394362109)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/JotU5_fUR8a4ifSU_u_kJQ/zh-cn_image_0000002793023622.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=7292703419C60B2DFED55EFBAB955F60B23C96130D6D76D06FAB80E99E2AF039)

在Cover窗口中，单击rerun按钮可以按照之前的设置，重新执行覆盖率用例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/4E8-A_4qR8CDwVPYFxX8tg/zh-cn_image_0000002792863676.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AF1B8698DE35E0367391526C4D79A74A68140390F2A40E8F81E605A961AA416)

## （可选）自定义测试用例运行任务

默认情况下，测试用例可直接运行。如果需要自定义测试用例运行任务，可通过如下方法进行设置。

1. 在工具栏主菜单单击**Run**>**Edit Configurations**，进入Run/Debug Configurations界面。
2. 在**Run/Debug Configurations**界面，单击**+**按钮，在弹出的下拉菜单中，单击**Local Test**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/3HdvVLb_QEWy6idgjqWlBg/zh-cn_image_0000002821743547.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E17FED4C840B3546EE43AC69A9E2DAE2D14A7952D2D1BD83205589D154C92F1)
3. 根据实际情况，配置Local Test的运行参数。 然后单击**OK**，完成配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/XMdK1HBLQ7e9SlUZWOirMQ/zh-cn_image_0000002821823567.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FB5D5CD707BB8AA32DDBBCCDFD0A91440A7B911D929F6C07BC1643493590725)

## 使用命令行执行测试

通过命令行方式执行Local Test，在工程根目录下执行命令：

```bash
hvigorw test -p module={moduleName} -p coverage={true | false} -p scope={suiteName}#{methodName} -p patch={patchPath}
```

* module：执行测试的模块。缺省默认是执行所有模块的用例。
* coverage：是否生成覆盖率报告，缺省默认是true，在<module-path>/.test/default/outputs/test/reports路径下生成两份报告，一份是html格式（index.html），一份是json格式（coverageReport.json），具体参考[查看覆盖率报告](ide-ui-test.md#section10394362109)。
* scope：格式为{suiteName}#{methodName}或{suiteName}，分别表示测试用例级别或测试套件级别的测试，缺省默认是执行当前模块的所有用例。
* patch：可选参数，指定代码补丁文件路径，用于统计增量代码覆盖率。仅支持绝对路径，后缀必须为.patch或.diff，可以通过git diff等命令生成。从26.0.0版本开始支持。

**说明** 

* 多个module和scope之间用英文逗号隔开。
* 暂不支持在Linux上执行该命令。

测试结果文件：<module-path>/.test/default/intermediates/test/coverage\_data/test\_result.txt
