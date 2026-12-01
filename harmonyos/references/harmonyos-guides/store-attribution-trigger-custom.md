---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/store-attribution-trigger-custom
title: 自定义转化事件
breadcrumb: 指南 > 应用服务 > AppGallery Kit（应用市场服务） > 应用归因服务 > 开发准备 > 管理转化事件 > 自定义转化事件
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:28+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:b8e6bbd8f4d9cf51805edd4431ab83931d0587f32378f3fd75c507e9bdc71300
---

**开发者角色的合作伙伴在转化事件管理页面可以做如下操作**：

新增、修改、删除、查看自定义转化事件。

新增、修改、删除自定义转化事件时，相应的操作会被运营人员在后台审核通过或驳回，仅被审核通过的自定义转化事件才能生效。

## 新增

1. 在左侧点击转化事件管理菜单栏，进入自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/fF9T2j8KRHSrUnMkDmlRmA/zh-cn_image_0000002798152528.png?HW-CC-KV=V1&HW-CC-Date=20261201T092028Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E5887F4A5119783BC00DFDF0E72178D5B8BFF08BA2E8C4BD7BF1CDA78D07CD1)
2. 点击右上角“新增”按钮，进入新增自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/Ren5e21pTci_2-Fi0JV3WQ/zh-cn_image_0000002797992598.png?HW-CC-KV=V1&HW-CC-Date=20261201T092028Z&HW-CC-Expire=31536000000&HW-CC-Sign=A56F937D44A3CEC6D2EB5E5BD93339AA3FBBA1D1E025272C8231A41DE2CC6BD0)
3. 填写“转化事件名称”、“转化事件编码”、“含义说明”信息，点击“确认”按钮后会生成一条状态是“新建待审核”的自定义转化事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/nuaBOJvQSuq7ECG93a55Vw/zh-cn_image_0000002826632465.png?HW-CC-KV=V1&HW-CC-Date=20261201T092028Z&HW-CC-Expire=31536000000&HW-CC-Sign=08CF8BA016F2A7267E0EB44772BBCB78FA85D016C1735D971852715CA020851B)

**说明** 

* 转化事件编码范围只能为[501, 600]。
* 转化事件名称或转化事件编码不能重复。

## 修改

1. 点击处于已生效或者驳回状态的自定义转化事件列表右侧“编辑”按钮：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/54bqQGS3QkeZtqUy0CAghw/zh-cn_image_0000002826512525.png?HW-CC-KV=V1&HW-CC-Date=20261201T092028Z&HW-CC-Expire=31536000000&HW-CC-Sign=D792830BDB34A69F01A29AF2AABFD66F2F80789B2AC7A20C4A99708EAB134B22)
2. 进入编辑页面，修改“转化事件名称”、“转化事件编码”、“含义说明”信息后点击“确认”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/XqnKGcp2SYyww_0jmk-lpg/zh-cn_image_0000002798152530.png?HW-CC-KV=V1&HW-CC-Date=20261201T092028Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EE605A537B4D28A6CFAECE11218912D4D178F79EA107C6AE2582CB7C11CEEB3)
3. 修改后的数据状态为“修改待审核”或者“新建待审核”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/Yl8rjo6USqal7ZLLpILqDA/zh-cn_image_0000002797992600.png?HW-CC-KV=V1&HW-CC-Date=20261201T092028Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DDD225E710F29915308966EAE9C3FD3F4C6CDCD9230E4B6E04247E42282A1D9)

“修改待审核”状态的自定义转化事件被审核通过后才能生效，如果被驳回，则维持修改之前的转化事件名称和转化事件编码值。

**说明** 

* 修改后的转化事件名称或转化事件编码不能与已生效或者审核中的转化事件名称或转化事件编码重复。
* 对驳回状态的自定义转化事件进行编辑修改，修改后的状态为“新建待审核”。

## 删除

点击列表右侧的“删除”按钮，并在弹出框中点击“确认”。

状态为“已驳回”的自定义转化事件可以直接删除。

状态为“生效”的自定义转化事件，点击“确认”后该条自定义转化事件的状态由“生效”变为“删除待审核”。

删除待审核的自定义转化事件需要审核人员审核通过后，才会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/YJaifAqkRGqMzWe9BEKHqw/zh-cn_image_0000002826632467.png?HW-CC-KV=V1&HW-CC-Date=20261201T092028Z&HW-CC-Expire=31536000000&HW-CC-Sign=B76EAEEB667F5CBA9A3439957CBAACB2609C4278467A10BF0A06ECE5F8CB7B42)

## 查看

点击左侧转化事件管理菜单栏，进入自定义转化事件页面查看自定义转化事件信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/Okfe-qAGSn2kLi4zFi9oQw/zh-cn_image_0000002826512527.png?HW-CC-KV=V1&HW-CC-Date=20261201T092028Z&HW-CC-Expire=31536000000&HW-CC-Sign=124D6606FF67A544FDE8E8EA23938F9C00CD30B01C2E403692105C1B979DE2F0)
