---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/priority-notification-permission-guidelines
title: 申请优先通知权益
breadcrumb: 指南 > 应用服务 > Notification Kit（用户通知服务） > 申请优先通知权益
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:42+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:99ce3c7f330fb236ec46a92499e53b54be943b8ee5df818c1983f07a2949c38f
---

当用户终端收到携带[priorityNotificationType](../harmonyos-references/js-apis-inner-notification-notificationrequest.md)字段的通知消息时，系统会将其识别为优先通知并优先显示。

申请优先通知权益存在以下限制：

1）该优先通知消息仅对商务类、社交通讯类应用开放。

2）应用内需具备重要联系人、@我、加急消息提醒功能，且申请后仅在上述场景中使用该能力，申请时需提供相应功能截图/示意图。

3）重要联系人场景需同时接入跳转应用内“重要联系人列表”能力。详情请参考[应用链接说明](app-uri-config.md)，[linkFeature](app-uri-config.md#linkfeature标签说明)字段使用PrimaryContactMgmt即可。

说明：优先通知权益仅允许在审核通过的场景中使用，如果申请权限后使用的功能和场景超出申请的范围，则属于违规，平台将禁用应用的优先通知权益。

## 申请步骤

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/e47XPA1MTs6h9YZXa1ds-A/zh-cn_image_0000002826632761.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD4A6C7370ABE2666A9940C898354BD6F5CBA4E93B409675DC90EDAACB7D38DF)
2. 在项目列表中找到您的项目，在项目下的应用列表中选择需要申请优先通知权益的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/wAK7X_GVS0CmoSXGL9mMdQ/zh-cn_image_0000002826512819.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=82B21D2B888E0F8B310E8379F719E12CC3274633B67AE509F2969D6DE024E644)
3. 进入“项目设置 > 开放能力管理”页面，点击“优先通知”的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/f1fRmpmsRhutwEvjHF2wHQ/zh-cn_image_0000002798152824.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1D28C27CAEEBB44926D6A4CEE076EB9F4BE2E7B5ECF8D8BC9351ED6207DF782)
4. 开发者可参考“申请原因”中的模板，提供申请必须的相关信息，包括应用介绍、使用场景、申请用途、附件、承诺信息，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/BXfLz9wIRh2CouRn4jIHXw/zh-cn_image_0000002797992896.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=809B74510CA25E0485115AD5E900EF989971D97DC56F7BFF1FCCBFBACE877356)
5. 开发者可通过互动中心的“服务开通申请”消息获取优先通知权益申请结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/wTJ7_lvrRgK2T70iAQ5_9A/zh-cn_image_0000002826632763.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=D09F96CCB4B4D7175EEB751BEAFA6AAF0B1BA4000BDD8EBDAC6759BCAA3FC5C8)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/C8PyC0PbRjmMBYuF3J955Q/zh-cn_image_0000002826512821.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFA6FA29EC8C1410D465BD1EFF8920422B8C5D1009F5819579570B964B31C024)
6. 优先通知权益申请通过后，须在“证书、APP ID和Profile”页面下左侧树形菜单的“Profile”页签，点击“添加”重新生成Profile文件，并下载Profile文件到本地，然后在“[发布应用](ide-publish-app.md)”时，须将该Profile打包到应用包中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/3FLBHPwPTzqL8jvnuv3Jnw/zh-cn_image_0000002798152826.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=58FC5BF6B9E4A270CFC8337C73FF5B18552F4B3D5DC7DCE348885B78F621229A)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/a8kvQLPcTS-BXjXDnbFArQ/zh-cn_image_0000002797992898.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=75AEC054C852B1C681786D754669B76161E2EC1C0D0C8F963FAA73F64EB836EF)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/vZpns7ohTXeCIRoVqJBaQQ/zh-cn_image_0000002826632765.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0417E71DED265F5FA0AC8D41BCC49274CD3929C124B3776DAD6CEC4F4B43DD9)
