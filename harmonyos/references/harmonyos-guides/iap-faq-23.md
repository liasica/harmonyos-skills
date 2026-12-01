---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-faq-23
title: 自动续期订阅商品，A切换B且立即生效时，新订阅有效期的组成
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > IAP Kit常见问题 > 自动续期订阅商品，A切换B且立即生效时，新订阅有效期的组成
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:39+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:cee87e31dae8f32524bdeae4df81af049a44c813298b99451f09ebaab61355c0
---

订阅在发生切换且立即生效时，原订阅的剩余权益价值会自动按照比例，折算并叠加至新订阅。所以，切换后订阅有效期的组成 = 原订阅剩余权益的折算时间 + 新订阅原本的周期时间。

比如，某个用户首先购买了订阅A（普通会员，20元/30天），使用了15天后，切换成同订阅组下的订阅B（高级会员，60元/30天）。切换时，A订阅剩余权益自动按比例折算，折算至B订阅的时间为5天。则切换后，B订阅有效期的天数 = 5天 + 30天 = 35天。

时间轴（MM/dd）如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/l-Sru8x8RUSWweqnLNtxeQ/zh-cn_image_0000002798152698.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FB50372D301730673372E5EB5B75508A01B0A4F978A0629F24545D37036FD32)

对于沙盒环境，按照生产1天 = 沙盒10s换算，等效时间轴（hh:mm:ss）如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/WlURoKrSRpCFBuxZVcHW_g/zh-cn_image_0000002797992770.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=22F27F0867CE5368E50E4EAEAB2DF8E1CB0F20C4EE164E991870C051AF0C7CB8)
