---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-delivery-report
title: （可选）推送报告
breadcrumb: 指南 > 应用服务 > Push Kit（推送服务） > 端云调试 > （可选）推送报告
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:07+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:14500569cdb68c24173ba476269f32456a0c1dcd9a1fd78cc9bf7eaa9d3b32bd
---

登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，点击“开发与服务”，在项目列表中找到您的项目，通过“增长 > 推送服务 > 推送报告”，您可以在“推送报告”中查看推送消息详情和推送用户详情。

**说明** 

推送报告数据不是实时数据，当天生成的数据在控制台次日才能查看到。

## 推送消息详情

您可以查看推送消息的详情，场景化消息的统计图和对应表格，同时可以按照通道维度进行查看，有“通过AGC控制台”、“通过API方式”和“全部通道”；也可以按照消息类型维度进行查看。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/b6PT8gWhRRer_7BzD5lxDg/zh-cn_image_0000002843779021.png?HW-CC-KV=V1&HW-CC-Date=20261226T232907Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE2B474E08F01B9BBD23BAFC9755BEE8C8A6A158141C5CE055143C1430F0C4CE)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/yueT2GDYRUu0skXj9o9dyQ/zh-cn_image_0000002815739230.png?HW-CC-KV=V1&HW-CC-Date=20261226T232907Z&HW-CC-Expire=31536000000&HW-CC-Sign=77DD99F7A2A3B8E03D007BA65A17059C5F45C491675722E60300FA7741724E61)

点击自定义后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/NvDIEIQUQKubGMNvMGy1hA/zh-cn_image_0000002815579260.png?HW-CC-KV=V1&HW-CC-Date=20261226T232907Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B51545B45A8AFFC27E0ECB02D45A164A32A528193F3AEDE01A699943916E8B2)，可自定义推送消息报表展示的表格列，默认展示的表格列有：日期、消息类型、请求量、发送量、到达量、显示量、点击量、到达率（%）、点击率（%）、沉默设备丢弃、应用被卸载、无效TOKEN、通知关闭。全选可展示全部表格列，重置则恢复默认表格列。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/dB-I1JCiT7GuAYmcMUF1GA/zh-cn_image_0000002843859003.png?HW-CC-KV=V1&HW-CC-Date=20261226T232907Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAE2E9731839731CE0BF2A914B3A8D451251CBD4F2343A7BEF6A01C179AC4AF9)

报表数据条目说明：

* 请求量：该推送任务预计覆盖的设备数量。
* 发送量：在请求量的基础上剔除不符合下发条件的消息数量，实际下发的消息数量。
* 到达量：扣除未触达量后实际到达的数量。
* 显示量：消息展示在通知栏的数量。
* 点击量：用户点击推送消息的数量。
* 到达率（%）：到达量/发送量。
* 点击率（%）：点击量/显示量。
* 沉默设备丢弃：终端设备超过30天没有联网的数量。
* 频控丢弃量：向单个设备发送消息超出上限，超出部分被丢弃的数量。
* 应用被卸载：用户已经卸载该应用并且没有重新安装的数量。
* 无效TOKEN：消息从云端发送到终端设备过程中，由于Token无效不展示的数量。
* 通知关闭：用户关闭了应用的消息通知权限的数量。
* 消息覆盖：待发送消息被覆盖的数量。针对待发送消息，只保留最新一条，其余待发送消息会被覆盖不下发。
* 其他原因：其他不满足触达条件的情况，如推送链接无法正常访问等。
* 过期量：目标设备离线，在消息有效期内设备未上线导致消息过期的数量。
* 缓存量：目标设备离线，消息仍在有效期内的数量。
* 未触达量：消息未到达终端设备的数量。

**说明** 

不符合下发条件的消息数量包括：沉默设备丢弃、频控丢弃量、应用被卸载、无效TOKEN、通知关闭、消息覆盖、其他原因、过期量、缓存量。

## 推送用户详情

您可以查看推送用户的详情，根据时间维度查看活跃用户、新增用户和总用户的统计数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/4UW98j1YT0OqLME8IuXJnQ/zh-cn_image_0000002843779023.png?HW-CC-KV=V1&HW-CC-Date=20261226T232907Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7E010B12D03C03A214BFE63C05D8C7FBFD7885EA2A5A99720C53982E88FD13C)

报表数据条目说明：

* 当天活跃用户数：当天设备与Push服务端建立连接的用户数量。
* 当天新增用户数：当天新安装的用户数量。不统计重复卸载安装应用场景。
* 30日活跃用户数：查询日往前30日内设备与Push服务端建立连接的用户数量。
* 总用户数：已安装的总用户数量。
