---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-clang-tidy
title: Clang-Tidy代码检查（C/C++）
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 代码检查 > Clang-Tidy代码检查（C/C++）
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:45+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:e4f85b8a0a290a7e16bdae9d83f96469cf9ef71de7c5d113e1c516a094a86253
---

DevEco Studio支持通过内置的Clang-Tidy和自定义的Clang-Tidy对C/C++代码进行静态检查，以及支持配置检查规则，帮助开发者快速发现C++编码的问题。

## 检查规则配置

当前支持通过三种方式配置检查规则。

### 方式一：在Clang-Tidy Checks中配置

1. 在菜单栏进入**File > Settings...**（macOS系统为**DevEco Studio > Preferences/Settings...**）> **Languages & Frameworks** > **C/C++**，勾选**Use clang-tidy via clangd to enable the following checks**选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/R0JQ5VHFT-mHFWXfy__qLQ/zh-cn_image_0000002821823173.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EF0629614F6CBAF6FA6419F7F38B1B780728AB76C37FF733B64D8E72DEA9299)
2. 在选项下方添加检查规则，多条规则用英文逗号隔开，检查规则具体请参考[Clang-Tidy Checks网站](https://releases.llvm.org/19.1.0/tools/clang/tools/extra/docs/clang-tidy/checks/list.html)。

   添加检查规则时，可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/glH3Gm_hSN6WqkB1kErv9g/zh-cn_image_0000002793023226.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=30E8B88331C15583C409CA772F8EC5DC22470B948E638B92618517E5242A38AE)按钮展开规则填写框，在不同行添加规则。添加完成后点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/1bVZefWiS6KFMnOHc_stfg/zh-cn_image_0000002792863270.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=654B65E5AEDD242719CCA17738773C57D06EDFC2185C417F2A91698785FA0C3D)按钮，多条规则会自动用英文逗号隔开。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/qY1RIBgEQROHpAEb2fQIKw/zh-cn_image_0000002792863274.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=975D687510898CFE4388F0353A0CC1EC10AEB64A2CD1BDEBD06BF07E6DE58C68)

### 方式二：在 .clang-tidy文件中配置

1. 在工程根目录中或在编辑器中搜索找到并打开 .clang-tidy文件。
2. 在**Checks**字段中添加检查规则，多条规则使用英文逗号隔开，检查规则具体请参考[Clang-Tidy Checks网站](https://releases.llvm.org/19.1.0/tools/clang/tools/extra/docs/clang-tidy/checks/list.html)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/FjGJjWG3QYe4m2o-lCY7yA/zh-cn_image_0000002821743183.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB3F86B8DD5471E4B1C1138A978C08A0119DE645E81CC3CB03BDE9AEAE79EF82)

### 方式三：在Inspection-checks中配置

1. 通过如下两种方法进入Inspect Code。
   * 在工程目录顶部或工程目录中任意文件，单击鼠标右键选择**Inspect Code**...。
   * 在菜单栏点击**Code >** **Inspect Code**...。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/50gmkv3oTL-Di6_5ze_e3Q/zh-cn_image_0000002793023228.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DF5FD60B6DE76C0378C4F27B35CFAAD6F6EDAC59DE9E96BAAC11E1C2FF2C143)
2. 点击**Configure...** **> CPP > clang-tidy**，在**checks**中添加检查规则，多条规则使用英文逗号隔开，检查规则具体请参考[Clang-Tidy Checks网站](https://releases.llvm.org/19.1.0/tools/clang/tools/extra/docs/clang-tidy/checks/list.html)。

   添加检查规则时，可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/zMaRKyLAQeeLqrFIGsYPKw/zh-cn_image_0000002792863268.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=00F24145BD3302BC38F3C6EBA399F9AAC3D7FB7EC7AAD9876DB926F38882A6D3)按钮展开规则填写框，在不同行添加规则。添加完成后点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/UPR_iawmT5qteK2pW_Bkug/zh-cn_image_0000002793023238.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F6DC9D8CDC01BF9E3D4CFA5029C1F984F98201A82950E7D3B4C5D6F4BB4D56A)按钮，多条规则会自动用英文逗号隔开。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/YlGRCXu-SFiAbsHNh6_s6Q/zh-cn_image_0000002821743179.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=2381D88AEDD48E1EF4BED6F34C727158C32AE52B39A63739EC1A000DFE87173C)

## 通过内置Clang-Tidy检查代码

