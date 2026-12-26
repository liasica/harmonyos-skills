---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/store-attribution-trigger-custom
title: 自定义转化事件
breadcrumb: 指南 > 应用服务 > AppGallery Kit（应用市场服务） > 应用归因服务 > 开发准备 > 管理转化事件 > 自定义转化事件
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:51+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:a909f1fc9ac0d5c60400150e4afe68d2f3e3e41f4b604db998e79a2b2ff33c37
---

**开发者角色的合作伙伴在转化事件管理页面可以做如下操作**：

新增、修改、删除、查看自定义转化事件。

新增、修改、删除自定义转化事件时，相应的操作会被运营人员在后台审核通过或驳回，仅被审核通过的自定义转化事件才能生效。

## 新增

1. 在左侧点击转化事件管理菜单栏，进入自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/Qnq9FT1DT2a5-yv0rN-sWA/zh-cn_image_0000002815738854.png?HW-CC-KV=V1&HW-CC-Date=20261226T232851Z&HW-CC-Expire=31536000000&HW-CC-Sign=81E7639D96B019384B2589AC76A7C84A303A1C77C676BA847DC0AE1ED9FDE090)
2. 点击右上角“新增”按钮，进入新增自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/vbTmF9RcRpe9CpDtOkcr-A/zh-cn_image_0000002815578884.png?HW-CC-KV=V1&HW-CC-Date=20261226T232851Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3E6C269A4DC85F442156ACAA100E4F288DF93329036C93905C98391E34C7C68)
3. 填写“转化事件名称”、“转化事件编码”、“含义说明”信息，点击“确认”按钮后会生成一条状态是“新建待审核”的自定义转化事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/DXBMJzm1Rfa2t_WUKAqZRw/zh-cn_image_0000002843858627.png?HW-CC-KV=V1&HW-CC-Date=20261226T232851Z&HW-CC-Expire=31536000000&HW-CC-Sign=891C4691BA8D6D73F0B53050B314D33A8B26AE87DF291502F9FE470184828795)

**说明** 

* 转化事件编码范围只能为[501, 600]。
* 转化事件名称或转化事件编码不能重复。

## 修改

1. 点击处于已生效或者驳回状态的自定义转化事件列表右侧“编辑”按钮：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/NjmWG1PJSguvWjPIln3M9Q/zh-cn_image_0000002843778647.png?HW-CC-KV=V1&HW-CC-Date=20261226T232851Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D7C42F5B94CBAEC8EB57098D64E75A4C3FE6DD41E040A93CA8443A7B2E4F7BA)
2. 进入编辑页面，修改“转化事件名称”、“转化事件编码”、“含义说明”信息后点击“确认”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/Fw_mIwD8TCeYbphd5-PhXw/zh-cn_image_0000002815738856.png?HW-CC-KV=V1&HW-CC-Date=20261226T232851Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC1DD624EEFA617D32FB3A0609A279C20D15BC5CFE21C38ADC239E97A65B5EC3)
3. 修改后的数据状态为“修改待审核”或者“新建待审核”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/qd1E8IgNT3WVBl3GN1-peA/zh-cn_image_0000002815578886.png?HW-CC-KV=V1&HW-CC-Date=20261226T232851Z&HW-CC-Expire=31536000000&HW-CC-Sign=72BE82E922B1A431ADD11DA7F9D80A697DB726DD23298DD9D533BD502BDF6FD0)

“修改待审核”状态的自定义转化事件被审核通过后才能生效，如果被驳回，则维持修改之前的转化事件名称和转化事件编码值。

**说明** 

* 修改后的转化事件名称或转化事件编码不能与已生效或者审核中的转化事件名称或转化事件编码重复。
* 对驳回状态的自定义转化事件进行编辑修改，修改后的状态为“新建待审核”。

## 删除

点击列表右侧的“删除”按钮，并在弹出框中点击“确认”。

状态为“已驳回”的自定义转化事件可以直接删除。

状态为“生效”的自定义转化事件，点击“确认”后该条自定义转化事件的状态由“生效”变为“删除待审核”。

删除待审核的自定义转化事件需要审核人员审核通过后，才会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/uDVgc3QWS8a7BSLRtimcBw/zh-cn_image_0000002843858629.png?HW-CC-KV=V1&HW-CC-Date=20261226T232851Z&HW-CC-Expire=31536000000&HW-CC-Sign=66ECC00FC2BAC20A9490B3C71C7171FCE8755B63FA731D1EABBC675EE6581728)

## 查看

点击左侧转化事件管理菜单栏，进入自定义转化事件页面查看自定义转化事件信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/9dprSv-DQ5CwKj30bn66ww/zh-cn_image_0000002843778649.png?HW-CC-KV=V1&HW-CC-Date=20261226T232851Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9CF327BDBAA116E6D0E8663958C984EEAE8795D727F3BF863813931BF01600C)
