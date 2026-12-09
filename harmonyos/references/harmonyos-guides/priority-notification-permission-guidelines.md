---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/priority-notification-permission-guidelines
title: 申请优先通知权益
breadcrumb: 指南 > 应用服务 > Notification Kit（用户通知服务） > 申请优先通知权益
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:48+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:04b520e471f500d71fbb156c5ac6a4f031d600fbc99a3199388fea90cea83937
---

当用户终端收到携带[priorityNotificationType](../harmonyos-references/js-apis-inner-notification-notificationrequest.md)字段的通知消息时，系统会将其识别为优先通知并优先显示。

申请优先通知权益存在以下限制：

1）该优先通知消息仅对商务类、社交通讯类应用开放。

2）应用内需具备重要联系人、@我、加急消息提醒功能，且申请后仅在上述场景中使用该能力，申请时需提供相应功能截图/示意图。

3）重要联系人场景需同时接入跳转应用内“重要联系人列表”能力。详情请参考[应用链接说明](app-uri-config.md)，[linkFeature](app-uri-config.md#linkfeature标签说明)字段使用PrimaryContactMgmt即可。

说明：优先通知权益仅允许在审核通过的场景中使用，如果申请权限后使用的功能和场景超出申请的范围，则属于违规，平台将禁用应用的优先通知权益。

## 申请步骤

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/n7RjpAZFQqyf-Y184hsr_g/zh-cn_image_0000002829708167.png?HW-CC-KV=V1&HW-CC-Date=20261209T043847Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA8DF0CF7DA3722EADBFEC0B398A0F65F4E8EF78FBD36EE4B4172142BEA4BC34)
2. 在项目列表中找到您的项目，在项目下的应用列表中选择需要申请优先通知权益的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/6QXhB99GSCakp-veQVm2TQ/zh-cn_image_0000002829748109.png?HW-CC-KV=V1&HW-CC-Date=20261209T043847Z&HW-CC-Expire=31536000000&HW-CC-Sign=E944D38F3CAC6DBEAA1FFA2CE0B4799EFBE6DAFAD71C33AA4892FDF826A45262)
3. 进入“项目设置 > 开放能力管理”页面，点击“优先通知”的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/hSxdLvkqQ2G2Gyawa9iOMA/zh-cn_image_0000002801308254.png?HW-CC-KV=V1&HW-CC-Date=20261209T043847Z&HW-CC-Expire=31536000000&HW-CC-Sign=014FC56172DDD6F73A0F2A0F706139E4B122F327B950009C2A52461E7EE1805C)
4. 开发者可参考“申请原因”中的模板，提供申请必须的相关信息，包括应用介绍、使用场景、申请用途、附件、承诺信息，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/ks6keNCKTJOyrFUHYLKxfg/zh-cn_image_0000002801148314.png?HW-CC-KV=V1&HW-CC-Date=20261209T043847Z&HW-CC-Expire=31536000000&HW-CC-Sign=B00E4926C5003A49AC2BFA180E6B9F5311E55470B530BBF834B62B264AD964F0)
5. 开发者可通过互动中心的“服务开通申请”消息获取优先通知权益申请结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/m-iOc0p4SAWpDmsXf9DBgg/zh-cn_image_0000002829708169.png?HW-CC-KV=V1&HW-CC-Date=20261209T043847Z&HW-CC-Expire=31536000000&HW-CC-Sign=66390894DABFB986B7DB788F85503B36BDCB600634D72E71BB27959AFC526AC5)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/vW4wc0CLRpesGv_ztnqaag/zh-cn_image_0000002829748111.png?HW-CC-KV=V1&HW-CC-Date=20261209T043847Z&HW-CC-Expire=31536000000&HW-CC-Sign=07B1A33048FA7B6C5BD1A2386604802D280A2B14B9ADD2DB8B01FF3DC090956D)
6. 优先通知权益申请通过后，须在“证书、APP ID和Profile”页面下左侧树形菜单的“Profile”页签，点击“添加”重新生成Profile文件，并下载Profile文件到本地，然后在“[发布应用](ide-publish-app.md)”时，须将该Profile打包到应用包中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/0yaEzUxtSfyBAkdaygx2Cg/zh-cn_image_0000002801308256.png?HW-CC-KV=V1&HW-CC-Date=20261209T043847Z&HW-CC-Expire=31536000000&HW-CC-Sign=901FD6A2604E43534E05F1340339BF51ABEB7F60F01192466B75CDFD2FBAE461)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/tI0iQXLUTu6MkSIuECrKCA/zh-cn_image_0000002801148316.png?HW-CC-KV=V1&HW-CC-Date=20261209T043847Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A0BDD58256A49E1407294A4009375F2CB7A39D60E24467B88737BF81333D40B)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/re2I55SGTiikisDGYs9yeg/zh-cn_image_0000002829708171.png?HW-CC-KV=V1&HW-CC-Date=20261209T043847Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A610A6873BC1215ADC27A2BA1DB1AB770986D069A399D35BC1D31EBD331EFDC)
