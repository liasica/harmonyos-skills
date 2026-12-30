---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-smart-step-into
title: 智能步入
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 智能步入
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:37+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:1c4b771e91136c73c93ca39b2752549f4920de539aedfe00c97e28c7523559de
---

当代码行存在多个函数嵌套或调用时，开发者可以通过Smart Step Into的能力来步入到想要调试的函数内，如果在调试时想跳过某些文件，也可以自定义需要跳过的文件列表。

## 智能步入

1. 启动调试，如果断点所在的一行内存在多个方法调用，可以通过点击调试窗口的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/U-iAnowfQBanVsymhYWLNw/zh-cn_image_0000002793023848.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD5F8C2E188CC4D5D5FA03C4DA37361F50215E6C2828D200D3FAE52800B2CDFA)按钮或快捷键Shift + F7高亮展示可步入的函数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/iCJceeEPQ--KqG_7vxQ7oA/zh-cn_image_0000002793023850.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=7360529D78BB11981EFD65E65EA7A591933D611D336801532A14B275F8AF2074)
2. 点击其中一个函数即可步入。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/Z7KoACsSSveqH6rIDCuN5g/zh-cn_image_0000002821743789.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=642ADBA4F2DA1813958AA2B9627A83E0863BAE59367C134499EAD895110C3439)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/EeRZoGZbTE20JMatmsZXyg/zh-cn_image_0000002792863890.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF77AA740DDF42FDE0D3A2D2A530D3BA2F6DCB0ABCF4FECD7A28E33E62EC5C06)

## 过滤脚本文件

1. 点击**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **>** **Build, Execution, Deployment > Debugger > Stepping**，勾选**Do not step into ArkTS scripts**， 可在调试时禁止智能步入某些脚本。使用工具栏按钮管理要跳过的脚本列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/RveJMm_sTUSEXMZFk2a05w/zh-cn_image_0000002821823797.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=062E8DF3A3A29B92EB559A06AC7FA84764A04C36331F674E7FB1D1CDE197CDEB)
2. 单击 **+** 按钮可添加新的脚本过滤器。在打开的对话框中，输入要跳过的文件名称或使用通配符。例如，如果要始终跳过 JavaScript文件，请输入 \*.js。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/ssa4_wSMQqS11Pa4sCVcyg/zh-cn_image_0000002821823801.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C22E7DCC7D5323FFBCA5762F2949A7E041B10F63D0A870B7A03CFF4EDE88D28)
