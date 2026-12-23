---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-clang-tidy
title: Clang-Tidy代码检查（C/C++）
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 代码检查 > Clang-Tidy代码检查（C/C++）
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:43+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:dbaf3aceb4f7e3704a43c0bd255529aeca4fc1e3b6d05c1dd0c5145e77567223
---

DevEco Studio支持通过内置的Clang-Tidy和自定义的Clang-Tidy对C/C++代码进行静态检查，以及支持配置检查规则，帮助开发者快速发现C++编码的问题。

## 检查规则配置

当前支持通过三种方式配置检查规则。

### 方式一：在Clang-Tidy Checks中配置

1. 在菜单栏进入**File > Settings...**（macOS系统为**DevEco Studio > Preferences/Settings...**）> **Languages & Frameworks** > **C/C++**，勾选**Use clang-tidy via clangd to enable the following checks**选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/-oSrwqGwQSGBTRyUGUDVWw/zh-cn_image_0000002838591247.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=487ADE9A8D1F2229F2A5CEEE4FD13AA0234F4FB9251EF8B248FD4964EF5A21B0)
2. 在选项下方添加检查规则，多条规则用英文逗号隔开，检查规则具体请参考[Clang-Tidy Checks网站](https://releases.llvm.org/19.1.0/tools/clang/tools/extra/docs/clang-tidy/checks/list.html)。

   添加检查规则时，可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/X3bukgHGRlmYi0jfAdoQKQ/zh-cn_image_0000002838591243.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E8DCAF46CDDA90916E9AE955A8DB5B91664E946B905C4FB31FF1A92B7399597)按钮展开规则填写框，在不同行添加规则。添加完成后点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/sLljz2HZRDSL2HZK_1eDOw/zh-cn_image_0000002810431346.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8C9097A8A3C34FDA603A439B2F3BFFD8296E37FD20646E6BB3C60AECEEADA02)按钮，多条规则会自动用英文逗号隔开。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/0A1tWgsuSPebx4XRTJNs-w/zh-cn_image_0000002810431338.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=A46F5AC67E846578F0E663AC6B0120073A5495971FE5C0A1C590D3B6131D5C55)

### 方式二：在 .clang-tidy文件中配置

1. 在工程根目录中或在编辑器中搜索找到并打开 .clang-tidy文件。
2. 在**Checks**字段中添加检查规则，多条规则使用英文逗号隔开，检查规则具体请参考[Clang-Tidy Checks网站](https://releases.llvm.org/19.1.0/tools/clang/tools/extra/docs/clang-tidy/checks/list.html)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/DjCs1O9pTjOMHD_ij7qUhQ/zh-cn_image_0000002810431342.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEBBEDFA6C1392537F64FB5ECF146C08F3E209B6C1A3EE8D2B71BDD90C1C9E5D)

### 方式三：在Inspection-checks中配置

1. 通过如下两种方法进入Inspect Code。
   * 在工程目录顶部或工程目录中任意文件，单击鼠标右键选择**Inspect Code**...。
   * 在菜单栏点击**Code >** **Inspect Code**...。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/VU7gcaNpTnWfEeT4B2A1zw/zh-cn_image_0000002838711257.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFDA02FE6726A4B22758EB2ADCF2FFA1F9E831E24D456005C5B648904E6F0BA4)
2. 点击**Configure...** **> CPP > clang-tidy**，在**checks**中添加检查规则，多条规则使用英文逗号隔开，检查规则具体请参考[Clang-Tidy Checks网站](https://releases.llvm.org/19.1.0/tools/clang/tools/extra/docs/clang-tidy/checks/list.html)。

   添加检查规则时，可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/Aik5JAnEQS28epgcEfh2oA/zh-cn_image_0000002810431330.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E43951F169B07203D75BB34D926890CECEA7F66E43E5E61A77D5672A451B83E)按钮展开规则填写框，在不同行添加规则。添加完成后点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/jUDplw-xRfCo5TxTWtfLlg/zh-cn_image_0000002838591249.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=348BE1A39DD467C7D44ADB1C27DDC80BB621B428B532E30657B9BDBE98F1FFEA)按钮，多条规则会自动用英文逗号隔开。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/zpJdoDIKTkO6v15PWYlJ7Q/zh-cn_image_0000002810591328.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=29B528CEA14D62DFF0EEC66B740EECE612BB615D99A27F64D7D4A0896B7CEE65)

