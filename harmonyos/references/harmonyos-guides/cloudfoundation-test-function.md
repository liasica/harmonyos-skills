---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-test-function
title: 测试函数
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 云函数 > 开发云函数 > 测试函数
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:37+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:c6d3ae2656d727faf135030768b902e2cb4bcae27425ec6127319e3432663055
---

**说明** 

下文以函数latest版本为例介绍测试方法。如果需要测试函数的已发布版本，可在已发布版本详情页面选择“函数代码”页签，参考方式二进行测试。

函数创建后可以在HarmonyOS 开发者中心测试函数的代码运行是否正常。进入测试界面有两种方式：

* 方式一：函数列表中点击函数名称右侧“操作”列的“测试”，在右侧弹出的“测试函数”界面进行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/rQRmLHWqTgadKdxIon9FSg/zh-cn_image_0000002801148086.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5061B08205EC06343958F6E5B8A5AD31F05CF25182070074E7D8D0FAB22A578)
* 方式二：

  1. 在函数列表中点击已创建的函数名称，进入函数详情页面。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/l8s8xxNWS6yGNyJGEvqqfw/zh-cn_image_0000002829707941.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B0B51B5562537DBC4C4EC3173D637F0B7CB0ADF022AFD6E7DFC85242514930C)
  2. 选择“函数代码”页签，点击“测试函数”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/i4ahr7UaQkmi6fYP5XYV6A/zh-cn_image_0000002829747883.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8FD46080396455299D8E4C9B3C44CD7124D57EF589E1CE1526824F28355DE94)
  3. 在右侧弹出的“测试函数”界面，使用默认测试事件、创建新测试事件或者使用已保存测试事件进行测试。

     + 使用默认测试事件：直接点击“测试”对函数进行测试。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/nsPN5AORSVSPaExbjrlksg/zh-cn_image_0000002801308030.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=899065B7D6787A69926C3749CD67067FC7F72D35BF924757626503C34CC9CE9E)
     + 创建新测试事件：如果需要设置调用函数的请求消息体，可按照如下步骤配置测试参数，并可保存为测试事件方便后续继续使用。

       1. 在“事件”文本框中输入JSON格式的事件参数，点击“保存”。然后在“提示”弹出框中输入事件名称，配置完成后点击弹出框右下角的“确认”。

          **说明** 

          “事件”文本框内输入的JSON对象，对应的是触发器的event事件格式，会透传给函数。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/9WFp2jMST-659zK1u0zB2g/zh-cn_image_0000002801148088.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=9031C50CFD6F2A95C5F90F035032D2631278932FF430DB7311A427F6F9FF1093)
       2. 点击“测试”，函数处理事件并返回测试结果。
     + 使用已保存测试事件

       1. 在“测试函数”界面，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/3MgSfr8NQwGtFi8oU3U9Rw/zh-cn_image_0000002829707943.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EAE20BBAE72656B1402916CEFA23BE7A6EA4EF98CB1DD23004ED849D6E7E918)展开已保存的测试事件列表，选择已配置的事件名称右侧的“加载”，然后点击“测试”，函数处理事件并返回测试结果。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/WTIswx5sSj6Gg7GEpuUm9A/zh-cn_image_0000002829747885.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6862D7D387A5827F32F47DED7C1558E3E7F5951D6A4D8D23DB7E069FD081E59)
       2. （可选）如果需要删除已添加的测试事件，可在测试事件列表中点击事件名称右侧的“删除”即可删除测试事件。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/Gx9-f3mnQ6qBQuK0vpFbxg/zh-cn_image_0000002801308032.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAE795F99272911C56B9F0A7DDECD711389276FF28B44780328FD613BD256F95)
  4. 查看测试结果。

     + 执行结果：展示测试后获得的响应结果。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/h3IFwNutTXyyG_PIpc-Z5g/zh-cn_image_0000002801148090.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=8269D29519A99BE9822A2575742616899F1821A7D62584487F568473F5711F9D)
     + 运行日志：展示函数运行过程中，通过logger API打印的日志，支持输出debug级别及以上日志（以下仅为日志输出示例）。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/0cOvAHe6SIyEiqI2yUDvLA/zh-cn_image_0000002829707945.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D79251A91E1480E724185241D906D267F3DC2BE58FE6AFFBEEC1E18EB001871)
     + 执行摘要：展示该次测试请求相关信息。

       - 请求ID：该条测试请求的RequestID，在后台日志中体现为X-Trace-ID。
       - 持续时间：函数执行的端到端时间。
       - 执行版本：该次调用测试的具体函数版本。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/n0IxgUg9QrmFHrsyydsPfw/zh-cn_image_0000002829747887.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A7D3104E3C42AECFA658842612D5FA1D4E7B0AFE3CBB20E362239D8684820E2)
  5. “代码输入类型”为“在线编辑”的函数，测试过程中，如果需要修改函数入口文件代码，可直接在“函数代码”页签的代码编辑器中修改，然后点击页面底部的“提交”。当界面提示更新函数成功时，则可以点击“测试函数”对更改后的代码进行测试。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/0IMTcS3iQo6Toy_SZn-yXQ/zh-cn_image_0000002801308034.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=94DB256E3924F10CC79269D15D36DE9E4543895E15B0E755EEF33CA7853419C4)

     “代码输入类型”为“.zip文件”的函数，测试过程中，如果需要修改函数代码文件，可在本地修改且打包完成后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/1RiQ4rXqQx6VR0Aq2DwKxg/zh-cn_image_0000002801148092.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=56C54FB755191745E3C1CCB91670F7B01C07E0A93DF017C7496D269D80338E48)重新上传函数部署包，然后点击页面底部的“提交”。当界面提示更新函数成功时，则可以点击“测试函数”对更改后的代码进行测试。

     **说明** 

     如果代码更新量比较大，需要调整函数内存配置，可点击“内存配置”下拉框进行调整，然后再上传函数部署包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/GusyWNOZQimuR66kd7EdmA/zh-cn_image_0000002829707947.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=22E972A1055ABD870D1F87FF0FA712DAB9704CDB6052A4E8C9FD8F6A2919357F)
  6. 函数测试无误后，可在“函数代码”页签点击“导出函数”导出函数部署包。导出包以“函数名称+函数版本.zip”格式命名，可查看函数结构和文件内容。
