---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-test-function
title: 测试函数
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 云函数 > 开发云函数 > 测试函数
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:31+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:315ea7c7af1a23ec6bc3add618986755f711992571d318c1a49d6bc1f89213cb
---

**说明** 

下文以函数latest版本为例介绍测试方法。如果需要测试函数的已发布版本，可在已发布版本详情页面选择“函数代码”页签，参考方式二进行测试。

函数创建后可以在HarmonyOS 开发者中心测试函数的代码运行是否正常。进入测试界面有两种方式：

* 方式一：函数列表中点击函数名称右侧“操作”列的“测试”，在右侧弹出的“测试函数”界面进行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/KiIbKLqmRm6JNURFitop5w/zh-cn_image_0000002797992668.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6D38FAF0CCE7FEC3111C9E797CF73DC1A3F357E90F2F54B30C8FAF2DF84B9D3)
* 方式二：

  1. 在函数列表中点击已创建的函数名称，进入函数详情页面。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/SPl_FNVRTc-tPH0aMazi6A/zh-cn_image_0000002826632535.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=35E308AC5AC4B12352FB0AC171C753B6078869A26825AF71A7909E2F0AB38C9B)
  2. 选择“函数代码”页签，点击“测试函数”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/6MHVIXyERQOoLb8CQkug1g/zh-cn_image_0000002826512595.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D1EF14884BB7A8BCDA3592A5659602DCBB89C5ECA49C816691ECDBDBF776B2D)
  3. 在右侧弹出的“测试函数”界面，使用默认测试事件、创建新测试事件或者使用已保存测试事件进行测试。

     + 使用默认测试事件：直接点击“测试”对函数进行测试。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/XYedH1rpS12o5pStT_CYJg/zh-cn_image_0000002798152600.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5A770012C7005574AAC837D512B1297DEF8BCC6C5D4C003BCD9612C624637F6)
     + 创建新测试事件：如果需要设置调用函数的请求消息体，可按照如下步骤配置测试参数，并可保存为测试事件方便后续继续使用。

       1. 在“事件”文本框中输入JSON格式的事件参数，点击“保存”。然后在“提示”弹出框中输入事件名称，配置完成后点击弹出框右下角的“确认”。

          **说明** 

          “事件”文本框内输入的JSON对象，对应的是触发器的event事件格式，会透传给函数。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/fTvMf80aTf6HOKEPw5Wofg/zh-cn_image_0000002797992670.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=58622F7DEBF59DCCD3A7EB174E9968FB265D19E1D69213899F9E5F8F14892082)
       2. 点击“测试”，函数处理事件并返回测试结果。
     + 使用已保存测试事件

       1. 在“测试函数”界面，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/mSxf-M3dQzSuOolO7x__fQ/zh-cn_image_0000002826632537.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=2337A926CD5C3AF9F15883DF7FC7D3EB1CCB13BA140F57E052FC6C77C7AF0710)展开已保存的测试事件列表，选择已配置的事件名称右侧的“加载”，然后点击“测试”，函数处理事件并返回测试结果。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/_-rOJ8otR_-H-aqm-2_-AA/zh-cn_image_0000002826512597.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=868FDA01570D23A2FBA979B0ED68C57506802EE23ADD010BA2BE42F99B1CD1FB)
       2. （可选）如果需要删除已添加的测试事件，可在测试事件列表中点击事件名称右侧的“删除”即可删除测试事件。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/wksNdNIOR3SBO-JEgZUwag/zh-cn_image_0000002798152602.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=540E13D62F8683E8FFDB7E6D603DA738120EA41ACE7AE8263B06E5047ABDE81F)
  4. 查看测试结果。

     + 执行结果：展示测试后获得的响应结果。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/vAdUmSADSZ2BNvDtU7u5gA/zh-cn_image_0000002797992672.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC8F5E92A1B91ECC8892EEEDA2B8DB1F14D84B63BBFC2F7FA1A14E3CEB5C1A85)
     + 运行日志：展示函数运行过程中，通过logger API打印的日志，支持输出debug级别及以上日志（以下仅为日志输出示例）。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/K2A2MPy6SHmkNid6eB_tSw/zh-cn_image_0000002826632539.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC157737CA5C76B07E3EE049EB0E02862D7273468439B5E829966D62CFE52BA0)
     + 执行摘要：展示该次测试请求相关信息。

       - 请求ID：该条测试请求的RequestID，在后台日志中体现为X-Trace-ID。
       - 持续时间：函数执行的端到端时间。
       - 执行版本：该次调用测试的具体函数版本。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/tL_ewz1oQu6uIhoKvp0oHA/zh-cn_image_0000002826512599.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=61909527FBBF6ED4742E3B9CC9DF6C49D413E184FFAA6093EB1AD9D4D4BB269D)
  5. “代码输入类型”为“在线编辑”的函数，测试过程中，如果需要修改函数入口文件代码，可直接在“函数代码”页签的代码编辑器中修改，然后点击页面底部的“提交”。当界面提示更新函数成功时，则可以点击“测试函数”对更改后的代码进行测试。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/s2qD-d7ZR8imMdnHQy2afA/zh-cn_image_0000002798152604.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE55FB0658498997D651E4CA4B8F6E5941B6580BB60B69BCD8C452F2987E298D)

     “代码输入类型”为“.zip文件”的函数，测试过程中，如果需要修改函数代码文件，可在本地修改且打包完成后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/cHLwGFTjTUK5gRmgLqZTMQ/zh-cn_image_0000002797992674.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAAFE54A920125A4A87FB28761BDEFF156EAC87518A08255D2876AA6AB2A0DD2)重新上传函数部署包，然后点击页面底部的“提交”。当界面提示更新函数成功时，则可以点击“测试函数”对更改后的代码进行测试。

     **说明** 

     如果代码更新量比较大，需要调整函数内存配置，可点击“内存配置”下拉框进行调整，然后再上传函数部署包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/TlHCKxA9TMiJEV8mpNmKbQ/zh-cn_image_0000002826632541.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=4939A8AEEFBF5ED3D7D0E62087A9D57B009F0D3662574493AC984CC098C6F3AD)
  6. 函数测试无误后，可在“函数代码”页签点击“导出函数”导出函数部署包。导出包以“函数名称+函数版本.zip”格式命名，可查看函数结构和文件内容。