## 通过内置Clang-Tidy检查代码

使用内置Clang-Tidy进行代码自动实时检查和手动检查。

### 自动实时检查

**生效规则**

若勾选了**live update****（show in “Current File”）**，自动实时检查时，[Clang-Tidy Checks](ide-clang-tidy.md#section386618116187)、[.clang-tidy文件](ide-clang-tidy.md#section158716295189)和[Inspection-checks中](ide-clang-tidy.md#section841663417181)配置的规则均生效；若不勾选**live update****（show in “Current File”）**，自动实时检查时，[Clang-Tidy Checks](ide-clang-tidy.md#section386618116187)和 [.clang-tidy文件](ide-clang-tidy.md#section158716295189)中配置的规则生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/xK9xsRkjRE65nfX5i2VZ-A/zh-cn_image_0000002810591340.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4BD39380282751381BD47021675FB77CBAF008033D270BC407A65043D687F16)

**操作步骤**

代码编辑时，工具自动提示语法错误等，将鼠标放置在错误代码处会显示详细的错误信息。

### 手动检查

**生效规则**

手动检查时，仅[Inspection-checks中配置的规则](ide-clang-tidy.md#section841663417181)生效。

**操作步骤**

1. 通过如下两种方法，进入手动检查入口。
   * 在工程目录顶部或工程目录中任意文件，单击鼠标右键选择**Inspect Code**...。
   * 在菜单栏点击**Code >** **Inspect Code**...。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/oeesO7QTQSScuHM8XaXEkQ/zh-cn_image_0000002810431334.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=F467077E7110C415CF80398CAC4E84FB65CD007F33C7EEED495697784CAE09D3)
2. 指定检查范围，如整个工程、某个模块或者具体文件，单击**Analyze**按钮执行代码检查。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/UjR6JMT8RMuMMmbCpLwQmQ/zh-cn_image_0000002810591336.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A66214055E56D1A1F28AFA678A6D285A228A9AF43463BE9A5C6AA3CE65DB3CC)
3. 检查完成后在界面左下方可查看告警文件和告警信息，点击告警信息可跳转至具体代码位置，开发者可在界面右下方代码区和上方代码区编辑修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/6JkiDSjBQHaadDG5DtI56g/zh-cn_image_0000002838591257.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=891FB7A91E2920705D2870CB65E3DF1E424FEF0ED4595E9832347F681EAD0EC0)

## 通过自定义Clang-Tidy检查代码

从26.0.0版本开始，支持使用自定义Clang-Tidy进行代码自动实时检查和手动检查。

**生效规则**

1. 勾选Prefer .clang-tidy files over IDE settings时，自动实时检查和手动检查时，[.clang-tidy文件中配置的规则](ide-clang-tidy.md#section158716295189)生效。
2. 不勾选Prefer .clang-tidy files over IDE settings时，自动实时检查和手动检查时，[Inspection-checks中配置的规则](ide-clang-tidy.md#section841663417181)生效。

**操作步骤**

1. 在菜单栏进入**File > Settings...**（macOS系统为**DevEco Studio > Preferences/Settings...**）> **Languages & Frameworks** > **C/C++**，勾选**Use external Clang-Tidy instead of the built-in one**，添加clang-tidy.exe程序文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/MW3siEs9SwGiHMMvjPWAXQ/zh-cn_image_0000002838711265.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DAF1CEE058D81FA6D21B1069BAE123F6AE5E04CD28A9BF211F79DDC49AB8EFB)

   **说明** 

   clang-tidy.exe可从DevEco Studio安装目录中获取。
2. 选择生效规则和开启实时检查。
   * 进入clang-tidy界面，若勾选**Prefer .clang-tidy files over IDE settings**， [.clang-tidy文件中配置的规则](ide-clang-tidy.md#section158716295189)生效；若不勾选**Prefer .clang-tidy files over IDE settings**，[Inspection-checks中配置的规则](ide-clang-tidy.md#section841663417181)生效。
   * 若勾选**live update（show in “Current File”）**，会开启自动实时检查；若不勾选，需要手动检查，手动检查操作具体请参考[内置Clang-Tidy的手动检查](ide-clang-tidy.md#section1395112325376)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/tdEiMpGORf6XP-vwxDKFFg/zh-cn_image_0000002838591255.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4B4F1352CF72BD6825D74B3FE26D17A951AC3C47CBDDC7E6CC9A5ADB689477B)
