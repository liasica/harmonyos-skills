---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/screentimeguard-permission-application
title: 受限ACL权限申请
breadcrumb: 指南 > 应用服务 > Screen Time Guard Kit（屏幕时间守护服务） > 开发准备 > 受限ACL权限申请
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:21+08:00
doc_updated_at: 2026-10-26
content_hash: sha256:9fcbd12ed040e107cc8a76c0a2eb8e03d18a840aca70fc449eeaf83a8bcd863c
---

调用Screen Time Guard Kit相关能力之前，需要确保已获取ACL权限："ohos.permission.MANAGE\_SCREEN\_TIME\_GUARD"，该权限允许应用调用屏幕时间守护相关接口，进行屏幕使用限制、应用访问控制、管控使用时间等操作。具体申请和配置过程如下。

**说明** 

该权限申请入口目前仅对企业开发者开放，个人开发者不可见。

1. 在 [申请调试Profile](../app/agc-help-debug-profile-0000002248181278.md)和[发布Profile文件](../app/agc-help-release-profile-0000002248341090.md)之前，需要[申请相应的ACL权限](../app/agc-help-apply-acl-0000002394212138.md)。
2. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，点击“开发与服务”，在项目列表中找到对应的项目，并点击选择您需要申请ACL权限的应用。在“项目设置”页面，选择“ACL权限”页签，开始为应用申请ACL权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/2cQUxmdzT9qFJX32XDiD8g/zh-cn_image_0000002805986692.png?HW-CC-KV=V1&HW-CC-Date=20261215T145821Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0F2A6C432B44EB2222AA4B224C81155D54FAFD77E6F8C0D0B2D523705333596)
3. 在核对注意事项后，在“未获取权限”区域中勾选“我已知晓”。在权限搜索框中输入"ohos.permission.MANAGE\_SCREEN\_TIME\_GUARD"，查找并勾选权限，提交申请。
4. 根据实际业务需求填写使用场景并提交，审批时间为3个工作日。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/YOqi9bXbRq-m5xOmdfp-2g/zh-cn_image_0000002834466375.png?HW-CC-KV=V1&HW-CC-Date=20261215T145821Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF789FCA0D7DB15EB8F472BFFD7CD9895366B8544EA9C09C63D0C3BD528EE786)
5. 权限申请通过后，在申请profile文件时，在“申请权限”栏选中“受限ACL权限（HarmonyOS API9及以上）”选项，点击“查看”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/rB0-m8HuQAS7dSeQfrMOww/zh-cn_image_0000002806146622.png?HW-CC-KV=V1&HW-CC-Date=20261215T145821Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF4AFBA254BDC824C0119A60AB69B55113AF8E33E0CF2526DF57554B7AA10B6B)
6. 在弹出的“选择受限ACL权限”窗口可以看到已申请的权限，勾选后点击确定。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/cbtQCDvpTEOGsMgyUC_tWg/zh-cn_image_0000002834386383.png?HW-CC-KV=V1&HW-CC-Date=20261215T145821Z&HW-CC-Expire=31536000000&HW-CC-Sign=6928D13CBB661AC6A2C55F7B82111791AE35C796C0A25A8A713197BA3F2F31D3)
7. 选择权限后点击“添加”生成新的Profile文件，下载后按[手动配置签名信息](ide-signing-manual.md)替换profile文件。
8. 在工程中entry模块的module.json5文件中添加"ohos.permission.MANAGE\_SCREEN\_TIME\_GUARD"权限，如下所示：

   ```json5
   "requestPermissions": [{
     "name": "ohos.permission.MANAGE_SCREEN_TIME_GUARD"
   }]
   ```
