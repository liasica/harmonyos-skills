---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/store-attribution-trigger-custom
title: 自定义转化事件
breadcrumb: 指南 > 应用服务 > AppGallery Kit（应用市场服务） > 应用归因服务 > 开发准备 > 管理转化事件 > 自定义转化事件
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:04+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:40b92b477187b151655c1fff78a52c8e64467cb6f783c6c317ff731fae353416
---

**开发者角色的合作伙伴在转化事件管理页面可以做如下操作**：

新增、修改、删除、查看自定义转化事件。

新增、修改、删除自定义转化事件时，相应的操作会被运营人员在后台审核通过或驳回，仅被审核通过的自定义转化事件才能生效。

## 新增

1. 在左侧点击转化事件管理菜单栏，进入自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/HU26hqznTq2mpASdQ6LEkg/zh-cn_image_0000002834465969.png?HW-CC-KV=V1&HW-CC-Date=20261215T145804Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4A5F9D2C1798B8C025AB8203CC7DF7D55E45D9ACDCFC95504BEEA59C19E92D0)
2. 点击右上角“新增”按钮，进入新增自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/goaOJbAtRwCRrqcH6ujFYQ/zh-cn_image_0000002806146218.png?HW-CC-KV=V1&HW-CC-Date=20261215T145804Z&HW-CC-Expire=31536000000&HW-CC-Sign=33D24C9F004C57080CD705D002077E7E0B4505089DEFC87CDEF347461B93E119)
3. 填写“转化事件名称”、“转化事件编码”、“含义说明”信息，点击“确认”按钮后会生成一条状态是“新建待审核”的自定义转化事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/BvwtQUzgSLyTrwnm8E_Rjg/zh-cn_image_0000002834385977.png?HW-CC-KV=V1&HW-CC-Date=20261215T145804Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B4BE76FE81B361C33CC781DD73295561F1C12935F7F7EE9F849B9F64A73ABBC)

**说明** 

* 转化事件编码范围只能为[501, 600]。
* 转化事件名称或转化事件编码不能重复。

## 修改

1. 点击处于已生效或者驳回状态的自定义转化事件列表右侧“编辑”按钮：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/wc02g8vQSFGPUnmLmRv1_g/zh-cn_image_0000002805986290.png?HW-CC-KV=V1&HW-CC-Date=20261215T145804Z&HW-CC-Expire=31536000000&HW-CC-Sign=F85EC26BAB26012CE67B28C8E29E721DC4290744D5C736929A3F56068EC6ED9A)
2. 进入编辑页面，修改“转化事件名称”、“转化事件编码”、“含义说明”信息后点击“确认”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/KT3_zMcTQpWQR0tGCMqmMA/zh-cn_image_0000002834465971.png?HW-CC-KV=V1&HW-CC-Date=20261215T145804Z&HW-CC-Expire=31536000000&HW-CC-Sign=913DD2E30453449C1C911C8161803D6D029EA07F8F2B493F6F4AD349A205557C)
3. 修改后的数据状态为“修改待审核”或者“新建待审核”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/7jSveDp7SmKCOk4wrlCPaA/zh-cn_image_0000002806146220.png?HW-CC-KV=V1&HW-CC-Date=20261215T145804Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A9C01D906EDDD426761FDD09FFF4C2627498393D925A86A79752F51B16B1E53)

“修改待审核”状态的自定义转化事件被审核通过后才能生效，如果被驳回，则维持修改之前的转化事件名称和转化事件编码值。

**说明** 

* 修改后的转化事件名称或转化事件编码不能与已生效或者审核中的转化事件名称或转化事件编码重复。
* 对驳回状态的自定义转化事件进行编辑修改，修改后的状态为“新建待审核”。

## 删除

点击列表右侧的“删除”按钮，并在弹出框中点击“确认”。

状态为“已驳回”的自定义转化事件可以直接删除。

状态为“生效”的自定义转化事件，点击“确认”后该条自定义转化事件的状态由“生效”变为“删除待审核”。

删除待审核的自定义转化事件需要审核人员审核通过后，才会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/y2cnfCEORbGAwqh7UxUBnA/zh-cn_image_0000002834385979.png?HW-CC-KV=V1&HW-CC-Date=20261215T145804Z&HW-CC-Expire=31536000000&HW-CC-Sign=30970C0B906D4E371867B4B3E194AC6C14C91CE4B9F1DCDDF626B094B750F6D1)

## 查看

点击左侧转化事件管理菜单栏，进入自定义转化事件页面查看自定义转化事件信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/qalEMEgTR02a4ZbiTwsRWg/zh-cn_image_0000002805986292.png?HW-CC-KV=V1&HW-CC-Date=20261215T145804Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAA0BAC23F8F275FCE6D45BFB2D7011350A8EBE239E34293540104C41E9D2067)
