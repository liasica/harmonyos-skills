---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-state
title: 查看ArkUI状态变量
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > 查看ArkUI状态变量
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:37+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:5c280ef88314c30e9d963632a3a8b068f9543d417f22e012ee48b27302e40577
---

从DevEco Studio 6.0.2 Beta1版本开始，支持在调试时查看ArkUI状态变量的实时变化情况。

在调试窗口中，点击**Layout Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/STqWNLdBR1S1-stB9FWQSQ/zh-cn_image_0000002793022614.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=F63C599A9519D8CFAA77355A22D36C8CA24C727C425F34B05CD04BE2CB95A509)，勾选**ArkUI State**，打开ArkUI状态变量面板。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/y5fuhwagQdu0cDuxSIRvug/zh-cn_image_0000002793022616.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=D83594AF777230092DA8FCF5D357C6D72594B96753D3E182DE7FB175C6767737)

状态变量面板分为总览（Summary）和当前值（Current Value）两个子面板：

* 总览面板显示了当前应用运行时，状态变量更新的总体情况，包含了状态变量的名称、更新次数、装饰器类型、所属组件、所属类、当前值。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/r-fy4MiITLa1gLToauwlwA/zh-cn_image_0000002821742559.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1C8FE8D55209070A43B541A21CF0272B61129AE4FF566322AB68D3D434A9657)
* 当前值面板记录了状态变量实时变化的数据，包含了状态变量的更新时间、名称、所属组件、所属类、装饰器类型、当前值、影响的组件数量。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/HJ37htZ0TWaMYw9VJReoPg/zh-cn_image_0000002821822551.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3771E75DB0E494E1BDD2B21A6D7EE1D90D11EDBD5BFAE380C77417C9D28D874)当点击右侧的箭头时，新弹出的面板将显示当前选中状态变量影响的组件列表，包含影响组件的组件名、组件ID、是否为自定义组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/zCFL3hQoRdG9oPE200ZOEQ/zh-cn_image_0000002793022610.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB08EC93438B9B01C53BAFB8A745E18F2A1980A150DB8FFE99A9313CC0130B65)

**说明** 

* 打开状态变量面板后才会开始监听状态变量的更新，因此，无法查看面板打开前状态变量的更新情况。
* 同一次调试过程中，关闭状态变量面板不会清空之前的数据，当前值面板最多展示1000条数据，超过限制后，仅展示最新的1000条数据。
