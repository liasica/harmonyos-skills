---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-test-function
title: 测试函数
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 云函数 > 开发云函数 > 测试函数
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:53+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:15871337f5026a467aa5a2d070d2ba57d8c735882d8b73bce34714fdfafa58c9
---

**说明** 

下文以函数latest版本为例介绍测试方法。如果需要测试函数的已发布版本，可在已发布版本详情页面选择“函数代码”页签，参考方式二进行测试。

函数创建后可以在HarmonyOS 开发者中心测试函数的代码运行是否正常。进入测试界面有两种方式：

* 方式一：函数列表中点击函数名称右侧“操作”列的“测试”，在右侧弹出的“测试函数”界面进行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/jciZRlmpTmmURGdJLwH8Ug/zh-cn_image_0000002815578954.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0D0B78151ABF9541983C884409C3C26945DC4357256C5448EA80F10E6AFCB85)
* 方式二：

  1. 在函数列表中点击已创建的函数名称，进入函数详情页面。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/_DG_aJmgQOe-M3z0WqCR9Q/zh-cn_image_0000002843858697.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=40BF94D1907B9D87D9AD74F24700AC98BF43758728A9D5E1A64ECAF01C045D26)
  2. 选择“函数代码”页签，点击“测试函数”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/QNs0NpQ5R620VgvIEdkaDQ/zh-cn_image_0000002843778717.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=00DBE9C87364CC4335C3B0353BDF9B96E4589D1145828B9DD3E3ACF66C712A9F)
  3. 在右侧弹出的“测试函数”界面，使用默认测试事件、创建新测试事件或者使用已保存测试事件进行测试。

     + 使用默认测试事件：直接点击“测试”对函数进行测试。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/NA1VQYU8SV-j908JTeCczA/zh-cn_image_0000002815738926.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B6DBFFEA7D49AA62564E8FA50BD86AC209A9FED08A72582398D750DE8F94B96)
     + 创建新测试事件：如果需要设置调用函数的请求消息体，可按照如下步骤配置测试参数，并可保存为测试事件方便后续继续使用。

       1. 在“事件”文本框中输入JSON格式的事件参数，点击“保存”。然后在“提示”弹出框中输入事件名称，配置完成后点击弹出框右下角的“确认”。

          **说明** 

          “事件”文本框内输入的JSON对象，对应的是触发器的event事件格式，会透传给函数。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/AfneUKOhRdmKQ-fqaP1pAg/zh-cn_image_0000002815578956.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=70568EA1A5F2CAC3985BF31BED04B52E903F2130DE3E636994077614E835C86A)
       2. 点击“测试”，函数处理事件并返回测试结果。
     + 使用已保存测试事件

       1. 在“测试函数”界面，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/ib83_yjnSzysobKbWs2xXg/zh-cn_image_0000002843858699.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF39E3F54ADA2CCD6A0D4646E81108F70D03C98938EA4CB7A6F538F51E8AE9BF)展开已保存的测试事件列表，选择已配置的事件名称右侧的“加载”，然后点击“测试”，函数处理事件并返回测试结果。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/BLuVP-Q4T1GylU4I8QorXQ/zh-cn_image_0000002843778719.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=F84DF2A248E7275AC7D690CC1FF6DBCD7A387B71609AB82D0CC56050BC83CA92)
       2. （可选）如果需要删除已添加的测试事件，可在测试事件列表中点击事件名称右侧的“删除”即可删除测试事件。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/0xILa-KnQuOGLfMi105N3Q/zh-cn_image_0000002815738928.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CB9365AC924302CFA4975B121F4A6D6299EE5A2E5A70856DEFBEECE322B518B)
  4. 查看测试结果。

     + 执行结果：展示测试后获得的响应结果。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/Oz971dTtSHy2X0nUlj2m2w/zh-cn_image_0000002815578958.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B63B18334324F613F5ADC8CA5DD7790F364CF71E466443CB9DF61469D1AD271)
     + 运行日志：展示函数运行过程中，通过logger API打印的日志，支持输出debug级别及以上日志（以下仅为日志输出示例）。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/HGv4xGsEQAW1q6k9gDK2ng/zh-cn_image_0000002843858701.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7FA9C6D3BC89B173124A33F61A84A3BA00849B87EBE94089BDF6F2C671EBC73)
     + 执行摘要：展示该次测试请求相关信息。

       - 请求ID：该条测试请求的RequestID，在后台日志中体现为X-Trace-ID。
       - 持续时间：函数执行的端到端时间。
       - 执行版本：该次调用测试的具体函数版本。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/trXbgILGTIq88DJPhqhXPg/zh-cn_image_0000002843778721.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1824BB54F240588185B2487F6A89BDA00EC6639F33829F3C725945B57CE2D57)
  5. “代码输入类型”为“在线编辑”的函数，测试过程中，如果需要修改函数入口文件代码，可直接在“函数代码”页签的代码编辑器中修改，然后点击页面底部的“提交”。当界面提示更新函数成功时，则可以点击“测试函数”对更改后的代码进行测试。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/a_lr8tB-QP2f7bz60tcfoQ/zh-cn_image_0000002815738930.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=1902FF2AC6AFDD2B85C694B84D4888DE303F15704B5908E3159D65766A295A5D)

     “代码输入类型”为“.zip文件”的函数，测试过程中，如果需要修改函数代码文件，可在本地修改且打包完成后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/oElD1fzYQB2M0Ja7uYg02w/zh-cn_image_0000002815578960.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB3C74C4AE32744CADB7678F31EECDCC46B0867808D18C17BFC4FFCB971DF4B6)重新上传函数部署包，然后点击页面底部的“提交”。当界面提示更新函数成功时，则可以点击“测试函数”对更改后的代码进行测试。

     **说明** 

     如果代码更新量比较大，需要调整函数内存配置，可点击“内存配置”下拉框进行调整，然后再上传函数部署包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/6swkUgS0SEKOjWnKRH-jLg/zh-cn_image_0000002843858703.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=26B3175964F14966241F23DBCED52E3106FB6DD080C7A5B50A533FF99B5AF159)
  6. 函数测试无误后，可在“函数代码”页签点击“导出函数”导出函数部署包。导出包以“函数名称+函数版本.zip”格式命名，可查看函数结构和文件内容。
