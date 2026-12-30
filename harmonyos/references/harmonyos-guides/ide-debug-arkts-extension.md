---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-extension
title: extension调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > extension调试
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:37+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:25c79f1e322c2652cba912eb1b5bd91b66ff9ff9c7a70f702831014c4c1cd674
---

开发者可通过两种方式对[Extension Ability](extensionability-overview.md)生命周期函数进行调试。

* 应用安装到设备上后，通过等待调试方式进行调试。
* 修改运行调试配置项，指定当前运行或调试的Ability为Extension Ability。

## 等待调试方式

1. 参考[等待调试](ide-debug-arkts-attach-to-process.md)对当前调试工程进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/9h6S0tVzRvm0EHTcQVyT8A/zh-cn_image_0000002821743603.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDA9CBFC6341755A706D3543B7D3A6AFB3CC21795F62651C2FFC6A22CBE07020)
2. 在Extension Ability生命周期内设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/aVVWAALiTimRwcMVOgbXKQ/zh-cn_image_0000002792863698.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=A936A50D3DEF3916841DA09016D9161C7A5674620987FB7DE7A05C9FB59347D1)
3. 等待Extension Ability生命周期函数代码调用从而命中断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/SycRM7yzTKKblw03nOYrOQ/zh-cn_image_0000002792863696.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E6AE31D9581D6F114E4082795CE5A2A66921D83A345CA979014ED104BA24671)

## 修改运行配置方式

1. 在运行调试窗口，运行配置项**Launch Options**选择**Specified Ability**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/SqQB26bsSSuKNhjhnEYhLg/zh-cn_image_0000002821743609.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=085AF2ED92FC1719066F7A6A6C1583E9B12005CAE16B174516A1E7A6A27F7F3E)
2. 选择需要进行调试的Extension Ability。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/Xg3JBmsdSaGJa5o9NSwOTg/zh-cn_image_0000002821743607.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A5D696587D17DC24CE99645C53AEE303FF59F0096FB894C3E7C82C05F5480D4)
3. 点击**OK**保存配置后，点击调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/6FVFqGmsR6uxi2YYTuQdjQ/zh-cn_image_0000002792863706.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B547941F66F4B117D85F2C186DBABAE8EC7DE458311E800554C571DE4CD375E)，启动调试即可命中 Extension Ability 中的生命周期函数断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/YQ7wMRNpRe2uG_JrjPktlg/zh-cn_image_0000002792863702.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=51E172DDCC9FEC2590BC90A15C28AD49AFE02590A22D091033E92A7CE9FB0795)
