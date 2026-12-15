---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-organization
title: 组织管理
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 组织管理
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:36+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:cdb1d929c41e2764beec037400d46bb93259b44f20e0499835c3d7079652be68
---

在ohpm中包的命名格式为@<group>/<package\_name>或者<package\_name>。其中group是组织，package\_name是包名。当想要上传一个含有组织（例如@ohos/axios）的包时，在ohpm-repo中需要先创建出该组织（例如ohos）才能进行上传。在发布HAR/HSP包时，建议将组织名称包含在包名（package\_name）中，便于管理和识别三方库。

在ohpm-repo中，只有组织成员才能上传该组织的包，如果一个包没有组织，那么后续版本更新只能由该包的首个上传者上传。组织管理用于管理组织信息。

* 管理员用户的组织管理页面：可以查看所有组织的信息，编辑任何组织的管理员信息。此外，还能添加新组织、搜索现有组织，以及编辑和删除负责管理的组织。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/BZy2OPs8SvKnRdKM-8hR0A/zh-cn_image_0000002793023536.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EC521838075A5A191216F9CC27E23D38DB1ED9BD693BD563262E02DFC062481 "单击放大")

* 普通用户的组织管理页面：只能够看到当前用户所属组织的信息，能够查看和搜索组织，编辑和删除所管理的组织。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/8hLVxhwrScGMRyOIdfNsIQ/zh-cn_image_0000002821743473.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=93A3BC01BC179188708E246F969B5DCDC26E92DAAD0C2DA26A143966A947113A "单击放大")

1. 点击“新增”组织按钮，需要管理员用户权限，弹出添加新组织面板，可以新建一个组织，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/iVYz2kQBR3Kmq2PWOOdtcw/zh-cn_image_0000002821823463.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DA015A0D3933254E5D9E7E8170E32529C57FD5B67EE6D51E0FBAA98DAD3D5D0 "单击放大")
2. 点击“详情”按钮，进入组织详情面板。包含描述、包、成员三个页签，其中描述页签是展示组织的基本信息；包页签展示该组织下仓库所上传的所有包信息；成员页签用于组织管理员对组织内成员的管理，可以输入用户名去添加成员或将成员移除出组织。
   * 描述：展示组织的基本信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/xVPe0DCZQBmfzSa10TI6Ig/zh-cn_image_0000002792863532.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CEE66FF859599822625B195C93D11E78E6F666191E40C199FC87B9DC0C3FCF2 "单击放大")
   * 包：展示该组织下仓库所上传的所有包信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/DwpbtehtR3KJOwtDK_XHCw/zh-cn_image_0000002821823443.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=36CCE6702CA09A096EC051558291FCACC5794D43BF5B29D98EE2999835EB5D54 "单击放大")
   * 成员：组织管理员对组织内成员的管理，可以输入用户名去添加一位成员进入组织和将成员移除出组织；组织成员只有查看组织成员列表权限。
     + 组织管理员页面：

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/TbBNRmDqT-a3QA7N9EPY2w/zh-cn_image_0000002821743455.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF1AF84F80BD6A93B16DF6783E1C20671FC86E7DAB60D5DA591A1C5471476116 "单击放大")

     + 组织成员页面：

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/l7emvNIdScacIGPGQqHMzQ/zh-cn_image_0000002821823449.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=50EB8C2515B5A042955E61BF113AA8E85F388ECD70498E60AF86805B12AB4BCA "单击放大")
     + 点击“新增成员”按钮：需要组织管理员权限，输入用户名，能够把该用户添加到组织中，成为组织成员。当组织成员添加后，成员用户将自动具有组织下所有包的维护者权限。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/nYfjXyNdTjaYUdFKsyFfNA/zh-cn_image_0000002821743459.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=183EA08556246A040EC411EB12AF88C8B30A7A3700E18E9E2A8B3912EC29DF99 "单击放大")
     + 点击“删除”组织成员按钮：需要组织管理员权限。如果删除的成员是组织管理员，且没有其他组织管理员，则不允许删除，一个组织必须有至少一个组织管理员。当删除组织成员是普通成员时，如果当前用户对组织下的包具有维护者权限，权限将被删除；当删除的组织成员是组织管理员时，如果当前用户对组织下的包具有所有者权限，权限将被删除。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/9mtgP0LbSQim-lDfBuCwvg/zh-cn_image_0000002821823473.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=72917D68B6F9DB0390149AF260FD3FDFE73A2A01944843170FD4CFB12E72F4D8 "单击放大")

3. 点击“编辑组织”按钮，需要组织管理员权限。进入编辑面板，可以修改组织的名称和描述，如果ohpm-repo内已经有该组织的包（组件数量不为0），则不允许修改名称：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/gkExjMjPTG2U3HMGHtAQfw/zh-cn_image_0000002821823457.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F9250DCEDDB15B44DC86D19B83383995E631208B503C6067784942A1886E766 "单击放大")
4. 点击“编辑组织管理员”按钮，进入组织管理员详情页面，需要管理员用户权限。能够查看组织的管理员列表，并且对组织管理员进行新增或删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/RpDtr0iFRQ6Wn7genm0HOw/zh-cn_image_0000002793023516.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=99569A8399CE046C2FC68C9DD62C3B2470E2965E99E3657560922CFFF1325DBB "单击放大")

   * 点击“新增组织管理员”按钮，输入用户名将用户添加为组织管理员。当成功添加组织管理员后，当前用户将自动具有组织下所有包的所有者权限。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/GDcOsI07T8ObA2k_kD8NVg/zh-cn_image_0000002792863544.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=3675E217EB66D53580CA1957B6C015DD2298D8FC3086A063417728E8808CD851 "单击放大")
   * 点击"删除"组织管理员按钮，当组织管理员只有一个时，则不能被删除，一个组织必须有至少一个组织管理员。如果当前用户对组织下的包具有所有者权限，权限将被删除。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/QgX1apy6TJuOp4ZZr5VYpQ/zh-cn_image_0000002821823439.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=42C66C2058E1941E21864C95C5E945AC2ACB905A598EAECA4FF70346A9BEE32B "单击放大")
5. 点击“删除”组织按钮，如果ohpm-repo内已经有该组织的包（组件数量不为0），则不允许删除组织。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/Po_yye3mRcG-UmnHDHy1wA/zh-cn_image_0000002821823453.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=20DB1CDF3874F4CEE65FCB77AE609399F99CA39FC60E9B2E2BA7E11E2B0C3B5D "单击放大")
6. 点击搜索组织，组织搜索可以根据组织名称和组织管理员名称搜索。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/9mzr4fB5T-iuekFH14PPjQ/zh-cn_image_0000002821743463.png?HW-CC-KV=V1&HW-CC-Date=20261215T145836Z&HW-CC-Expire=31536000000&HW-CC-Sign=6327B9CC88CE06F4BFE6146C6E6AA4CAF5163CE6EBD9167117C9E9DB567638C9 "单击放大")
