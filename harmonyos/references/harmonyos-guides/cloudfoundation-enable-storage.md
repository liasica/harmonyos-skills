---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-enable-storage
title: 开通云存储服务
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 开发准备 > 开通云存储服务
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:53+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:824f958bdd5e91d5423b9a8d5e97c66a3ee79db50ec3c8b373374af17bbd3c52
---

首次使用云存储服务前，需要先开通此服务。如果已经开通，可跳过本步骤。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入“应用管理”页面。
2. 在左上角的应用列表中点击“切换至项目”，选择需要开通云存储服务的项目。
3. 在左侧导航栏选择“开放能力配置 > 云存储”，进入云存储页面，点击“立即开通”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/a8jqTUXrQ-2pqPQvbbh2nA/zh-cn_image_0000002815738912.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=A74EE9DAC9688DB31AE1D00652416D32E23C8FF1A5382A13F0F199BED89F5AF8)
4. 在引导界面输入存储实例名称并设置默认数据处理位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/23aJplwuQXaK3GX9aPoH2w/zh-cn_image_0000002815578942.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=0144B2AC685A557C9B193A43C1FBC4CFF14DE9CAD9EEA084424ACE621FF43B4D)

   | 参数 | 说明 |
   | --- | --- |
   | 存储实例 | 存储实例名称必须符合以下条件：  - 只能包含英文小写字母、数字、中划线（-）。  - 只能以数字或字母开头和结尾。  - 要求不少于3个字符，并且不能超过57个字符。  - 不能为IP地址。  - 不能包含连续两个及以上中划线（-）。  - 名称全局唯一，创建后，不能修改。 |
   | 默认数据处理位置 | 云存储支持启用多个数据处理位置，具体请参见[设置数据处理位置](../app/agc-help-data-location-0000002277923065.md#section154810363471)。如当前项目已设置数据处理位置，则此处无需再设置。 |
5. 点击“下一步”，进入默认安全策略展示界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/q84JCkXrS0yVVJ0IjHgRtQ/zh-cn_image_0000002843858685.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDAD3331AD093B6E5176CBA39E33623AD24FE727862F20802B96F15E3547FE5A)

   **说明** 

   默认安全策略将允许经过身份验证的用户执行所有读写操作，开通服务时无法修改安全策略。服务开通后，开发者可制定更合适的安全策略来保护其用户数据。关于如何修改安全策略，请参见[安全规则](../AppGallery-connect-Guides/agc-cloudstorage-securityrules-overview-0000001054966859.md)。
6. 点击“完成”，开通云存储成功。

   服务开通成功后，HarmonyOS 开发者中心将为开发者创建一个默认存储实例，默认存储实例的名称即为步骤4中配置的存储实例名称+“-五位随机数字字母”的组合，如“bucket001-2wezr”。
7. 如果开发者已启用多个数据处理位置，当需要在不同的数据处理位置管理云存储时，可在云存储页面选择“数据处理位置”下拉选项进行切换。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/CjcgjXdUR8Wf9y2C-9AgNA/zh-cn_image_0000002843778705.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCC684B5AA572F07141E9B35260F4E96CD263EEECAAAC2322E77E72A588ACD18)
