---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/screentimeguard-permission-application
title: 受限ACL权限申请
breadcrumb: 指南 > 应用服务 > Screen Time Guard Kit（屏幕时间守护服务） > 开发准备 > 受限ACL权限申请
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:09+08:00
doc_updated_at: 2026-10-26
content_hash: sha256:ba3e172434292565d566465427516ec0fb2f2294fd0a65a09651fabcae116263
---

调用Screen Time Guard Kit相关能力之前，需要确保已获取ACL权限："ohos.permission.MANAGE\_SCREEN\_TIME\_GUARD"，该权限允许应用调用屏幕时间守护相关接口，进行屏幕使用限制、应用访问控制、管控使用时间等操作。具体申请和配置过程如下。

**说明** 

该权限申请入口目前仅对企业开发者开放，个人开发者不可见。

1. 在 [申请调试Profile](../app/agc-help-debug-profile-0000002248181278.md)和[发布Profile文件](../app/agc-help-release-profile-0000002248341090.md)之前，需要[申请相应的ACL权限](../app/agc-help-apply-acl-0000002394212138.md)。
2. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，点击“开发与服务”，在项目列表中找到对应的项目，并点击选择您需要申请ACL权限的应用。在“项目设置”页面，选择“ACL权限”页签，开始为应用申请ACL权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/3pByKD54QVaqye4YeVBf0g/zh-cn_image_0000002815579288.png?HW-CC-KV=V1&HW-CC-Date=20261226T232908Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8A344EC78B9CDB51D2520DE40E1463454CF1C1096070B03EEC4917F30F58C16)
3. 在核对注意事项后，在“未获取权限”区域中勾选“我已知晓”。在权限搜索框中输入"ohos.permission.MANAGE\_SCREEN\_TIME\_GUARD"，查找并勾选权限，提交申请。
4. 根据实际业务需求填写使用场景并提交，审批时间为3个工作日。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/GXwIoX2zRWOsidB6q5p6ng/zh-cn_image_0000002843859031.png?HW-CC-KV=V1&HW-CC-Date=20261226T232908Z&HW-CC-Expire=31536000000&HW-CC-Sign=927F6984CD29B79FF4D873EB2254CA3E94D91CC102439FAA5C78ABB05837DBE5)
5. 权限申请通过后，在申请profile文件时，在“申请权限”栏选中“受限ACL权限（HarmonyOS API9及以上）”选项，点击“查看”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/IO30Co5oQ9OUtwtIP1hDlw/zh-cn_image_0000002843779051.png?HW-CC-KV=V1&HW-CC-Date=20261226T232908Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2E66E856D43A0ADDD9C29E24FD1C43DE526E3996E65F9B94EC5EF058B987ECB)
6. 在弹出的“选择受限ACL权限”窗口可以看到已申请的权限，勾选后点击确定。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/ylcyP2LuSb61-C7Slzqssw/zh-cn_image_0000002815739260.png?HW-CC-KV=V1&HW-CC-Date=20261226T232908Z&HW-CC-Expire=31536000000&HW-CC-Sign=F86CBC559BB5E7726BCD9ACC5CFE8742E4F4F8E814D75CC08F85843330CED8AB)
7. 选择权限后点击“添加”生成新的Profile文件，下载后按[手动配置签名信息](ide-signing-manual.md)替换profile文件。
8. 在工程中entry模块的module.json5文件中添加"ohos.permission.MANAGE\_SCREEN\_TIME\_GUARD"权限，如下所示：

   ```json5
   "requestPermissions": [{
     "name": "ohos.permission.MANAGE_SCREEN_TIME_GUARD"
   }]
   ```