使用内置Clang-Tidy进行代码自动实时检查和手动检查。

### 自动实时检查

**生效规则**

若勾选了**live update****（show in “Current File”）**，自动实时检查时，[Clang-Tidy Checks](ide-clang-tidy.md#section386618116187)、[.clang-tidy文件](ide-clang-tidy.md#section158716295189)和[Inspection-checks中](ide-clang-tidy.md#section841663417181)配置的规则均生效；若不勾选**live update****（show in “Current File”）**，自动实时检查时，[Clang-Tidy Checks](ide-clang-tidy.md#section386618116187)和 [.clang-tidy文件](ide-clang-tidy.md#section158716295189)中配置的规则生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/kNFsV7k4TrahXW9dFRL5nA/zh-cn_image_0000002792863260.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C274F7CA9914EF6810B95ACFD472C0050F49AA51DDF620020EB084E95EF1FA2)

**操作步骤**

代码编辑时，工具自动提示语法错误等，将鼠标放置在错误代码处会显示详细的错误信息。

### 手动检查

**生效规则**

手动检查时，仅[Inspection-checks中配置的规则](ide-clang-tidy.md#section841663417181)生效。

**操作步骤**

1. 通过如下两种方法，进入手动检查入口。
   * 在工程目录顶部或工程目录中任意文件，单击鼠标右键选择**Inspect Code**...。
   * 在菜单栏点击**Code >** **Inspect Code**...。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/2VwOUTJQQIafCWcBNR4nFg/zh-cn_image_0000002821743177.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=D00A3DD1446F2BD7F9C49A2517DD12BE1A741BB4BD480FC0642EAB67CC201B59)
2. 指定检查范围，如整个工程、某个模块或者具体文件，单击**Analyze**按钮执行代码检查。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/RgnCd_xMQQ61NSSZtsgS6Q/zh-cn_image_0000002821743169.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E301DF0B2A18D7FE4324BFC6578DE77B9171B4B7DB263DBA43FAE279910DA02)
3. 检查完成后在界面左下方可查看告警文件和告警信息，点击告警信息可跳转至具体代码位置，开发者可在界面右下方代码区和上方代码区编辑修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/CQF_4UWzSEiJ4uZ_-wSptg/zh-cn_image_0000002792863272.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6982E3F60B7AAD263538511740E73027ACE02EBFDB584ECCA306AA3C912EE92)

## 通过自定义Clang-Tidy检查代码

从26.0.0版本开始，支持使用自定义Clang-Tidy进行代码自动实时检查和手动检查。

**生效规则**

1. 勾选Prefer .clang-tidy files over IDE settings时，自动实时检查和手动检查时，[.clang-tidy文件中配置的规则](ide-clang-tidy.md#section158716295189)生效。
2. 不勾选Prefer .clang-tidy files over IDE settings时，自动实时检查和手动检查时，[Inspection-checks中配置的规则](ide-clang-tidy.md#section841663417181)生效。

**操作步骤**

1. 在菜单栏进入**File > Settings...**（macOS系统为**DevEco Studio > Preferences/Settings...**）> **Languages & Frameworks** > **C/C++**，勾选**Use external Clang-Tidy instead of the built-in one**，添加clang-tidy.exe程序文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/ivuA_DjAQfm9OAQgrKl_CQ/zh-cn_image_0000002821743181.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BD46D59ECBB6F19352E95F9FF63D114F39DBC1FD1D292A70843E306589ECD33)

   **说明** 

   clang-tidy.exe可从DevEco Studio安装目录中获取。
2. 选择生效规则和开启实时检查。
   * 进入clang-tidy界面，若勾选**Prefer .clang-tidy files over IDE settings**， [.clang-tidy文件中配置的规则](ide-clang-tidy.md#section158716295189)生效；若不勾选**Prefer .clang-tidy files over IDE settings**，[Inspection-checks中配置的规则](ide-clang-tidy.md#section841663417181)生效。
   * 若勾选**live update（show in “Current File”）**，会开启自动实时检查；若不勾选，需要手动检查，手动检查操作具体请参考[内置Clang-Tidy的手动检查](ide-clang-tidy.md#section1395112325376)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/I6J0FyIBRRqavzwHeD2DTA/zh-cn_image_0000002821823175.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=D98AC723B3C0EE78E0E53C8D10F50323A9472ECD7B2F0A8FF010906395FE456A)
