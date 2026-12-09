---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-enable-storage
title: 开通云存储服务
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 开发准备 > 开通云存储服务
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:37+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:8eebdd3c8bc4354f823217a344446f68fa7401bb86d2a807da7e742d57382752
---

首次使用云存储服务前，需要先开通此服务。如果已经开通，可跳过本步骤。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入“应用管理”页面。
2. 在左上角的应用列表中点击“切换至项目”，选择需要开通云存储服务的项目。
3. 在左侧导航栏选择“开放能力配置 > 云存储”，进入云存储页面，点击“立即开通”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/k-RGNnWJTMir8x9IH56ljA/zh-cn_image_0000002801308016.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=94690F8ABBD12DEE128DB00610A98BDBDF63C57EFB881B88A010CFE8DA3AF548)
4. 在引导界面输入存储实例名称并设置默认数据处理位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/2x6DXStMRd-dtSEvv1oQOw/zh-cn_image_0000002801148074.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=48AAF9A840749D65F83593C63F0B9DA37D91B6C9B9D0D92DA3A5EE41230D1D8A)

   | 参数 | 说明 |
   | --- | --- |
   | 存储实例 | 存储实例名称必须符合以下条件：  - 只能包含英文小写字母、数字、中划线（-）。  - 只能以数字或字母开头和结尾。  - 要求不少于3个字符，并且不能超过57个字符。  - 不能为IP地址。  - 不能包含连续两个及以上中划线（-）。  - 名称全局唯一，创建后，不能修改。 |
   | 默认数据处理位置 | 云存储支持启用多个数据处理位置，具体请参见[设置数据处理位置](../app/agc-help-data-location-0000002277923065.md#section154810363471)。如当前项目已设置数据处理位置，则此处无需再设置。 |
5. 点击“下一步”，进入默认安全策略展示界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/eQd5aR0zTcyPbqt1TwaTpg/zh-cn_image_0000002829707929.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=41AB0B2552F7BEA9C51FDB1C2D222521D4D6D9E2AEA70CA6E5A7373DD98A9229)

   **说明** 

   默认安全策略将允许经过身份验证的用户执行所有读写操作，开通服务时无法修改安全策略。服务开通后，开发者可制定更合适的安全策略来保护其用户数据。关于如何修改安全策略，请参见[安全规则](../AppGallery-connect-Guides/agc-cloudstorage-securityrules-overview-0000001054966859.md)。
6. 点击“完成”，开通云存储成功。

   服务开通成功后，HarmonyOS 开发者中心将为开发者创建一个默认存储实例，默认存储实例的名称即为步骤4中配置的存储实例名称+“-五位随机数字字母”的组合，如“bucket001-2wezr”。
7. 如果开发者已启用多个数据处理位置，当需要在不同的数据处理位置管理云存储时，可在云存储页面选择“数据处理位置”下拉选项进行切换。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/dW-jiZXDS9yDGMQTuAUWNQ/zh-cn_image_0000002829747871.png?HW-CC-KV=V1&HW-CC-Date=20261209T043837Z&HW-CC-Expire=31536000000&HW-CC-Sign=E94F34EAC209C4DEB5693B749A2A0E43C395E41C0AFF86487A343F1C072EEC4D)
