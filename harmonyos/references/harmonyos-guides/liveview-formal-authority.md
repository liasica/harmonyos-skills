---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/liveview-formal-authority
title: 申请实况窗正式权限
breadcrumb: 指南 > 应用服务 > Live View Kit（实况窗服务） > 开发准备 > 申请实况窗正式权限
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:34+08:00
doc_updated_at: 2026-10-30
content_hash: sha256:e3f25771e43d8c4ae6641afbf690ed4aaa6741845e0dfce736f04d6d31993233
---

当开发者已对调测设备的实况窗业务进行了充分的[联调测试](liveview-joint-commission-test.md)，确认设计方案和功能体验均符合[《实况窗设计规范》](liveview-design-formula.md)，可提交申请正式权限。提交后实况窗将对开发者的方案设计、功能体验进行评审与验收。开发者将会在7个工作日内收到评审结果。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/dhHSvLnmR6qrimtS7hQu0w/zh-cn_image_0000002840625953.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=852F7EDFCBB6251B78769F7B443BD78791BA02764EB30E9C02294C8EE5410626)
2. 在项目列表中找到需要开通实况窗的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/jrNCszhVTNKgNhpHa6jDpA/zh-cn_image_0000002812586098.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=01EE8FDF4ACDFC4B4168A12347358F5A0CD2FF03A9DC32D22990434DF975ED2A)
3. 通过“增长 > 推送服务 > 配置”导航到“配置”页签，选择需要开通实况窗的应用，并点击“实况窗”的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/jtnKKj69QreVS_PMtloudA/zh-cn_image_0000002840745949.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BB32FC9DD6C71A552C74D42E6DE86AFBC9061B4D96D2526BCDAB0C3CECF3276)
4. 开发者可点击开通实况窗权限，进入实况窗介绍页面，点击“立即申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/WUTy8Tr5QO2AHIJqWaI6ig/zh-cn_image_0000002840625959.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DA9659A83A678FBA5B0BAD73DB64DD676F11D669218373F2C727615CCB1ECAB)
5. 点击“立即申请”后进入实况窗页面。可点击“应用场景”列表中各场景的“申请”按钮，按需申请开通实况窗权益。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/D-HE3u-8TiyIOdKEgcVGYw/zh-cn_image_0000002812586104.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FF288781EF2F750CFACE0E155C3924CD06414C351508A20ECC3603D8437D9F6)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/EZ69ri8UT6-KAr0HPJtTJA/zh-cn_image_0000002812746108.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=44D010D36C7C045E829D678136F058EBA6AD277CE988F6B680C3A09CFCCDA908)
6. 按要求填写场景的描述信息、场景接入方案和备注信息后提交申请，等待审批结果即可。可参见[实况窗权益申请填写要求](liveview-formal-authority.md#实况窗权益申请填写要求)进行申请。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/TzzMMIQPQMC2GB3QwVppBg/zh-cn_image_0000002840745951.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7E15D1E75E391A95E1322A65B4305707DA26270ACEDFFDAA47FE63F113F1746)

## 实况窗权益申请填写要求

### 场景描述

需包含：接入场景的描述、消息的展示时机基本说明、展示的主要节点。开发者填写的内容将用于客服答疑等场景，请尽可能详细地描述。

示例：

```
以打车场景接入为例，场景描述可按照如下字段描述提交
接入场景：用户打车后，通过实况窗通知展示接驾进展、行程进展等信息
展示时机：用户提交即时出行订单后，或预约订单开始前30分钟
展示节点：呼叫司机、司机赶来、司机到达上车点、前往目的地、到达目的地-待支付、到达目的地-已支付
```

**须知** 

若开发者的应用内支持使用其他应用的小程序，需明确说明本次申请的场景使用范围是否涉及到其他应用的小程序。若涉及，开发者需确保不会出现同一个任务多端推送实况窗的体验，在提交申请时需在附件中一并附上如下内容：

* 与小程序客户端的沟通对齐证明。需双方明确客户端对开发者应用内其小程序产生的任务的处理方式，如客户端不会对开发者应用内其小程序产生的任务进行实况窗通知等。
* 策略变更预案。若小程序客户端策略发生变更，针对继续保持上述体验的应对策略预案。

沟通证明和预案需按场景和小程序一对一制定。后续在该场景下若涉及新增其他小程序，需线下提交针对新增小程序的沟通对齐证明和对应预案。

### 接入方案

请将应用已验收通过的接入方案现网效果截图（含每个状态节点的卡片、胶囊、锁屏效果、展示时机说明）、主要特殊场景方案效果放在同一张图片中，图片大小需控制在3M内。

示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/eZb0XSL1Qj2JE4cN9HyX-g/zh-cn_image_0000002840625961.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=92C33B1F7B1D7703A8FCAF490A9ABCC3B09388BE5CC9275439020E1B11021469)

实况窗接入方案请需满足《实况窗设计规范》中的要求，开发者可按照模板进行设计。

**申请前自验**

应用在申请实况窗权限时，需对应用当前实况窗的效果和体验进行自检验收，并在申请时将自检项结果通过备注说明，如某项内容已完成自检，可在“[ ]”中打√

* [ ]确认上传的截图满足实况窗设计规范要求。
* [ ]每个创建的实况窗活动均已添加结束事件。
* [ ]确认实况窗与应用内任务进度与信息一致。
* [ ]确认同一实时任务不存在多个实况窗。
* [ ]确认已考虑并提供主要特殊场景的方案。
* [ ]已经完成实况窗场景测试，满足上线要求。
* [ ]认可实况窗的管理规范，若出现不符合设计规范或者违背场景准入要求，同意华为对相关场景[场景名称]权限进行收回。

**须知** 

开通正式权益涉及方案评审与测试验收，方案评审阶段通过后，须开发者配合测试验收（如提供验收方式和验收版本）。整个流程周期约15个工作日，请留意[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)平台申请结果或邮箱。
