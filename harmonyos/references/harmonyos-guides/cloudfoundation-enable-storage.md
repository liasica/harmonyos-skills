---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-enable-storage
title: 开通云存储服务
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 开发准备 > 开通云存储服务
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:32+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:245b5cd7fcd4b31475daed2cde080c6b35e5fb96711038644c8f19ae67d47bfc
---

首次使用云存储服务前，需要先开通此服务。如果已经开通，可跳过本步骤。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入“应用管理”页面。
2. 在左上角的应用列表中点击“切换至项目”，选择需要开通云存储服务的项目。
3. 在左侧导航栏选择“开放能力配置 > 云存储”，进入云存储页面，点击“立即开通”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/kgW-giMnT6-4guPfmsIhDQ/zh-cn_image_0000002810524810.png?HW-CC-KV=V1&HW-CC-Date=20261218T232832Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEB63E73D829DC55341593191936D36D90270DA30CA978AE589D9639833BE525)
4. 在引导界面输入存储实例名称并设置默认数据处理位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/02DFXf80TtqusO7YEXn4Rw/zh-cn_image_0000002838484743.png?HW-CC-KV=V1&HW-CC-Date=20261218T232832Z&HW-CC-Expire=31536000000&HW-CC-Sign=63426B9218154AA862E280A56F476932026EC0F09964ECD71A483ABBC3365631)

   | 参数 | 说明 |
   | --- | --- |
   | 存储实例 | 存储实例名称必须符合以下条件：  - 只能包含英文小写字母、数字、中划线（-）。  - 只能以数字或字母开头和结尾。  - 要求不少于3个字符，并且不能超过57个字符。  - 不能为IP地址。  - 不能包含连续两个及以上中划线（-）。  - 名称全局唯一，创建后，不能修改。 |
   | 默认数据处理位置 | 云存储支持启用多个数据处理位置，具体请参见[设置数据处理位置](../app/agc-help-data-location-0000002277923065.md#section154810363471)。如当前项目已设置数据处理位置，则此处无需再设置。 |
5. 点击“下一步”，进入默认安全策略展示界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/Uc9wIr8jQZm6M1yEcNt2-g/zh-cn_image_0000002810364816.png?HW-CC-KV=V1&HW-CC-Date=20261218T232832Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FE6429113B31F4A1514980CA411C413F4263BE233E8F041A776720F70399A27)

   **说明** 

   默认安全策略将允许经过身份验证的用户执行所有读写操作，开通服务时无法修改安全策略。服务开通后，开发者可制定更合适的安全策略来保护其用户数据。关于如何修改安全策略，请参见[安全规则](../AppGallery-connect-Guides/agc-cloudstorage-securityrules-overview-0000001054966859.md)。
6. 点击“完成”，开通云存储成功。

   服务开通成功后，HarmonyOS 开发者中心将为开发者创建一个默认存储实例，默认存储实例的名称即为步骤4中配置的存储实例名称+“-五位随机数字字母”的组合，如“bucket001-2wezr”。
7. 如果开发者已启用多个数据处理位置，当需要在不同的数据处理位置管理云存储时，可在云存储页面选择“数据处理位置”下拉选项进行切换。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/yl_U4zvxRsyezzB8iJhVxQ/zh-cn_image_0000002838524713.png?HW-CC-KV=V1&HW-CC-Date=20261218T232832Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF40EB6F8C836D62B79B6D49B2A751CBFE6C689300A2E1B897FDFB0EBCE2E81C)
