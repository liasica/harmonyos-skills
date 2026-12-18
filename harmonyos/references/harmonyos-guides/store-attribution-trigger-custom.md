---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/store-attribution-trigger-custom
title: 自定义转化事件
breadcrumb: 指南 > 应用服务 > AppGallery Kit（应用市场服务） > 应用归因服务 > 开发准备 > 管理转化事件 > 自定义转化事件
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:30+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:e4daa14b286af1f76aa3ad5f431c97f9891c57b5084068db28798d7c5a526f50
---

**开发者角色的合作伙伴在转化事件管理页面可以做如下操作**：

新增、修改、删除、查看自定义转化事件。

新增、修改、删除自定义转化事件时，相应的操作会被运营人员在后台审核通过或驳回，仅被审核通过的自定义转化事件才能生效。

## 新增

1. 在左侧点击转化事件管理菜单栏，进入自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/5swktKysTMGnGizHGQ-5-A/zh-cn_image_0000002810524752.png?HW-CC-KV=V1&HW-CC-Date=20261218T232830Z&HW-CC-Expire=31536000000&HW-CC-Sign=020D6332D660F3FD067D77A617BABA61B009A1A3FE3BE7C4BA79A3B57F885555)
2. 点击右上角“新增”按钮，进入新增自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/AfxcEzTHQb6WK43Lzq5FWw/zh-cn_image_0000002838484685.png?HW-CC-KV=V1&HW-CC-Date=20261218T232830Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8AF9A3CAD71DC3B027474AC337C88AEFE991B262993FADC3E42E28A1382548C)
3. 填写“转化事件名称”、“转化事件编码”、“含义说明”信息，点击“确认”按钮后会生成一条状态是“新建待审核”的自定义转化事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/YBul7fPRSRSXOqKsWLDm3g/zh-cn_image_0000002810364758.png?HW-CC-KV=V1&HW-CC-Date=20261218T232830Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDF244BB14F88EFAC9C0351F0B79C3F5999EC5F10F7FAA92DCF845C26230654C)

**说明** 

* 转化事件编码范围只能为[501, 600]。
* 转化事件名称或转化事件编码不能重复。

## 修改

1. 点击处于已生效或者驳回状态的自定义转化事件列表右侧“编辑”按钮：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/eJvTrqAfS0qWXhPos-Ebnw/zh-cn_image_0000002838524655.png?HW-CC-KV=V1&HW-CC-Date=20261218T232830Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EAA348F2820EED0FA1CE82A80D77013FA3B27DF43876804CBA1191E5FD2ABFF)
2. 进入编辑页面，修改“转化事件名称”、“转化事件编码”、“含义说明”信息后点击“确认”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/Tx7iis5VRxGW-wdxSYsKWQ/zh-cn_image_0000002810524754.png?HW-CC-KV=V1&HW-CC-Date=20261218T232830Z&HW-CC-Expire=31536000000&HW-CC-Sign=517A78CD1D1A4B0925CDB2411BD08A3ED6D4A3C8BAFB27173B2E228462343CEB)
3. 修改后的数据状态为“修改待审核”或者“新建待审核”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/OjACgy5MSDu-rTLjLVMUPw/zh-cn_image_0000002838484687.png?HW-CC-KV=V1&HW-CC-Date=20261218T232830Z&HW-CC-Expire=31536000000&HW-CC-Sign=945AC4A98E8EF48C420FFD5429F49A7C0C4781DA3CC3E0B66A7D59C5491BE79A)

“修改待审核”状态的自定义转化事件被审核通过后才能生效，如果被驳回，则维持修改之前的转化事件名称和转化事件编码值。

**说明** 

* 修改后的转化事件名称或转化事件编码不能与已生效或者审核中的转化事件名称或转化事件编码重复。
* 对驳回状态的自定义转化事件进行编辑修改，修改后的状态为“新建待审核”。

## 删除

点击列表右侧的“删除”按钮，并在弹出框中点击“确认”。

状态为“已驳回”的自定义转化事件可以直接删除。

状态为“生效”的自定义转化事件，点击“确认”后该条自定义转化事件的状态由“生效”变为“删除待审核”。

删除待审核的自定义转化事件需要审核人员审核通过后，才会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/e3fG-U6nRuKI1lyppv1p9w/zh-cn_image_0000002810364760.png?HW-CC-KV=V1&HW-CC-Date=20261218T232830Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1B677BD35A9CA430A23B12069B070CB2441E9BAD1493A4F539DB3D4B0222ED6)

## 查看

点击左侧转化事件管理菜单栏，进入自定义转化事件页面查看自定义转化事件信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/VZO3jxrgT5y_VO9h0L6FAA/zh-cn_image_0000002838524657.png?HW-CC-KV=V1&HW-CC-Date=20261218T232830Z&HW-CC-Expire=31536000000&HW-CC-Sign=44CDE307A3FF7188E0D1A7CFDA3233960A4466F66CD909859C7B336801E5DEB7)
