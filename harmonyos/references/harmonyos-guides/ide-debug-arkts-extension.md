---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-extension
title: extension调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > extension调试
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:33+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:52059c9d80962c698484e9c3ba8abf68e203f47eec940099a2d92f411fe95f96
---

开发者可通过两种方式对[Extension Ability](extensionability-overview.md)生命周期函数进行调试。

* 应用安装到设备上后，通过等待调试方式进行调试。
* 修改运行调试配置项，指定当前运行或调试的Ability为Extension Ability。

## 等待调试方式

1. 参考[等待调试](ide-debug-arkts-attach-to-process.md)对当前调试工程进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/ZX2wY5aLTN2R8JszGkPOmw/zh-cn_image_0000002821743603.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=5524C32F1634E3639F732DA23E25080FF7899967D127BE3D8811C57F67267F73)
2. 在Extension Ability生命周期内设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/rCQelO2WRMmWVERCJwZpEw/zh-cn_image_0000002792863698.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=F14FD9A6CF0D53A17C437ED1274EB82D4D0CF4E840A5F49F26A3D640A8F291FA)
3. 等待Extension Ability生命周期函数代码调用从而命中断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/ma6UknTUQrKd5jOcQzHidQ/zh-cn_image_0000002792863696.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=F279D8EB3C347A2C49B75EE5C24E73DBCEDBB6FDBC9248C7701F510C84FD6960)

## 修改运行配置方式

1. 在运行调试窗口，运行配置项**Launch Options**选择**Specified Ability**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/Bgf0DUJPR1iHFPSsaMyOyg/zh-cn_image_0000002821743609.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7BFC8E0B92C3C469C3A00BB4CB189A59B9817EA1FC73B8862200F1B6AE64404)
2. 选择需要进行调试的Extension Ability。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/NpqJvxoeTD61w8wjFmYEwg/zh-cn_image_0000002821743607.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=84DC5EA1D9168344F3742F27268DF00091A84CB4308BAB16B9DAD68E5D6921DE)
3. 点击**OK**保存配置后，点击调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/fXU_8dSLSE6-pCZ_BkFLZg/zh-cn_image_0000002792863706.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=68C31E454F15D8825549DDE5D6F5427DF7D55F449445F275EEEE46B71CB2DF60)，启动调试即可命中 Extension Ability 中的生命周期函数断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/BrDCtKvETFiL0hV78ylS9Q/zh-cn_image_0000002792863702.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E4B1B733115D9B00CEC7AAEF5198AE27D6FAAB50E3FF22A415E4DB055911831)
