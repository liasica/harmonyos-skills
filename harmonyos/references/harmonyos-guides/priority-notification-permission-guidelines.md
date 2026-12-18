---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/priority-notification-permission-guidelines
title: 申请优先通知权益
breadcrumb: 指南 > 应用服务 > Notification Kit（用户通知服务） > 申请优先通知权益
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:45+08:00
doc_updated_at: 2026-12-15
content_hash: sha256:82ad493154ef3f2d734ff711cfafa0eb58aadbe2535a8bd7d9479690db622878
---

当用户终端收到携带[priorityNotificationType](../harmonyos-references/js-apis-inner-notification-notificationrequest.md)字段的通知消息时，系统会将其识别为优先通知并优先显示。

申请优先通知权益存在以下限制：

1）该优先通知消息仅对商务类、社交通讯类应用开放。

2）应用内需具备重要联系人、@我、加急消息提醒功能，且申请后仅在上述场景中使用该能力，申请时需提供相应功能截图/示意图。

3）重要联系人场景需同时接入跳转应用内“重要联系人列表”能力。详情请参考[应用链接说明](app-uri-config.md)，[linkFeature](app-uri-config.md#linkfeature标签说明)字段使用PrimaryContactMgmt即可。

说明：优先通知权益仅允许在审核通过的场景中使用，如果申请权限后使用的功能和场景超出申请的范围，则属于违规，平台将禁用应用的优先通知权益。

## 申请步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html)，选择“应用管理”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/-ipg0a-oQNSpfa9muhVZ3Q/zh-cn_image_0000002810365052.png?HW-CC-KV=V1&HW-CC-Date=20261218T232845Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED5F5D05FF2B8516CD68ECF6639D05EF13A2A0E28D06E66295570FB373004031)
2. 切换至正确的项目，在项目下的应用列表中选择需要申请优先通知权益的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/ZIHna7iaRvWNuBh8IizP6g/zh-cn_image_0000002838524951.png?HW-CC-KV=V1&HW-CC-Date=20261218T232845Z&HW-CC-Expire=31536000000&HW-CC-Sign=08E0490D6B653DC6F94C32EED9225B48D3C432E8CDF01709256F8C62450BB9DB)
3. 进入“开放能力管理”页面，点击“优先通知”的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/nOUunPGvRx635Lx88LZt-A/zh-cn_image_0000002810525048.png?HW-CC-KV=V1&HW-CC-Date=20261218T232845Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4271AE7AC9CEFC3FEF20A4A775E8BD2206E8CE666C34D04675A4DD3CF6D0F03)
4. 在应用类型和业务场景满足后，开发者可参考“申请规则”中的要求，提供申请必须的相关功能示意图，完成声明确认勾选，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/GND-87R1RJCAc8OpA4CNmw/zh-cn_image_0000002838484981.png?HW-CC-KV=V1&HW-CC-Date=20261218T232845Z&HW-CC-Expire=31536000000&HW-CC-Sign=08F38F5EF059F9A6F9F22CD29801B82BFB9399151D59816E758B063D79E07D3C)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/uMVYJuIXQX6eUL0akMYddg/zh-cn_image_0000002810365054.png?HW-CC-KV=V1&HW-CC-Date=20261218T232845Z&HW-CC-Expire=31536000000&HW-CC-Sign=28551CDF34D4EAD7AD0BEBABBA096B3CC9EC115630AA1774578912F28F143750)
5. 开发者可通过互动中心的“服务申请”消息获取优先通知权益申请结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/HbuVUPVBRCq1PBTtTz6CYg/zh-cn_image_0000002838524953.png?HW-CC-KV=V1&HW-CC-Date=20261218T232845Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3FD6023FE6603C4FCE9A789457D7CF5F1D13462CFA95C9E9A000AD15136B54C)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/ScSD1MdARACxva-CrZX8dg/zh-cn_image_0000002810525050.png?HW-CC-KV=V1&HW-CC-Date=20261218T232845Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F9014FA79C4D2F6E285AD8D28A76E5340902D01F36BE112997741AAEB4AA74D)
6. 通知优先通知权益申请通过后，须在“开发者管理”页签下左侧树形菜单的“ID、证书和Profile"->“Profile”菜单，点击“添加”重新生成Profile文件，并下载Profile文件到本地，然后在“[发布应用](ide-publish-app.md)”时，须将该Profile打包到应用包中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/PpiFh3gDSsq0E4K5ryjX-A/zh-cn_image_0000002838484983.png?HW-CC-KV=V1&HW-CC-Date=20261218T232845Z&HW-CC-Expire=31536000000&HW-CC-Sign=451BAE562C0AC66C4BFCDBD7EEF2B82D693C286FBEE4856D6894AD9ED8C257A2)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/ZPH4ZIIMRA2GXVLw7zU8Mw/zh-cn_image_0000002810365056.png?HW-CC-KV=V1&HW-CC-Date=20261218T232845Z&HW-CC-Expire=31536000000&HW-CC-Sign=A754A8A95C07D8E746611B02BCEC2685C766EEC6291A53366A71D8F184EBA566)
