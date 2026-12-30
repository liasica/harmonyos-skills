---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-attach
title: attach启动调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > attach启动调试
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:36+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:5191c92557a1a5cebebdbab7b18381cf68d6ad4ccc91a7e8689843f38a422bb5
---

开发者也可以通过将调试程序attach到已运行的应用进行调试。

Attach Debugger和Debug的区别在于，Attach Debugger to Process可以先运行应用/元服务，然后再启动调试，或者直接启动设备上已安装的应用/元服务进行调试；而Debug是直接运行应用/元服务后立即启动调试。

## 前提条件

当前设备上被attach的应用代码和本地代码一致，且已提前构建生成必要的sourceMap文件。

## 使用约束

attach不支持的场景：

* 本地无源码。
* bundleName不匹配，将出现提示“The selected process does not match the bundlename of the current project!”，但不阻塞调试过程。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/m-OXVVzQTP-X9LLQcsPCYg/zh-cn_image_0000002821823431.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=4303CB66288F4FB50B4F0D703009A2DA565E547F29093EE7156FF4BD514D0B2F)

## 操作步骤

1. 在工具栏中，选择调试的设备，并单击**Attach Debugger to Process**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/gufYOL7sQv6bY_t-XRsJEg/zh-cn_image_0000002793023490.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=C718B6BA5D2C92246FEDA1D15D8AFCF792A12D63243759D2BAB00716C0DF44B3)启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/cVLiFNTpTkav_-tBcD9wmA/zh-cn_image_0000002792863520.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FF7F5DA1617684E9872AC83BDB2B068D1EE8CCB008F3BF9069412E9C4AAA700)
2. 选择要调试的应用进程，若应用bundleName与当前工程不一致，则需勾选Show all processes。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/Q3nr8yD0R2yJweaVi6mjUA/zh-cn_image_0000002821823437.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=007564E88918E2365BF48E8470825B74106949C6636A3DC8DADA515EA6674EAB)

   **说明** 

   正常情况下，attach调试仅支持debug签名的应用，从DevEco Studio 6.0.2 Beta1版本开始，PC/2in1上的应用，如果使用了release签名并且配置了ohos.permission.kernel.ALLOW\_DEBUG权限，也支持被attach调试。
3. 选择需要使用的调试配置，或者使用默认配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/gb_onF2kSX6UbEwO5RzYtg/zh-cn_image_0000002821743419.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCC9A811D03CB4C9354D87EDA2CC6FBE4BB11BC37BD470C96336DF839BD87489)
4. 选择需要调试的Debug type，若选择已创建的Run/Debug configuration进行attach调试，此时Debug type不可改变，只可在Run/Debug configuration界面修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/DECdQsWcR_K3qTaI_l7V_Q/zh-cn_image_0000002793023476.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8DB77BCDACC95D42A909AE09EB4ABF174941EAB22D9F5D6D4AE9361B0B52AAB)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/QTByeeNKT-yepgiPSzj1dA/zh-cn_image_0000002821743421.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=C787C52FD22DD218F23479FC5809D3D6471890A44512F116026D8D4170C5F870)
5. 点击**OK**开始attach调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/AE_Cy550RrSq_Duh29nHFA/zh-cn_image_0000002821823429.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=766E35B8F99592353C392F19DB2AD473F7E3A5AAF69F335E7FE783BF68A64DA4)
