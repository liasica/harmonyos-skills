---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/store-attribution-trigger-custom
title: 自定义转化事件
breadcrumb: 指南 > 应用服务 > AppGallery Kit（应用市场服务） > 应用归因服务 > 开发准备 > 管理转化事件 > 自定义转化事件
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:24+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:ef1f318399a08abee430d26bc7f49938342152b18fb4f265c27c76e548a3deb5
---

**开发者角色的合作伙伴在转化事件管理页面可以做如下操作**：

新增、修改、删除、查看自定义转化事件。

新增、修改、删除自定义转化事件时，相应的操作会被运营人员在后台审核通过或驳回，仅被审核通过的自定义转化事件才能生效。

## 新增

1. 在左侧点击转化事件管理菜单栏，进入自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/WD6OOYGoRSu7ih0Qx_Xajg/zh-cn_image_0000002812745904.png?HW-CC-KV=V1&HW-CC-Date=20261225T000024Z&HW-CC-Expire=31536000000&HW-CC-Sign=20CF9274FE48649C1704C7480E420F3891BAF4E47B266B422B277128F9115E56)
2. 点击右上角“新增”按钮，进入新增自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/3U4iEhtDQC2KPgxVtlnCLw/zh-cn_image_0000002840745749.png?HW-CC-KV=V1&HW-CC-Date=20261225T000024Z&HW-CC-Expire=31536000000&HW-CC-Sign=1352B5A8B79B18D54BAD07D378F20BE13F3D24C1872C2021B1E03B13C62D2BB9)
3. 填写“转化事件名称”、“转化事件编码”、“含义说明”信息，点击“确认”按钮后会生成一条状态是“新建待审核”的自定义转化事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/xX8YDcvDQ2S_zh2scEUnNg/zh-cn_image_0000002840625759.png?HW-CC-KV=V1&HW-CC-Date=20261225T000024Z&HW-CC-Expire=31536000000&HW-CC-Sign=E80704D3C11DE0CFCFF24D544FE419E130685E037B4E5F2078D1AAB9DFB2D36E)

**说明** 

* 转化事件编码范围只能为[501, 600]。
* 转化事件名称或转化事件编码不能重复。

## 修改

1. 点击处于已生效或者驳回状态的自定义转化事件列表右侧“编辑”按钮：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/9TX4WaOHRKGlN1QXM0VkfA/zh-cn_image_0000002812585902.png?HW-CC-KV=V1&HW-CC-Date=20261225T000024Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A1EC0FF9104953F4F16250188AB341BB8A891E6875890C3A366E55D3378484A)
2. 进入编辑页面，修改“转化事件名称”、“转化事件编码”、“含义说明”信息后点击“确认”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/xRAPvND8TQ6tK-FV3lxgJQ/zh-cn_image_0000002812745906.png?HW-CC-KV=V1&HW-CC-Date=20261225T000024Z&HW-CC-Expire=31536000000&HW-CC-Sign=9940DCBEB96ABF3A0EEB30388D92B71913EAE8DFA1C68DF7136415A4726F7857)
3. 修改后的数据状态为“修改待审核”或者“新建待审核”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/K__XzhnUQuaN7N6237mk0w/zh-cn_image_0000002840745751.png?HW-CC-KV=V1&HW-CC-Date=20261225T000024Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2BB24FA3DF7C73351E3025B0396F6A0C044AC5BB758E838D4CDEA8C1400A8F4)

“修改待审核”状态的自定义转化事件被审核通过后才能生效，如果被驳回，则维持修改之前的转化事件名称和转化事件编码值。

**说明** 

* 修改后的转化事件名称或转化事件编码不能与已生效或者审核中的转化事件名称或转化事件编码重复。
* 对驳回状态的自定义转化事件进行编辑修改，修改后的状态为“新建待审核”。

## 删除

点击列表右侧的“删除”按钮，并在弹出框中点击“确认”。

状态为“已驳回”的自定义转化事件可以直接删除。

状态为“生效”的自定义转化事件，点击“确认”后该条自定义转化事件的状态由“生效”变为“删除待审核”。

删除待审核的自定义转化事件需要审核人员审核通过后，才会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/IuXgruiDQPq3qmKZ_qHNAA/zh-cn_image_0000002840625761.png?HW-CC-KV=V1&HW-CC-Date=20261225T000024Z&HW-CC-Expire=31536000000&HW-CC-Sign=883221396644C32CD59E6ABA6811AC4D538AF3EE4CB030112247D2AD21C60940)

## 查看

点击左侧转化事件管理菜单栏，进入自定义转化事件页面查看自定义转化事件信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/IxNDeluaRi2K57sE0XrIfg/zh-cn_image_0000002812585904.png?HW-CC-KV=V1&HW-CC-Date=20261225T000024Z&HW-CC-Expire=31536000000&HW-CC-Sign=24B7E767157C0211154801498D74984AA93F063A4AAAF2983490A6EFB6BA64FC)
