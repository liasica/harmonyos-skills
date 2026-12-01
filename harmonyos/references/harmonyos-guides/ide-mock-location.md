---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-mock-location
title: 位置模拟
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 位置模拟
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:17+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:5ff6f3f9426bd8a103458e2e69ffcf1914165afe5f7dd0124f939b598e0ef112
---

从26.0.0版本开始，新增位置模拟能力，帮助开发者调试和测试与地理位置相关的应用功能。

## 使用场景

* 功能测试：验证地图应用、基于位置的推荐服务、签到打卡、天气应用等功能的正确性，确保应用能准确获取和处理位置信息。
* 覆盖边界场景：无需实地前往，即可模拟应用在全球不同城市或地标的表现。例如，测试应用在东京、伦敦等地的本地化内容是否正确。
* 调试问题：复现仅在特定地理位置出现的Bug，便于快速定位和修复问题。

## 使用约束

* 已通过USB或Wi-Fi连接设备，设备系统要求：API 26.0.0及以上版本。
* 设备需要开启[开发者选项](ide-developer-mode.md)。
* 仅支持debug签名的应用，不支持应用市场上架的release签名应用。

## 操作步骤

1. 点击菜单栏**View > Tool Windows > Device File Browser**，打开Device File Browser。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/H6eoy5o1TaC5Zfpvb3UkYQ/zh-cn_image_0000002792863358.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A075EA577634C8A28B377F8067A0D9E6FAC32884BF4E2DBD11F7BE68E41A3F6)
2. 点击图示按钮，打开位置模拟窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/jDo875bkSFqNvHtOrNHNfQ/zh-cn_image_0000002792863356.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=0916043F86D7D25D3E354004F733A298E028D6A3FE2444E3EFB3904A01E96165)
3. 设置位置信息，提供两种模式。
   * **Manual**：适用于模拟静态位置。手动输入此时所处位置的经度、纬度、海拔以及方位角。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/V-SvuxtJQ6eosObbPiSEAQ/zh-cn_image_0000002821823263.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=53535458F58CA180353FDFA42FABE18ED38BD61FD2800479C7E10B00737B400E)
   * **Replay**：适用于模拟移动轨迹或连续位置变化。点击**Open**导入本地的GPX文件，设置时间间隔后，点击**Apply**即可按设定的时间间隔上报GPX文件中的轨迹信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/L7rh_0BrQESPLQOOoz20VQ/zh-cn_image_0000002821743263.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4D1DCB1B8F0B68C0056783F80BE2C76CC3802FA502FDA2956C90BDEE6EF1403)
4. 如需取消位置模拟能力，将**Virtual location**去勾选，即可恢复使用设备的真实地理位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/cSQTFriDSe6GAOkwNtmk0A/zh-cn_image_0000002793023318.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B45FF4C14D5128D1155C1EA32477F4E00B816CE219F8C1C0935A9CE0662EDEB)
