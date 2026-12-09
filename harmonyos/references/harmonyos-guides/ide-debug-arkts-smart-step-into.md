---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-smart-step-into
title: 智能步入
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 智能步入
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:18+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:b214ef08a62bfcc8d346326d5c02ae26d972fb05dcc66e7f8f7d38b5e9398a18
---

当代码行存在多个函数嵌套或调用时，开发者可以通过Smart Step Into的能力来步入到想要调试的函数内，如果在调试时想跳过某些文件，也可以自定义需要跳过的文件列表。

## 智能步入

1. 启动调试，如果断点所在的一行内存在多个方法调用，可以通过点击调试窗口的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/DC1-a2WsR5KfD4tZ73vRkA/zh-cn_image_0000002793023848.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=F424D96DF2C3D9413D8AF5C31C2C24C42D875BC701B754AEFFE66637BABC19C5)按钮或快捷键Shift + F7高亮展示可步入的函数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/k6N0DTW4Tz6n2r3uBvPRtQ/zh-cn_image_0000002793023850.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA59C33A9E5C37C8A10D8CF2292D774B022D40082CDD1BF97AB15E52583F49A5)
2. 点击其中一个函数即可步入。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/b5KDjGWKTWuJSJuOhca3OQ/zh-cn_image_0000002821743789.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4F6B3EBE4D2911FB9BE8538085FFFDA1BAC14466D31C02DBE22DC08F60F4DC3)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/f9gOpsI1TnSZ_gUZwWwC1A/zh-cn_image_0000002792863890.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=B44DE2BD14019E58A3BDAA8D77F3A9FE128DFBC0765F62EDAC3EE280041512B1)

## 过滤脚本文件

1. 点击**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **>** **Build, Execution, Deployment > Debugger > Stepping**，勾选**Do not step into ArkTS scripts**， 可在调试时禁止智能步入某些脚本。使用工具栏按钮管理要跳过的脚本列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/0cJj8eKIRJ2kHXYKaaKFBQ/zh-cn_image_0000002821823797.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EA412FA2DFBA15B0D0C07741C20F0E648266080C2CEEBC1B376F6106F1CE939)
2. 单击 **+** 按钮可添加新的脚本过滤器。在打开的对话框中，输入要跳过的文件名称或使用通配符。例如，如果要始终跳过 JavaScript文件，请输入 \*.js。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/OESJbz4oRx2QGFyG7FBWNg/zh-cn_image_0000002821823801.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAC4B743789A262B52C92E439EFE8216A7226536F190E0AB5A8A328F87FB22E7)
