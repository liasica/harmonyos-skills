---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-4
title: 运行应用时报“XXX Read timed out”异常
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 预加载 > 运行应用时报“XXX Read timed out”异常
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:38+08:00
doc_updated_at: 2026-03-09
content_hash: sha256:c9e48fcd01890c4a326ad17ce0a41c9c1d68a440c1789c1ede7fcce0ec57f310
---

**问题现象**

运行应用时报“XXX Read timed out”异常。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/rtiA6ER5TyupR2l_DlyFZw/zh-cn_image_0000002829707969.png?HW-CC-KV=V1&HW-CC-Date=20261209T043838Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B582849E4E9DB6C43F167C1740F67236AC9E9ACD2B3B4631E6CB4A54BE1DFFD)

**解决措施**

出现此错误，是因为云侧没有启动云函数实例，卸载应用重新安装即可。
