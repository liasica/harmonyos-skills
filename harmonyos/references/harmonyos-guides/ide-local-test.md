---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-local-test
title: 本地测试（Local Test）
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 测试框架 > 代码测试 > 本地测试（Local Test）
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:20+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:8eb1f4bfee0bdc8a242e72332686c82e57492fa0e214ec48668b846cdcb17c80
---

**说明** 

当前不支持测试C/C++方法及系统API。

## 创建Local Test测试用例

1. 在工程目录下打开待测试模块（支持HAP、HAR、HSP模块）下的ets文件，将光标置于代码中任意位置，单击**右键 > Show Context Actions** **> Create Local Test**或快捷键**Alt+Enter****（macOS为Option+Enter） > Create Local Test**创建测试类。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/X4F2oc8eSGWr1jRmid6a5Q/zh-cn_image_0000002821823575.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=89B9493D465D611697B8A3824E0B17D8E357E7691CE79690D09284BF7A72F5EE)
2. 在弹出的Create Local Test窗口，输入或选择如下参数。
   * **Testing library**：测试类型，默认为DECC-ArkTSUnit。
   * **ArkTS name**：创建的测试文件名称，测试文件中包含了测试用例。测试文件名称要求在工程目录范围内具有唯一性，仅支持字母、数字、下划线（\_）和点（.）。
   * **Destination package**：测试文件存放的位置，建议存放在待测试模块的test目录下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/UwrZ4IrDQ-C5grJfSFpifw/zh-cn_image_0000002793023610.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=A591F19E0E191BFDBD48149C59180E98E41F3C795E238D1F91B08323D2C059EF)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/TwZtIaESRaiJpu9wqWCAlg/zh-cn_image_0000002793023620.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=54FB3E127A15782DD1B464C017C70049759A19ABE00EE53DA12CA2F2AE2EBBA1)

也可以通过如下方式，执行Local Test：

* 在工具栏主菜单单击**Run > Run'测试名称'**。
* 在DevEco Studio的右上角，选择一项测试任务的配置，然后单击右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/-u68mdxBQXOQ4_LwVn30dg/zh-cn_image_0000002792863674.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=87399CA1B40259DBA2A828D9CBAF20C8483EE5BD5AFD0C6A126B2F41D84D567E)按钮，执行Local Test。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/qBorcSMURfaqsEQRcTt0WQ/zh-cn_image_0000002821823563.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=16D097EF014D84E0145CD913FC1B61738521A5933CA4167E35EAA47E3E5D8570)

执行完测试任务后，查看测试结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/ZaIW7upoQwyU83AmHERIUA/zh-cn_image_0000002792863660.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=9950D8A37A7CB8C1890448FE8D7ED5A8363AB8617E2D26F5D457A322126CD6D7)

### 调试模式

调试模式相比运行模式增加了断点管理功能。在断点命中时，可以选择单步执行、步入步出、进入下个断点等方式进行调试，另外可以使用线程堆栈可视化、变量和表达式可视化功能，快速定位问题。

以文件级别为例，在添加断点之后，在工程目录中，选中文件，单击**右键 > Debug'测试文件名称'**，以调试模式执行测试任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/5sfMtMDuRvythL8X8SMv1g/zh-cn_image_0000002793023626.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=B44806BC8E4293D0292502A635BDD4598006DE1304A896D4A6D0D31542EAE080)

在断点命中时，下方将出现Debug窗口。开发者可在该窗口中进行断点管理与基础调试能力的可视化操作，在断点命中时可查看当前线程的变量和堆栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/WSvvCQDpQwScr7jrcVYYPA/zh-cn_image_0000002821743553.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=75DB0222847C77F2191EE0BE1AB000BDA820E2722E1C122C3D17B42D748C41E5)

断点命中时，在代码编辑器窗口单击右键，在弹出的菜单中将出现调试模式特有功能，如计算表达式、添加变量监视等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/hqAibPeXQFquSP9VOSROJA/zh-cn_image_0000002821743581.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=11CC2A61D767377F51FD1BE25A078D611E256481257D8A98017671B75A9407F2)

在跳出所有断点后，测试结束，与运行模式相同，在测试窗口查看测试结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/rE7xJGHnQteS2s1-sKGsfg/zh-cn_image_0000002793023604.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=29C06D566146BFB063651608363345B99FBD598E94740B747D01500FF3B93574)

### 覆盖率统计模式

在LocalTest运行的基础上支持代码覆盖率统计，当前仅支持ArkTS工程。

开发者可以自定义参与覆盖率测试的本地文件或远程源码har包，具体配置方法请参考[配置覆盖率过滤文件](ide-ui-test.md#section13756446154)。

如前所述，覆盖率统计模式也有多级别入口，以文件级别为例，有两种方式启动测试：

* 方式一：在工程目录中，选中文件，单击**右键 > Run '测试文件名称' with Coverage**，以覆盖率统计模式执行测试任务。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/IbGG7BDITV-ntvtexodMow/zh-cn_image_0000002821743585.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5FA004B9196C7F9CCD219456C040AFDE830FA39DECA4449718BFA46DDF71CCF)

* 方式二：在DevEco Studio的右上角，选择测试任务，然后单击右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/QDs0fz_4TdS4D7Z5BSWIcg/zh-cn_image_0000002821823577.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=49A84784F2DE9A658E340AEBA800CCD5E12DFBA8365585EA66412C100EAC088F)按钮，执行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/TmkJK7WYTnWRTZOGdEHi1g/zh-cn_image_0000002792863670.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=B47BB94BD3FB0FFFFD33F2CCD5B5E1D47EEED0929020A8E1239543ED1A435BC7)

启动测试后，进行编译构建，底部将出现Cover窗口，构建结束后自动拉起Cover窗口，测试任务结束后，窗口中会打印测试报告的路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/YVhgNmdySXSZmoCuxi85zQ/zh-cn_image_0000002821823561.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=89EF10FBD132E2D7090CAE6D2864CB9228843A51B78F6E1E3C7B352EFB2E8AB0)

点击链接可打开报告，查看代码覆盖率详情，关于覆盖率的计算方式请参考[查看覆盖率报告](ide-ui-test.md#section10394362109)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/Fzh1sYD0TomT4GmR7n__7g/zh-cn_image_0000002793023622.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4726E804B836DCBCA202CF3E00FF86EF1BD32B6962B713B6ED04E8CABB40C37)

在Cover窗口中，单击rerun按钮可以按照之前的设置，重新执行覆盖率用例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/u3UhLUOrTX-IpJ055L0JVg/zh-cn_image_0000002792863676.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9A3E78892FD1B743350FF088E540F50DEAC0765062CF1221456578078F2C446)

## （可选）自定义测试用例运行任务

默认情况下，测试用例可直接运行。如果需要自定义测试用例运行任务，可通过如下方法进行设置。

1. 在工具栏主菜单单击**Run**>**Edit Configurations**，进入Run/Debug Configurations界面。
2. 在**Run/Debug Configurations**界面，单击**+**按钮，在弹出的下拉菜单中，单击**Local Test**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/sWfZADvzT7eERmDogBCquQ/zh-cn_image_0000002821743547.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B7F511627A3BC7EDC719738908F62ED581374709A40D196239FE9E31E47497F)
3. 根据实际情况，配置Local Test的运行参数。 然后单击**OK**，完成配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/25tBvZ7mSzqHxJYm41VsIA/zh-cn_image_0000002821823567.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=4324F489860BD52AEEB005E017FF1DA3CEC84F26043C150368C43B8B1018BD3D)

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
