---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/store-attribution-trigger-custom
title: 自定义转化事件
breadcrumb: 指南 > 应用服务 > AppGallery Kit（应用市场服务） > 应用归因服务 > 开发准备 > 管理转化事件 > 自定义转化事件
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:35+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:c3392a65165df75ba09cfd2965e8ee31745b84dd466e72315d38cfea06cba52b
---

**开发者角色的合作伙伴在转化事件管理页面可以做如下操作**：

新增、修改、删除、查看自定义转化事件。

新增、修改、删除自定义转化事件时，相应的操作会被运营人员在后台审核通过或驳回，仅被审核通过的自定义转化事件才能生效。

## 新增

1. 在左侧点击转化事件管理菜单栏，进入自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/haw3hZbHSVC1pFMtvwILKQ/zh-cn_image_0000002801307958.png?HW-CC-KV=V1&HW-CC-Date=20261209T043835Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C0352917392606025650FC37D1FF8066912D8F3157851D18D663F473236B562)
2. 点击右上角“新增”按钮，进入新增自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/MiQxMbG2Qwe2OlnmUcgCKA/zh-cn_image_0000002801148016.png?HW-CC-KV=V1&HW-CC-Date=20261209T043835Z&HW-CC-Expire=31536000000&HW-CC-Sign=0692EEF361A7528455C1E17241C083D41E5EA13E869AEA0A136EF03270ECDFF0)
3. 填写“转化事件名称”、“转化事件编码”、“含义说明”信息，点击“确认”按钮后会生成一条状态是“新建待审核”的自定义转化事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/XiTjFyB8Qk-bmgH4z7hwpA/zh-cn_image_0000002829707871.png?HW-CC-KV=V1&HW-CC-Date=20261209T043835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8557AAD811147A9E5535B5404085F3B04BA8E4E5526E034DCCCF6DAAE0EB8FE)

**说明** 

* 转化事件编码范围只能为[501, 600]。
* 转化事件名称或转化事件编码不能重复。

## 修改

1. 点击处于已生效或者驳回状态的自定义转化事件列表右侧“编辑”按钮：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/7xDWVOfOTn2J9m14gVQiWg/zh-cn_image_0000002829747813.png?HW-CC-KV=V1&HW-CC-Date=20261209T043835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8610578F3F9A2C8D63980360D6138BC07BDD05FFE7A25E3E52311B975CA4B56E)
2. 进入编辑页面，修改“转化事件名称”、“转化事件编码”、“含义说明”信息后点击“确认”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/RoCgAVqOTs2xeEdaYuBOUQ/zh-cn_image_0000002801307960.png?HW-CC-KV=V1&HW-CC-Date=20261209T043835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3360795AC620CE71D60F5D277D4D2899DED31B02ABA8AC5D6C6E88D620EDF9C)
3. 修改后的数据状态为“修改待审核”或者“新建待审核”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/YMYm-nFKRpWr3EXrFePiBg/zh-cn_image_0000002801148018.png?HW-CC-KV=V1&HW-CC-Date=20261209T043835Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCBB5C7AA41E9D0E84A4CE4A1780EA9DB54B1A4D2E8191DBA34873A63E1F0F1E)

“修改待审核”状态的自定义转化事件被审核通过后才能生效，如果被驳回，则维持修改之前的转化事件名称和转化事件编码值。

**说明** 

* 修改后的转化事件名称或转化事件编码不能与已生效或者审核中的转化事件名称或转化事件编码重复。
* 对驳回状态的自定义转化事件进行编辑修改，修改后的状态为“新建待审核”。

## 删除

点击列表右侧的“删除”按钮，并在弹出框中点击“确认”。

状态为“已驳回”的自定义转化事件可以直接删除。

状态为“生效”的自定义转化事件，点击“确认”后该条自定义转化事件的状态由“生效”变为“删除待审核”。

删除待审核的自定义转化事件需要审核人员审核通过后，才会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/AZ2CBV7hSS-77tud6FE4Kg/zh-cn_image_0000002829707873.png?HW-CC-KV=V1&HW-CC-Date=20261209T043835Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DA8B438D8EE45F8E835024CEF35C70CECA18203ADDC33EF3BB050DF0023E9F4)

## 查看

点击左侧转化事件管理菜单栏，进入自定义转化事件页面查看自定义转化事件信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/jlAOUUxRSM6QnRogP-yVbA/zh-cn_image_0000002829747815.png?HW-CC-KV=V1&HW-CC-Date=20261209T043835Z&HW-CC-Expire=31536000000&HW-CC-Sign=334D617182D6A5B90B51FB62E6A8A41948DAC158C9EC422BB4F0D09FB24E3527)
