---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-clang-tidy
title: Clang-Tidy代码检查（C/C++）
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 代码检查 > Clang-Tidy代码检查（C/C++）
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:46+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:3b6039101213f7d52b6d1fb1b1db556dbce92e8e7d5bb3e2142ee7ef5a6e39d4
---

DevEco Studio支持通过内置的Clang-Tidy和自定义的Clang-Tidy对C/C++代码进行静态检查，以及支持配置检查规则，帮助开发者快速发现C++编码的问题。

## 检查规则配置

当前支持通过三种方式配置检查规则。

### 方式一：在Clang-Tidy Checks中配置

1. 在菜单栏进入**File > Settings...**（macOS系统为**DevEco Studio > Preferences/Settings...**）> **Languages & Frameworks** > **C/C++**，勾选**Use clang-tidy via clangd to enable the following checks**选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/riMS6pG4QNyuwFwFR3uqRQ/zh-cn_image_0000002821823173.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=116758E12173092ED273A9E8E1F16AED38EE32BE9E105E57EDE0EB75EBB480F0)
2. 在选项下方添加检查规则，多条规则用英文逗号隔开，检查规则具体请参考[Clang-Tidy Checks网站](https://releases.llvm.org/19.1.0/tools/clang/tools/extra/docs/clang-tidy/checks/list.html)。

   添加检查规则时，可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/eBCppQdgQuikkn_gtrCWEw/zh-cn_image_0000002793023226.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=92FB30DD01F91AD889C6CC9561BF82F85853072B9A36AC8099CB00B8AF1E1CDC)按钮展开规则填写框，在不同行添加规则。添加完成后点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/NiL0q9sHRFWEcops7R3kvA/zh-cn_image_0000002792863270.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD4C29BAA510D8E06CAC94E928B44918AD842236B1BBCC7DF0E9805DE5C7CD62)按钮，多条规则会自动用英文逗号隔开。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/PxeHTLaaS_eV-ZkB6VDpDA/zh-cn_image_0000002792863274.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C0754855C693523E171B31F0EDB17815A04165B42C1965A082438134BAFB8BC)

### 方式二：在 .clang-tidy文件中配置

1. 在工程根目录中或在编辑器中搜索找到并打开 .clang-tidy文件。
2. 在**Checks**字段中添加检查规则，多条规则使用英文逗号隔开，检查规则具体请参考[Clang-Tidy Checks网站](https://releases.llvm.org/19.1.0/tools/clang/tools/extra/docs/clang-tidy/checks/list.html)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/KVqBixLzTtK-EV6Ubc6ktA/zh-cn_image_0000002821743183.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC3B4A0E54FBD53490117156EEEF1130C4BAB400F3AE01C7D98B00CCB8B5C0B1)

### 方式三：在Inspection-checks中配置

1. 通过如下两种方法进入Inspect Code。
   * 在工程目录顶部或工程目录中任意文件，单击鼠标右键选择**Inspect Code**...。
   * 在菜单栏点击**Code >** **Inspect Code**...。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/PoFxzgnbQeq99Uon3zRa7g/zh-cn_image_0000002793023228.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=525429B2C1EEF899FE6EAFB764C91455C2713E631914BC83EFEB6B60C30E8C74)
2. 点击**Configure...** **> CPP > clang-tidy**，在**checks**中添加检查规则，多条规则使用英文逗号隔开，检查规则具体请参考[Clang-Tidy Checks网站](https://releases.llvm.org/19.1.0/tools/clang/tools/extra/docs/clang-tidy/checks/list.html)。

   添加检查规则时，可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/hQY6jXfESbWoHyU4HB22Bw/zh-cn_image_0000002792863268.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=64E9C959196280B36AB13B106BCED5279893E8DFCC85903BA1025269827E9598)按钮展开规则填写框，在不同行添加规则。添加完成后点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/pgK9HBGWSqaqGrL4_zOIHg/zh-cn_image_0000002793023238.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=F667568687781222CCA36B7876AC7DD0C9468AF9B91AE5E289B21A90ADEC63C6)按钮，多条规则会自动用英文逗号隔开。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/ShxxOiiWSueeBKdUsAefAg/zh-cn_image_0000002821743179.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=69BCE9A4847465DA6825C5E2E4F1D5B7EE6FEB8A020A7C257D70F59C6642FAD6)

