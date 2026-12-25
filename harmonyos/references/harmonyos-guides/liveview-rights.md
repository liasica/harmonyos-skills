---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/liveview-rights
title: 开通实况窗服务权益
breadcrumb: 指南 > 应用服务 > Live View Kit（实况窗服务） > 开发准备 > 开通实况窗服务权益
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:34+08:00
doc_updated_at: 2026-10-30
content_hash: sha256:4d4bb70ca4f2a7335ba155b7780cc80dbfbefdb17be177bc28ccf3d5e140956f
---

若需完成应用的实况窗接入与调测，开发者需预先开通实况窗服务权益，可依据以下操作步骤提交申请，完成服务权益开通。

## 操作步骤

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/o5rgT8jnSOyQs7lAceZhEw/zh-cn_image_0000002840625953.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DC7C714CD92A78D900C7FDF4BD64F37119FF197B43C656AB1DD21F93148BB3A)
2. 在项目列表中找到您的项目，在项目下的应用列表中选择需要申请实况窗服务的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/XtUBwj7sR8KD9BZbl81ZBA/zh-cn_image_0000002812586098.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=618385EE3EF9B40A8C460E02F668D8FCDEAFCE00195334503AB8C5C8C2A3FFCB)
3. 进入“项目设置 > 开放能力管理”页面，点击“实况窗服务”的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/Zql7dxKKRkK6JNYRHKKBVg/zh-cn_image_0000002812746102.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C52C4FCBD80991594D4A6BB4225621656BA3A55DF889DE2259D0DB6E7898E97)
4. 开发者可参考“申请原因”中的模板，提供申请必须的相关信息，包括场景类型、场景描述、附件，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/nri2a3tmSsCj85MmC0x82w/zh-cn_image_0000002840745945.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D3DC9101B3C44A775B95BFD25A8F901B7202841DE330C3BDBAC6D4E6321D907)

   **说明** 

   * 开发者可依据[实况窗设计规范](liveview-design-formula.md)，通过[实况窗可视化工具](https://gitcode.com/HarmonyOS_Samples/live-view-kit_-sample-code_-clientdemo_-arkts/blob/master/LiveViewDevelopmentAssistantGuide.md)，完成实况窗场景节点与方案视图设计。完成设计后，请将方案归档整理并作为附件提交，以此申请实况窗使用权益。
5. 开发者将在3个工作日内收到实况窗服务权益申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/W9C_qK6hQEyd26TDBSljkw/zh-cn_image_0000002840625955.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF9C1869FD8328BEBDDA9F3DB8F589B6832E40FF1E2542DF3F54E9978D746898)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/gz5l12bsQGu2M5WFPTEAKQ/zh-cn_image_0000002812586100.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2031B7A623561FD08531879F600215713CACCAB4B9B33A4FCC691DC71D9B8D1)
6. 实况窗服务权限通过后，开发者需在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)选择“证书、APP ID和Profile”，点击左侧树形菜单的“Profile”页签，在页面右上角点击“添加”按钮，重新生成Profile文件，并将其下载至本地。在“[发布应用](ide-publish-app.md)”时，将该Profile打包到应用包中。

   **说明** 

   Profile文件生成请参考“[管理Profile](../app/agc-help-profile-0000002270709473.md)”章节，Profile文件打包到应用包中请参考“[配置签名信息](ide-publish-app.md#section945904791115)”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/Lh9cIvjoRsei9MlBgFZD0A/zh-cn_image_0000002812746104.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0D5D11F4E164DEFD3CA69740F41EAC6CB083772B572B3C7098EC0D2E70A3DE5)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/H2WD4UxaRpClCvN3q1MM9Q/zh-cn_image_0000002840745947.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=E20A13FAC925E621CFB7F40AECDF7F0D35E1FB4D50F678FD0B9352577F463DDA)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/i5DDbocoTZW1R7-amdwtsA/zh-cn_image_0000002840625957.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF71629DD0B0E6055C3AD9663F94906D5B1E23303DA572C4DF333A3E93F9F78A)
