---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-organization
title: 组织管理
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 组织管理
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:05+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:7ae525530781f0f22eed833a9afc6b17979360d5460e4a1ee99989c65f782426
---

在ohpm中包的命名格式为@<group>/<package\_name>或者<package\_name>。其中group是组织，package\_name是包名。当想要上传一个含有组织（例如@ohos/axios）的包时，在ohpm-repo中需要先创建出该组织（例如ohos）才能进行上传。在发布HAR/HSP包时，建议将组织名称包含在包名（package\_name）中，便于管理和识别三方库。

在ohpm-repo中，只有组织成员才能上传该组织的包，如果一个包没有组织，那么后续版本更新只能由该包的首个上传者上传。组织管理用于管理组织信息。

* 管理员用户的组织管理页面：可以查看所有组织的信息，编辑任何组织的管理员信息。此外，还能添加新组织、搜索现有组织，以及编辑和删除负责管理的组织。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/b_OEWKyVRCCn3TvSrfoqyA/zh-cn_image_0000002793023536.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B22B68B6CD86FD54A4C3F562522C4D4CB629B37BCAF8D2A2229AE740AC330FB "点击放大")

* 普通用户的组织管理页面：只能够看到当前用户所属组织的信息，能够查看和搜索组织，编辑和删除所管理的组织。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/1SQa2vW_SwqlhhWx7S9VgQ/zh-cn_image_0000002821743473.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=776DF84C2B4DDE926EF4143C8842F7A7F9AB94785FE147D2AEE1F293639A878A "点击放大")

1. 点击“新增”组织按钮，需要管理员用户权限，弹出添加新组织面板，可以新建一个组织，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/Hct7FG4sSkCcBIA8_e0xVg/zh-cn_image_0000002821823463.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=06BD2B0E3B781C38F1C19F5C35FB5D44AB3D63C1B6EC0C01F9351B0824597924 "点击放大")
2. 点击“详情”按钮，进入组织详情面板。包含描述、包、成员三个页签，其中描述页签是展示组织的基本信息；包页签展示该组织下仓库所上传的所有包信息；成员页签用于组织管理员对组织内成员的管理，可以输入用户名去添加成员或将成员移除出组织。
   * 描述：展示组织的基本信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/HoW3QcAVR2Wz3j098FScxQ/zh-cn_image_0000002792863532.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6F093ECC59986197A51240BC89C789598AF3AE9727C4E7B4C8D897CB8CB53FE "点击放大")
   * 包：展示该组织下仓库所上传的所有包信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/3vvK7bKITMS-nUODI1NrCA/zh-cn_image_0000002821823443.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB019DCA0BB5AA1C58EF2E22DA2DCA4035EE91398C7342C8C206E549DF9C536B "点击放大")
   * 成员：组织管理员对组织内成员的管理，可以输入用户名去添加一位成员进入组织和将成员移除出组织；组织成员只有查看组织成员列表权限。
     + 组织管理员页面：

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/PblEXKT0SPGegXZl9-B6sg/zh-cn_image_0000002821743455.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=319212B2306577601A2FCD446B64ED067623DE0C43CFB254D7C371314DFF3CDD "点击放大")

     + 组织成员页面：

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/Uc4XQLq8S3qJ2nR1x-F7pw/zh-cn_image_0000002821823449.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CF6E75F8D0891C5FC3CC32D02DFBF6F9B95433EB535050AC17312648309FB46 "点击放大")
     + 点击“新增成员”按钮：需要组织管理员权限，输入用户名，能够把该用户添加到组织中，成为组织成员。当组织成员添加后，成员用户将自动具有组织下所有包的维护者权限。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/nJfHvDvARhy7lznUHhdu9A/zh-cn_image_0000002821743459.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CBFDC4E265151C87AFF036312396DF700304C87B20C539D84B681D438047109 "点击放大")
     + 点击“删除”组织成员按钮：需要组织管理员权限。如果删除的成员是组织管理员，且没有其他组织管理员，则不允许删除，一个组织必须有至少一个组织管理员。当删除组织成员是普通成员时，如果当前用户对组织下的包具有维护者权限，权限将被删除；当删除的组织成员是组织管理员时，如果当前用户对组织下的包具有所有者权限，权限将被删除。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/jdOVPdzVQfOfZWSVQBF0qw/zh-cn_image_0000002821823473.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=60D648B1F5562B90D184A92D1B1CE1E740930A609373AE0DF021047E6FCB2C07 "点击放大")

3. 点击“编辑组织”按钮，需要组织管理员权限。进入编辑面板，可以修改组织的名称和描述，如果ohpm-repo内已经有该组织的包（组件数量不为0），则不允许修改名称：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/VKa-nmjrRuaR6awEfh2ZfQ/zh-cn_image_0000002821823457.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2B81F78F43C9AC67BAE32D60F2B9EC22D584230BB24F7EAB0B41F9541FB0723 "点击放大")
4. 点击“编辑组织管理员”按钮，进入组织管理员详情页面，需要管理员用户权限。能够查看组织的管理员列表，并且对组织管理员进行新增或删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/VnGRMUN3S1-eL7p0gnqhRw/zh-cn_image_0000002793023516.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=36E53E34C35FB684FAD5918ABB64EA7F91FB8C1FC2CE5305204353253FE55A8B "点击放大")

   * 点击“新增组织管理员”按钮，输入用户名将用户添加为组织管理员。当成功添加组织管理员后，当前用户将自动具有组织下所有包的所有者权限。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/9w-WBXbqQeKdP-L19Pfwig/zh-cn_image_0000002792863544.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=611BF766018E836E92EB8D0E7B2B21218B6F89E4F2EFAD6F9A46BAA21E4C148C "点击放大")
   * 点击"删除"组织管理员按钮，当组织管理员只有一个时，则不能被删除，一个组织必须有至少一个组织管理员。如果当前用户对组织下的包具有所有者权限，权限将被删除。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/Sd8fGU_GTj2Nx-JSMdRwpQ/zh-cn_image_0000002821823439.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=F785A06C709E0F61DA1AB38DD4359A171D210948B1176519CAEBBA7F1294254E "点击放大")
5. 点击“删除”组织按钮，如果ohpm-repo内已经有该组织的包（组件数量不为0），则不允许删除组织。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/aLTl40VnTwecmOXjE1wpbw/zh-cn_image_0000002821823453.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=837A9CA93BC0BB8C09F50501BC80EC015FBB39016352712750D7E5C1868906C9 "点击放大")
6. 点击搜索组织，组织搜索可以根据组织名称和组织管理员名称搜索。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/ycasBry4TQins8sbPvBtjg/zh-cn_image_0000002821743463.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F4B0AD4F25BB1ED20723389B37C7C59FE19A4C691C5D3B5D622FC32B29B8F6C "点击放大")
