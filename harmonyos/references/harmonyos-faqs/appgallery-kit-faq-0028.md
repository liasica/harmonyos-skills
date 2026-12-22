---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/appgallery-kit-faq-0028
title: 应用推广引擎用户互动服务常见问题
breadcrumb: FAQ > 应用服务开发 > 应用市场服务（AppGallery Kit） > 常见问题 > 应用推广引擎用户互动服务常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:06+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:4818aab9b425c908946109ec12069a2dbe5cc08b826c86e2e49b30c5c54516d0
---

**Q：在使用[应用推广引擎-用户互动](https://developer.huawei.com/consumer/cn/service/apcs/aggrowth/chassis/accountList)进行用户评论管理时，登录账号有角色权限问题，如何注册使用正确的账号？**

**A：**账号持有者登录、注册账号持有者、团队成员登录分别如下：

* 账号持有者登录：应用市场应用评论评分能力，已完成升级。您可以通过[华为应用市场评论互动服务](https://developer.huawei.com/consumer/cn/service/apcs/aggrowth/chassis/home)查看及管理应用评论评分。在访问之前请务必确认您的登录账号为持有者账号（即在HarmonyOS 开发者中心上【开发者ID】关联账号，【角色管理】为"账号持有者"）。
* 注册账号持有者：如您【角色管理】为空，您可以先[注册为账号持有者](https://developer.huawei.com/consumer/cn/service/apcs/aggrowth/chassis/home)。首次登录时，将会自动识别登录账号为账号持有者并完成注册。当您查看右上角登录信息，账号显示【主账号】则代表已注册完成。您可以直接在平台内通过用户互动服务查看和管理评论评分。
* 团队成员登录：如您角色管理为团队成员，您可以先联系应用关联的账号持有者，[登录平台](https://developer.huawei.com/consumer/cn/service/apcs/aggrowth/chassis/home)通过【账号管理】对团队成员进行授权。授权完成后，其他团队成员可登录平台使用评论评分能力。

**Q：是否有提供API接口供三方调用获取评论信息来做评论聚合平台？**

**A：**可以通过[Comments API](../AppGallery-connect-References/agcapi-commentapi-0000001115868340.md)开放的接口来获取评论相关信息和回复评论。

<https://issuereporter.developer.huawei.com/detail/250507095640019/comment>

**Q：应用推广引擎界面，团队账号为什么仅能查看用户评论，该如何导出用户评论和进行回复？**

**A：**账号持有者只给该团队账号授权了查看权限，需要再授权编辑权限。

**Q：在应用推广引擎中开通账户，是否会影响代理商已有的投放推广？**

**A：**仅当华为账号在"鲸鸿动能"和"应用市场应用推广"两个平台均注册为直客/直客管理者账户类型时，这两个广告账户才会合并，统一为一个账户进行投放。其他类型的账户不会合并，仍将分别投放。代理商通过服务商账户体系进行投放，走的是代理商自己的广告账户；开通的账号持有者身份只关联自己的开发者账号，不会触碰、合并或干扰代理商的投放账户，已有投放任务不会中断或变化。详细说明请参考[FAQ](../promotion/aa-faq-0000002499137889.md)。
