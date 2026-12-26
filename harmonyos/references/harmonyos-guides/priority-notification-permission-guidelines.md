---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/priority-notification-permission-guidelines
title: 申请优先通知权益
breadcrumb: 指南 > 应用服务 > Notification Kit（用户通知服务） > 申请优先通知权益
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:04+08:00
doc_updated_at: 2026-12-15
content_hash: sha256:587a34905263ee30863278e28acfd1795daee1f293ab74d370368a156c313c1a
---

当用户终端收到携带[priorityNotificationType](../harmonyos-references/js-apis-inner-notification-notificationrequest.md)字段的通知消息时，系统会将其识别为优先通知并优先显示。

申请优先通知权益存在以下限制：

1）该优先通知消息仅对商务类、社交通讯类应用开放。

2）应用内需具备重要联系人、@我、加急消息提醒功能，且申请后仅在上述场景中使用该能力，申请时需提供相应功能截图/示意图。

3）重要联系人场景需同时接入跳转应用内“重要联系人列表”能力。详情请参考[应用链接说明](app-uri-config.md)，[linkFeature](app-uri-config.md#linkfeature标签说明)字段使用PrimaryContactMgmt即可。

说明：优先通知权益仅允许在审核通过的场景中使用，如果申请权限后使用的功能和场景超出申请的范围，则属于违规，平台将禁用应用的优先通知权益。

## 申请步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html)，选择“应用管理”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/vA0tOsE7TQycEckj9v8Jcg/zh-cn_image_0000002815739150.png?HW-CC-KV=V1&HW-CC-Date=20261226T232903Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C1D9767E4B6CB8F919AD34D6D5019AEF8AEF59733660C57698FCC5BA7C2D964)
2. 切换至正确的项目，在项目下的应用列表中选择需要申请优先通知权益的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/6pn_6WeBSaKV-rJwX2dBLA/zh-cn_image_0000002815579180.png?HW-CC-KV=V1&HW-CC-Date=20261226T232903Z&HW-CC-Expire=31536000000&HW-CC-Sign=3489AE38E72559F65DD9DB07EE32652EE8CC63167B0C814810EB9A8D421FC03A)
3. 进入“开放能力管理”页面，点击“优先通知”的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/zrr35tRYTYS1oEwuUWtTaA/zh-cn_image_0000002843858923.png?HW-CC-KV=V1&HW-CC-Date=20261226T232903Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B91D2C5FDEA5F199799C835805D3A0B6FD06CEB2DDEBFBF383EA32768EBA02E)
4. 在应用类型和业务场景满足后，开发者可参考“申请规则”中的要求，提供申请必须的相关功能示意图，完成声明确认勾选，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/NvX1LJ3QSt6SGtFsN0wwyA/zh-cn_image_0000002843778943.png?HW-CC-KV=V1&HW-CC-Date=20261226T232903Z&HW-CC-Expire=31536000000&HW-CC-Sign=E22290B7E34027D7AE0CF68F97F4B6B82628F0CC47620B19272A9851F653EE17)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/3NM7mLaFTlSEKDWbcKFXAQ/zh-cn_image_0000002815739152.png?HW-CC-KV=V1&HW-CC-Date=20261226T232903Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EA6AF5E584E0D92A4FD5376A7360E0B10A0462C6E35192BEF9D4FE0CEFB2755)
5. 开发者可通过互动中心的“服务申请”消息获取优先通知权益申请结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/T0voN00tSaujgCiQGWtGBQ/zh-cn_image_0000002815579182.png?HW-CC-KV=V1&HW-CC-Date=20261226T232903Z&HW-CC-Expire=31536000000&HW-CC-Sign=07DE86A4C19EF97F2BE8B49134D7B779AAD296A5D064449977607ECA925FEEF7)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/Me_Cz2MsQ16U1EexHMFt-w/zh-cn_image_0000002843858925.png?HW-CC-KV=V1&HW-CC-Date=20261226T232903Z&HW-CC-Expire=31536000000&HW-CC-Sign=24EA530E13785D525FB732BABCEB027392B16AC369BC777BDF4B3C66BEE9EC1D)
6. 通知优先通知权益申请通过后，须在“开发者管理”页签下左侧树形菜单的“ID、证书和Profile"->“Profile”菜单，点击“添加”重新生成Profile文件，并下载Profile文件到本地，然后在“[发布应用](ide-publish-app.md)”时，须将该Profile打包到应用包中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/vHpVDG_qRma1xhsd6zsDaw/zh-cn_image_0000002843778945.png?HW-CC-KV=V1&HW-CC-Date=20261226T232903Z&HW-CC-Expire=31536000000&HW-CC-Sign=B32F67C83B62B3AC341D6B70B74C2CA205744969EC04CAD245F62762023E9CAD)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/duuZTKtvR5evd67TxS3LgA/zh-cn_image_0000002815739154.png?HW-CC-KV=V1&HW-CC-Date=20261226T232903Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AD3E81DF99CBD93BF74349C4F45E12C43D3DDA37ACE9E987E2FFBBAFB7919BD)
