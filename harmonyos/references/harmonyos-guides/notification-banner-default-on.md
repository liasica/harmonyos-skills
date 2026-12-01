---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/notification-banner-default-on
title: 申请通知横幅默开权益
breadcrumb: 指南 > 应用服务 > Notification Kit（用户通知服务） > 申请通知横幅默开权益
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:42+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:cee183f5541cd6a131f6e320bf7cc40917225b427ac49e37075870a2ffe9f654
---

应用的横幅通知开关默认开启。

申请通知横幅默开权益存在以下限制:

1、应用限制：该权益仅对工具类、商务类、效率类、金融理财类、教育类、生活服务类、旅游类、医疗类、运动健康类应用开放。若您的应用不在上述类型中，则不符合申请条件。符合上述类型的应用，请在线上申请时一并在附件中提交应用分类截图。应用分类信息可登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html)网站，在“应用管理”页签中选择“应用上架”->“应用信息”查询。

2、场景限制：使用场景如下，申请后仅在以下场景中使用该能力，且申请时需提供相应功能截图/示意图：

(1) 用于展示用户需要紧急处理的IM消息。

(2) 用于及时展示用户设置的定时类提醒，包括倒计时、日历和闹钟。

(3) 用于展示用户需要立刻处理的订单类信息。

(4) 用于展示用户训练提醒或目标达成。

3、在“新建业务申请”窗口填写申请原因，上传横幅功能场景截图和应用分类信息截图，然后点击“提交”。应用分类信息可登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html)网站，在“应用管理”页签中选择“应用上架”->“应用信息”查询。

## 申请步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html)，选择“应用管理”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/_61TdqtCTyG0uVSDLp0M4g/zh-cn_image_0000002797992900.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=E43B9663FC0FA36657A09DFCBD4386AB315CA818973926B1B77F04C9D63FFCE7)
2. 切换至正确的项目，在项目下的应用列表中选择需要申请通知横幅默开权益的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/QNFpX-blQYaHLI1ojKVnRw/zh-cn_image_0000002826632767.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=C11A9236AC0241E1E117769D8540CB8C5032EE14A5F4954F9DDA0A6A9591E029)
3. 进入“开放能力管理”页面，点击“通知横幅默开”的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/oPrC5DaSSm-A5dY6y4pmhA/zh-cn_image_0000002826512825.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFE3C0DF849F73DACB4C7C95525A19995CEBA371F02C71E16E29B5D913787016)
4. 开发者可参考“申请原因”中的模板，提供申请必须的相关信息，包括应用介绍、使用场景、申请用途、附件、承诺信息，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/j0VBWFykRjyewLd1_b9DlQ/zh-cn_image_0000002798152830.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=D71B2205B3A0F7D6B866823912EFDA98B2BA1780CA73DCA15E33D501AF6A15DD)
5. 开发者可通过互动中心的“服务申请”消息获取通知横幅默开权益申请结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/1g9dpuaZRBmKL9z4-9_5wA/zh-cn_image_0000002797992902.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=329DA6F53F36D5443AD9AFDDB07247DCD3E8B59F624D4F9B4833DFDF55C8A831)
6. 通知横幅默开权益申请通过后，须在“开发者管理”页签下左侧树形菜单的“ID、证书和Profile"->“Profile”菜单，点击“添加”重新生成Profile文件，并下载Profile文件到本地，然后在“[发布应用](ide-publish-app.md)”时，须将该Profile打包到应用包中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/YpwfkVNCTRy-euzqyyTzfg/zh-cn_image_0000002826632769.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AAD98463BE097F922D837E24A514464C19426B9B18A50FC321E8751084DEB61)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/ISwyhItzQAy2XZOfpqZBjg/zh-cn_image_0000002826512827.png?HW-CC-KV=V1&HW-CC-Date=20261201T092042Z&HW-CC-Expire=31536000000&HW-CC-Sign=8789C4E4D23108037C12B70271A1A7BC14F0AE4560A7AC49C46EF66782DA5135)
