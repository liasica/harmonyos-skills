---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-test-function
title: 测试函数
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 云函数 > 开发云函数 > 测试函数
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:26+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:9c2119cde4ae87740e5f705a3907f298f5df7767df44b1d49eb11e5be307d5aa
---

**说明** 

下文以函数latest版本为例介绍测试方法。如果需要测试函数的已发布版本，可在已发布版本详情页面选择“函数代码”页签，参考方式二进行测试。

函数创建后可以在HarmonyOS 开发者中心测试函数的代码运行是否正常。进入测试界面有两种方式：

* 方式一：函数列表中点击函数名称右侧“操作”列的“测试”，在右侧弹出的“测试函数”界面进行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/9XfyUCOLS-etrYVIQd4_Uw/zh-cn_image_0000002840745819.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=C879BA69F1F25C946A9BD0E53A1149C79311A5E2BDBC73E8A65FFFA1B48F5B41)
* 方式二：

  1. 在函数列表中点击已创建的函数名称，进入函数详情页面。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/F7jYp_EXSDGSQavczFohtg/zh-cn_image_0000002840625829.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D8B80E637E54D9FA50DDE6F80610F6DE117E741F6DCF1BB6AA57123BBD34C01)
  2. 选择“函数代码”页签，点击“测试函数”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/83OrqiJPTSqX6EwPq2lC9A/zh-cn_image_0000002812585974.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=27DC34DFB6ECFCDA440179F19B3D3B39EF7F53E4E60A10F0BCB5D594697F0DC7)
  3. 在右侧弹出的“测试函数”界面，使用默认测试事件、创建新测试事件或者使用已保存测试事件进行测试。

     + 使用默认测试事件：直接点击“测试”对函数进行测试。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/Qil12Q-NTIy3q9s-2Xy4aA/zh-cn_image_0000002812745978.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=1630B5AC54221E94B003323B503F23E8E6A8B78ACC0787DDAE3DF6BD3D465970)
     + 创建新测试事件：如果需要设置调用函数的请求消息体，可按照如下步骤配置测试参数，并可保存为测试事件方便后续继续使用。

       1. 在“事件”文本框中输入JSON格式的事件参数，点击“保存”。然后在“提示”弹出框中输入事件名称，配置完成后点击弹出框右下角的“确认”。

          **说明** 

          “事件”文本框内输入的JSON对象，对应的是触发器的event事件格式，会透传给函数。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/2aNagHhkRYGkuRClKVUr2w/zh-cn_image_0000002840745821.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCED9B7FAFF1D4E8F322E5BD3B14253C7BFD389EBD400C487AB52FB5A5C59D7B)
       2. 点击“测试”，函数处理事件并返回测试结果。
     + 使用已保存测试事件

       1. 在“测试函数”界面，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/LWgyMFrsTH-wpxHDXUlCFQ/zh-cn_image_0000002840625831.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=61A1213EB2798736173E40690C1980561293C636EB5F08C1C84D2FE13184B061)展开已保存的测试事件列表，选择已配置的事件名称右侧的“加载”，然后点击“测试”，函数处理事件并返回测试结果。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/Gv0E9e1fR5OJ4d00UdLXPw/zh-cn_image_0000002812585976.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F986506F25F8916A91DD74373E444882B40A6C0F8006639B85E2019FD5B91CE)
       2. （可选）如果需要删除已添加的测试事件，可在测试事件列表中点击事件名称右侧的“删除”即可删除测试事件。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/xZQREhrkREqXDrPid5gu6Q/zh-cn_image_0000002812745980.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=114337E05E385D0087546E93E6974E21FC7561759A93F0DFBA32AED2C4E6CFCB)
  4. 查看测试结果。

     + 执行结果：展示测试后获得的响应结果。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/5WSF1f5STEu-I7eRhjtbww/zh-cn_image_0000002840745823.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=F58F32EF23EA1EF6C46912B6DE78109FBC592CCFE0EAE70F69DB89D2F70CF90C)
     + 运行日志：展示函数运行过程中，通过logger API打印的日志，支持输出debug级别及以上日志（以下仅为日志输出示例）。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/zFDEz5srR0m86vW5FQ6obg/zh-cn_image_0000002840625833.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=B972BCE037F94F90BFB51620ED94E3C2A554833E7AFE899B60C945A57CEE7137)
     + 执行摘要：展示该次测试请求相关信息。

       - 请求ID：该条测试请求的RequestID，在后台日志中体现为X-Trace-ID。
       - 持续时间：函数执行的端到端时间。
       - 执行版本：该次调用测试的具体函数版本。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/8rrUPQwRSSS81AcsRlM-nA/zh-cn_image_0000002812585978.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4D34498B1F79438A8F6D90D6553E90E28109CDBD3A38BD00BA8B76DD6865F3D)
  5. “代码输入类型”为“在线编辑”的函数，测试过程中，如果需要修改函数入口文件代码，可直接在“函数代码”页签的代码编辑器中修改，然后点击页面底部的“提交”。当界面提示更新函数成功时，则可以点击“测试函数”对更改后的代码进行测试。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/HxwB1XmIRqSvf4F1d5AH6A/zh-cn_image_0000002812745982.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EA272E2D9570D9B6FDCA597755DEB2C90A752AB8262E966DFD3FACC14B2472D)

     “代码输入类型”为“.zip文件”的函数，测试过程中，如果需要修改函数代码文件，可在本地修改且打包完成后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/V47rCRLKQ024H8E-aCZe2w/zh-cn_image_0000002840745825.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FA64A1F82BFD1DC1886058B595EF6E63E914657AE239DEA2FB3ED009ED9F9BE)重新上传函数部署包，然后点击页面底部的“提交”。当界面提示更新函数成功时，则可以点击“测试函数”对更改后的代码进行测试。

     **说明** 

     如果代码更新量比较大，需要调整函数内存配置，可点击“内存配置”下拉框进行调整，然后再上传函数部署包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/yG401tUNRk-4mKG0sfxMtA/zh-cn_image_0000002840625835.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=2222EE2874CB0E5732FC0A68B0229FBAFEE8DF323527854332992932AA29D854)
  6. 函数测试无误后，可在“函数代码”页签点击“导出函数”导出函数部署包。导出包以“函数名称+函数版本.zip”格式命名，可查看函数结构和文件内容。