## 通过内置Clang-Tidy检查代码

使用内置Clang-Tidy进行代码自动实时检查和手动检查。

### 自动实时检查

**生效规则**

若勾选了**live update****（show in “Current File”）**，自动实时检查时，[Clang-Tidy Checks](ide-clang-tidy.md#section386618116187)、[.clang-tidy文件](ide-clang-tidy.md#section158716295189)和[Inspection-checks中](ide-clang-tidy.md#section841663417181)配置的规则均生效；若不勾选**live update****（show in “Current File”）**，自动实时检查时，[Clang-Tidy Checks](ide-clang-tidy.md#section386618116187)和 [.clang-tidy文件](ide-clang-tidy.md#section158716295189)中配置的规则生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/jq_gpYC-QXufb2GYQtCM0Q/zh-cn_image_0000002792863260.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD20926F211428AE0671F2A0A667636C3509B533E8C5ACCF8DB1FD1C77131944)

**操作步骤**

代码编辑时，工具自动提示语法错误等，将鼠标放置在错误代码处会显示详细的错误信息。

### 手动检查

**生效规则**

手动检查时，仅[Inspection-checks中配置的规则](ide-clang-tidy.md#section841663417181)生效。

**操作步骤**

1. 通过如下两种方法，进入手动检查入口。
   * 在工程目录顶部或工程目录中任意文件，单击鼠标右键选择**Inspect Code**...。
   * 在菜单栏点击**Code >** **Inspect Code**...。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/eOAlHoaYSE-oqL_-Ie0t5A/zh-cn_image_0000002821743177.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=72BE95E2B53E105639AE114762633D17228C6A046A770A0FFB5B2FE055CA8C07)
2. 指定检查范围，如整个工程、某个模块或者具体文件，单击**Analyze**按钮执行代码检查。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/2p2udi94SjyyrQP9XDccVw/zh-cn_image_0000002821743169.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8A3E5396E3FC68E413CDBD6547C3A18AAB820249A48A59DDDDBA584B2922067)
3. 检查完成后在界面左下方可查看告警文件和告警信息，点击告警信息可跳转至具体代码位置，开发者可在界面右下方代码区和上方代码区编辑修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/d1FVuQnKS8y2oSet_rqaEg/zh-cn_image_0000002792863272.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BE4E3CDF41F047CCF49510148023AC9009663628796399FF4BA51D5FD116944)

## 通过自定义Clang-Tidy检查代码

从26.0.0版本开始，支持使用自定义Clang-Tidy进行代码自动实时检查和手动检查。

**生效规则**

1. 勾选Prefer .clang-tidy files over IDE settings时，自动实时检查和手动检查时，[.clang-tidy文件中配置的规则](ide-clang-tidy.md#section158716295189)生效。
2. 不勾选Prefer .clang-tidy files over IDE settings时，自动实时检查和手动检查时，[Inspection-checks中配置的规则](ide-clang-tidy.md#section841663417181)生效。

**操作步骤**

1. 在菜单栏进入**File > Settings...**（macOS系统为**DevEco Studio > Preferences/Settings...**）> **Languages & Frameworks** > **C/C++**，勾选**Use external Clang-Tidy instead of the built-in one**，添加clang-tidy.exe程序文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/tiBCmotOQDyOByYHwM3r-Q/zh-cn_image_0000002821743181.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=63088014EC659C1EA31BD2E0032A25D707989B6B05D229BDC08B6C4827030843)

   **说明** 

   clang-tidy.exe可从DevEco Studio安装目录中获取。
2. 选择生效规则和开启实时检查。
   * 进入clang-tidy界面，若勾选**Prefer .clang-tidy files over IDE settings**， [.clang-tidy文件中配置的规则](ide-clang-tidy.md#section158716295189)生效；若不勾选**Prefer .clang-tidy files over IDE settings**，[Inspection-checks中配置的规则](ide-clang-tidy.md#section841663417181)生效。
   * 若勾选**live update（show in “Current File”）**，会开启自动实时检查；若不勾选，需要手动检查，手动检查操作具体请参考[内置Clang-Tidy的手动检查](ide-clang-tidy.md#section1395112325376)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/Mv9vaVCNQo2j0m0AA_RgKQ/zh-cn_image_0000002821823175.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF18239D37E1EC027C0F9D43B8D5EE4EE4FC6110E72A622B035CA8B92F64632F)
