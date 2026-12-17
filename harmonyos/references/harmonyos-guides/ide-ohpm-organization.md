---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-organization
title: 组织管理
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 组织管理
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:24+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:545f9dee22d14ab325680e6dccf45ef0f64da14f2febae49cc22a8b47cecd126
---

在ohpm中包的命名格式为@<group>/<package\_name>或者<package\_name>。其中group是组织，package\_name是包名。当想要上传一个含有组织（例如@ohos/axios）的包时，在ohpm-repo中需要先创建出该组织（例如ohos）才能进行上传。在发布HAR/HSP包时，建议将组织名称包含在包名（package\_name）中，便于管理和识别三方库。

在ohpm-repo中，只有组织成员才能上传该组织的包，如果一个包没有组织，那么后续版本更新只能由该包的首个上传者上传。组织管理用于管理组织信息。

* 管理员用户的组织管理页面：可以查看所有组织的信息，编辑任何组织的管理员信息。此外，还能添加新组织、搜索现有组织，以及编辑和删除负责管理的组织。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/4OUfhj7JSgCvCX1ewfiayg/zh-cn_image_0000002793023536.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=430971B9060780FF97A1018ACFAC620AAAA9307D5AE95BE7EE6A9441E4EE8DA9 "单击放大")

* 普通用户的组织管理页面：只能够看到当前用户所属组织的信息，能够查看和搜索组织，编辑和删除所管理的组织。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/vjCtLG3GSQ6zUwSlHZyquw/zh-cn_image_0000002821743473.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=F77834222006666B4D4736814D698893CA49381E9BDAB72849B399FED5821469 "单击放大")

1. 点击“新增”组织按钮，需要管理员用户权限，弹出添加新组织面板，可以新建一个组织，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/OZn2E7btRt6mPvcb3hJUHA/zh-cn_image_0000002821823463.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=3017C047F29A2815C1B5B6A71E6BE5DF6A7CF45E97A2D9314805461E30C86408 "单击放大")
2. 点击“详情”按钮，进入组织详情面板。包含描述、包、成员三个页签，其中描述页签是展示组织的基本信息；包页签展示该组织下仓库所上传的所有包信息；成员页签用于组织管理员对组织内成员的管理，可以输入用户名去添加成员或将成员移除出组织。
   * 描述：展示组织的基本信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/gk_oVRlAQf-OnU-ErPGTKQ/zh-cn_image_0000002792863532.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=D82C2CAA5044DC0BD6A4CE061F49260A453E9597387AB7385AE3551EB2D90966 "单击放大")
   * 包：展示该组织下仓库所上传的所有包信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/hHs2d-73RxW6JvHBIF0AOA/zh-cn_image_0000002821823443.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=7747495122131A2A17F02B483FD62C1834A858F7084CB2D42570F8123457BA1A "单击放大")
   * 成员：组织管理员对组织内成员的管理，可以输入用户名去添加一位成员进入组织和将成员移除出组织；组织成员只有查看组织成员列表权限。
     + 组织管理员页面：

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/0gLaYiLbRiKptBAR0aBHfw/zh-cn_image_0000002821743455.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBB15B5187238869BC3D6CBC98F1757D7B5A3E29899FBDC524B26346AEA604FE "单击放大")

     + 组织成员页面：

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/y_URe_YJRiWfMvKIdkVsVQ/zh-cn_image_0000002821823449.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=46903B1E8E1BBF95448F8086A28CF1D34383B308B0F7A7A4293583CC92728AE5 "单击放大")
     + 点击“新增成员”按钮：需要组织管理员权限，输入用户名，能够把该用户添加到组织中，成为组织成员。当组织成员添加后，成员用户将自动具有组织下所有包的维护者权限。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/30eEdWD0TD-UWv3klfu-PA/zh-cn_image_0000002821743459.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2EA5D9BBF1A8276B2420E4E9E06085B5A84FDC7D5A047499A15FA1B5E697C91 "单击放大")
     + 点击“删除”组织成员按钮：需要组织管理员权限。如果删除的成员是组织管理员，且没有其他组织管理员，则不允许删除，一个组织必须有至少一个组织管理员。当删除组织成员是普通成员时，如果当前用户对组织下的包具有维护者权限，权限将被删除；当删除的组织成员是组织管理员时，如果当前用户对组织下的包具有所有者权限，权限将被删除。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/6B5CvYCgTKmwMsS1HYr3aA/zh-cn_image_0000002821823473.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C798369225234448F3BBB53F146DEAD6B8CDB29A8C414F4E705156791D4A2E4 "单击放大")

3. 点击“编辑组织”按钮，需要组织管理员权限。进入编辑面板，可以修改组织的名称和描述，如果ohpm-repo内已经有该组织的包（组件数量不为0），则不允许修改名称：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/OzHVs0OURWKRxgXpkrLz7Q/zh-cn_image_0000002821823457.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=2067DB1BFF5C08E4CEBFD9FE06F0B0B0900F8FF63F52372D1D8940AB6504F5D5 "单击放大")
4. 点击“编辑组织管理员”按钮，进入组织管理员详情页面，需要管理员用户权限。能够查看组织的管理员列表，并且对组织管理员进行新增或删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/H_febsrKTHSu8ZSxU6_0UQ/zh-cn_image_0000002793023516.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B5317998830671B5C500102FB723748EDD24F5DD14103C47848568339D42CA7 "单击放大")

   * 点击“新增组织管理员”按钮，输入用户名将用户添加为组织管理员。当成功添加组织管理员后，当前用户将自动具有组织下所有包的所有者权限。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/xj_C2XaES4GcuP4qCqNdeg/zh-cn_image_0000002792863544.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0A277421A00479EFDFFE142359F843983F3DC7E08F73FC44E4DFD0CEEE0EED1 "单击放大")
   * 点击"删除"组织管理员按钮，当组织管理员只有一个时，则不能被删除，一个组织必须有至少一个组织管理员。如果当前用户对组织下的包具有所有者权限，权限将被删除。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/ko0LwXaPTjqXC0Rf0sy9uQ/zh-cn_image_0000002821823439.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=62DE32C9F93EFB50722DDE95D7ED7D1497977B9CC5A1F4DF2D8D35671B88653C "单击放大")
5. 点击“删除”组织按钮，如果ohpm-repo内已经有该组织的包（组件数量不为0），则不允许删除组织。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/nkIwjL9FTKGgg-uonGJniw/zh-cn_image_0000002821823453.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=94F7F5871FF002C8408929E6F5B77D716AF3AF8A801E8A68D2AE82EAEB1F821C "单击放大")
6. 点击搜索组织，组织搜索可以根据组织名称和组织管理员名称搜索。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/DiY6UN-BRjOh33Ivbhvg1Q/zh-cn_image_0000002821743463.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=C62451E1236F1F07B2EAA447F724F3C6459E092DF169337F0EA6D02A086864B8 "单击放大")
