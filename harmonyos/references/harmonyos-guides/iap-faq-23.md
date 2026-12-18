---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-faq-23
title: 自动续期订阅商品，A切换B且立即生效时，新订阅有效期的组成
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > IAP Kit常见问题 > 自动续期订阅商品，A切换B且立即生效时，新订阅有效期的组成
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:41+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:b3a1ee71ca9aff3b93cfc8e25657b104b38e1fbd896c9a82237d82daec34151b
---

订阅在发生切换且立即生效时，原订阅的剩余权益价值会自动按照比例，折算并叠加至新订阅。所以，切换后订阅有效期的组成 = 原订阅剩余权益的折算时间 + 新订阅原本的周期时间。

比如，某个用户首先购买了订阅A（普通会员，20元/30天），使用了15天后，切换成同订阅组下的订阅B（高级会员，60元/30天）。切换时，A订阅剩余权益自动按比例折算，折算至B订阅的时间为5天。则切换后，B订阅有效期的天数 = 5天 + 30天 = 35天。

时间轴（MM/dd）如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/Scv3JiHxRY2rSS4NkpNXGA/zh-cn_image_0000002810524922.png?HW-CC-KV=V1&HW-CC-Date=20261218T232841Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C38BFA0DD6CFC4A9503B0945A568DFBB892F16088E3684438D7080CD371F400)

对于沙盒环境，按照生产1天 = 沙盒10s换算，等效时间轴（hh:mm:ss）如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/ZvMXSk1LSSSnpy3MoiGeXA/zh-cn_image_0000002838484855.png?HW-CC-KV=V1&HW-CC-Date=20261218T232841Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A16E8548A8F1A9D21BB5419C89906AC18C364B0421DFE558BAD2374DDDE5E5E)
