---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/priority-notification-permission-guidelines
title: 申请优先通知权益
breadcrumb: 指南 > 应用服务 > Notification Kit（用户通知服务） > 申请优先通知权益
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:37+08:00
doc_updated_at: 2026-12-15
content_hash: sha256:043e781a2d20d4dee120762ae3608666acdf7b4c0a54df369ff87e6dec5b99fb
---

当用户终端收到携带[priorityNotificationType](../harmonyos-references/js-apis-inner-notification-notificationrequest.md)字段的通知消息时，系统会将其识别为优先通知并优先显示。

申请优先通知权益存在以下限制：

1）该优先通知消息仅对商务类、社交通讯类应用开放。

2）应用内需具备重要联系人、@我、加急消息提醒功能，且申请后仅在上述场景中使用该能力，申请时需提供相应功能截图/示意图。

3）重要联系人场景需同时接入跳转应用内“重要联系人列表”能力。详情请参考[应用链接说明](app-uri-config.md)，[linkFeature](app-uri-config.md#linkfeature标签说明)字段使用PrimaryContactMgmt即可。

说明：优先通知权益仅允许在审核通过的场景中使用，如果申请权限后使用的功能和场景超出申请的范围，则属于违规，平台将禁用应用的优先通知权益。

## 申请步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html)，选择“应用管理”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/XFt_7yzHRyuQICAZ1uJrKw/zh-cn_image_0000002840626053.png?HW-CC-KV=V1&HW-CC-Date=20261225T000037Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0B0D3F04DDD48E4A7E0E287F9EB4FDB06998FB218D5C69DEFB8EE8D4A97E7D1)
2. 切换至正确的项目，在项目下的应用列表中选择需要申请优先通知权益的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/NrRtDaU9TSGgr3hykrFzvQ/zh-cn_image_0000002812586198.png?HW-CC-KV=V1&HW-CC-Date=20261225T000037Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0D7C186554AB6B01A46C53CE23D88F646267B2F61D8E890F49226BAD473163C)
3. 进入“开放能力管理”页面，点击“优先通知”的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/dJIaDOoMReKw8dkklErWFA/zh-cn_image_0000002812746202.png?HW-CC-KV=V1&HW-CC-Date=20261225T000037Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AFE37DB5CE7B87AE441CA595977B69A70EB01F958FFDF6C1206E20A4DC58A10)
4. 在应用类型和业务场景满足后，开发者可参考“申请规则”中的要求，提供申请必须的相关功能示意图，完成声明确认勾选，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/iTvqFl9AQOCe6jNd9wpiRQ/zh-cn_image_0000002840746045.png?HW-CC-KV=V1&HW-CC-Date=20261225T000037Z&HW-CC-Expire=31536000000&HW-CC-Sign=165EFB1961B2F70E98B0C558F2B57318E27CBC73764F9FFCE56234B37D021525)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/IJi3VipOQCK_tmhkYCSyDA/zh-cn_image_0000002840626055.png?HW-CC-KV=V1&HW-CC-Date=20261225T000037Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5D55AE77C25C26A47E4F28C17D5BD85EC1D97D7BA3F6587D19493ED9C2D1730)
5. 开发者可通过互动中心的“服务申请”消息获取优先通知权益申请结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/9VbyBx0uRPWtUmvksC5qAg/zh-cn_image_0000002812586200.png?HW-CC-KV=V1&HW-CC-Date=20261225T000037Z&HW-CC-Expire=31536000000&HW-CC-Sign=E825DE1388EC10A61CE48DBD53470F1C7383C3CE4FF81BDD6266F83B5BB9D1C1)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/wkGXftrfSMefg8HSIrR8iA/zh-cn_image_0000002812746204.png?HW-CC-KV=V1&HW-CC-Date=20261225T000037Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA1E5EDD0324547C8A52394FB2423548ED872FD3171264633E2A294169B6D0F3)
6. 通知优先通知权益申请通过后，须在“开发者管理”页签下左侧树形菜单的“ID、证书和Profile"->“Profile”菜单，点击“添加”重新生成Profile文件，并下载Profile文件到本地，然后在“[发布应用](ide-publish-app.md)”时，须将该Profile打包到应用包中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/xmhORYziSKSuWlm1crgx_Q/zh-cn_image_0000002840746047.png?HW-CC-KV=V1&HW-CC-Date=20261225T000037Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE2C7F9919DF28E9ACAF153A87963719026F28A5498C82887844E2F4C1A6CA9E)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/daknFGUARMOzNxiFZn4MkQ/zh-cn_image_0000002840626057.png?HW-CC-KV=V1&HW-CC-Date=20261225T000037Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CFA7FB760032B1386E5F1DC8D17E02ABDCECE06BC67C4E399FC76F44EC4A51B)
