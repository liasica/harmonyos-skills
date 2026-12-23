---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-mock-location
title: 位置模拟
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 位置模拟
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:44+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:50c0495b49ba70f2f8934323e4f8a6a2eb48648efd56462c2d7f1c03b288ef58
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/l42_x_JKSQmPOk1VVr-mBA/zh-cn_image_0000002810431928.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB54B300B24AD384FEF1C0F3F3827C3A620665B371AAD47C2E64657206EBAF2F)
2. 点击图示按钮，打开位置模拟窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/8gSHneOYQHCfNRGcbaWuIA/zh-cn_image_0000002810431924.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=700790827C2D1133B7EB589AE1CCB4928FAA9AFB741A6EEB3976C3C81E27142F)
3. 设置位置信息，提供两种模式。
   * **Manual**：适用于模拟静态位置。手动输入此时所处位置的经度、纬度、海拔以及方位角。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/XBSLGbr_QvyNLGO2MOduLQ/zh-cn_image_0000002838591839.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=F75D13FD88D780A8AF8CAA86C85D04BB69EF5F96211E02FCFBB4317E214E6C8A)
   * **Replay**：适用于模拟移动轨迹或连续位置变化。点击**Open**导入本地的GPX文件，设置时间间隔后，点击**Apply**即可按设定的时间间隔上报GPX文件中的轨迹信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/W5SRK-pmQ9S_oSEVEzhKvg/zh-cn_image_0000002810431926.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=5551F16306AEB2CEC1E0CBB6783B3509D4B832476D315219D34CB1E8369982A8)
4. 如需取消位置模拟能力，将**Virtual location**去勾选，即可恢复使用设备的真实地理位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/bUc2AWJUSL-A4k85fVAN0w/zh-cn_image_0000002838591841.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3B426E48A33C27BFA4B5BFDF0D5881C64C9DBC7CF17B05BBE4AA345971E262A)
