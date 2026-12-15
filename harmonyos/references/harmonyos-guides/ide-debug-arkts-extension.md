---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-extension
title: extension调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > extension调试
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:46+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:c4088321303c826b38833bc422ca2b83ad5cf0ecb05b6929f59f6cd354f9aa34
---

开发者可通过两种方式对[Extension Ability](extensionability-overview.md)生命周期函数进行调试。

* 应用安装到设备上后，通过等待调试方式进行调试。
* 修改运行调试配置项，指定当前运行或调试的Ability为Extension Ability。

## 等待调试方式

1. 参考[等待调试](ide-debug-arkts-attach-to-process.md)对当前调试工程进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/EARpQ6THTLOvP-xTaj3ssw/zh-cn_image_0000002821743603.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=96D9E0C00E6F41F8747F99F0DF4A1CFC7CE70D16159871A12AD6341E5271936B)
2. 在Extension Ability生命周期内设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/WTV2tB7bRzmIaQ0QYyX4HA/zh-cn_image_0000002792863698.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=758D7F5C37DCFDB1648568A6F457F8305F0F172E380EFD8F33B66638B1832350)
3. 等待Extension Ability生命周期函数代码调用从而命中断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/GfZpMVncR9uxdjqdvfs2yw/zh-cn_image_0000002792863696.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE32084C020D4871FE89D15500650BFC303C9E102CB4D3FDF844F074C9DC8EC8)

## 修改运行配置方式

1. 在运行调试窗口，运行配置项**Launch Options**选择**Specified Ability**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/cc0oLRoNQAS-Tu84c1hfRg/zh-cn_image_0000002821743609.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=86D25B183A5A8CB24E3305B5ABCE6FB08B7E8E740136D4D44C1006440EE2D5AB)
2. 选择需要进行调试的Extension Ability。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/8VLien4MRLGZ6HT4RtL0_g/zh-cn_image_0000002821743607.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EFE75AE886AE7242FB787882C6E42D093985CB3009FD7759D51773A648381B9)
3. 点击**OK**保存配置后，点击调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/8B31zJpyThapNXGZ2bAEzg/zh-cn_image_0000002792863706.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FB1B7C3103CFF3DCFB360BBB38E71087329E17A0167422D13ADB059F4C726CF)，启动调试即可命中 Extension Ability 中的生命周期函数断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/lmQlZB6zToO4nGtWruKjAw/zh-cn_image_0000002792863702.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=C753FF23C566C9785167AB769328E3BDBD19E1706721F1D161D4C45E8054EA53)
